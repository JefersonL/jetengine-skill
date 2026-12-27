# Padrões de Cache Versionado e CRUD Seguro para CCTs

Use estes padrões ao implementar consultas pesadas no **JetEngine Query Builder** ou operações de leitura e escrita em **Custom Content Types (CCTs)**.

---

## 1. Cache Transitório Versionado (Query Builder + CCT)

Envolva consultas pesadas em transient usando `query_id`, versão do CCT e `paged`. Ao atualizar um item do CCT, atualize a versão para invalidar todas as queries e páginas daquele slug sem loops.

> **Nota de concorrência e escopo:** `update_option( ..., time(), false )` é uma estratégia *best-effort* (não atômica sob escritas simultâneas no mesmo segundo) e invalida apenas queries ligadas ao slug do CCT. Consultas SQL customizadas ou *Merged Queries* exigem hooks específicos do projeto. Confirme também o nome e os parâmetros do hook de atualização na versão instalada do JetEngine.

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine\Cache;

use Jet_Engine\Query_Builder\Manager;

function get_cached_query_items( int $query_id, string $cct_slug, int $ttl = HOUR_IN_SECONDS ): array {
	$query_id = absint( $query_id );
	$cct_slug = sanitize_key( $cct_slug );

	if ( $query_id <= 0 || '' === $cct_slug || ! class_exists( Manager::class ) ) {
		return [];
	}

	$paged         = max( 1, absint( get_query_var( 'paged', 1 ) ) );
	$cache_version = (int) get_option( 'jet_cct_cache_ver_' . $cct_slug, 1 );
	$transient_key = 'jet_query_' . $query_id . '_v' . $cache_version . '_p' . $paged;
	$items         = get_transient( $transient_key );

	if ( false === $items ) {
		$query = Manager::instance()->get_query_by_id( $query_id );

		if ( ! $query ) {
			return [];
		}

		$query->setup_query();
		$items = $query->get_items();
		set_transient( $transient_key, is_array( $items ) ? $items : [], $ttl );
	}

	return is_array( $items ) ? $items : [];
}
```

Registre o hook de invalidação no bootstrap do plugin (ex.: `meu-plugin-jetengine.php` ou `src/Hooks/CacheHooks.php`):

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine\Hooks;

add_action(
	'jet-engine/custom-content-types/updated-item',
	static function( array $item, int $item_id, object $cct ): void {
		if ( ! method_exists( $cct, 'get_arg' ) ) {
			return;
		}
		$slug = sanitize_key( (string) $cct->get_arg( 'slug', '' ) );
		if ( '' !== $slug ) {
			update_option( 'jet_cct_cache_ver_' . $slug, time(), false );
		}
	},
	10,
	3
);
```

---

## 2. Validação de Slug e CRUD Seguro em CCTs

Sempre valide o slug contra os tipos registrados em `Module::instance()->manager->get_content_types()` antes de consultar `wp_jet_cct_<slug>`. Restrinja mutações (`insert`, `update`, `delete`) com `current_user_can()`, `wp_verify_nonce()` e sanitização de cada campo.

> **Nota de autoload:** `get_cached_query_items()` (Seção 1) e `jetengine_get_cct()` (abaixo) são helpers procedurais em namespaces distintos. Se o projeto usar PSR-4 via `composer.json`, carregue esses arquivos via `"autoload": { "files": [ "src/helpers.php" ] }` ou encapsule-os em classes estáticas.

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine;

use Jet_Engine\Modules\Custom_Content_Types\Module;

function jetengine_get_cct( string $cct_slug ): ?object {
	if ( ! class_exists( Module::class ) ) {
		return null;
	}

	$slug       = sanitize_key( $cct_slug );
	$registered = Module::instance()->manager->get_content_types();

	if ( '' === $slug || ! is_array( $registered ) || ! array_key_exists( $slug, $registered ) ) {
		return null;
	}

	return $registered[ $slug ];
}

$content_type = jetengine_get_cct( 'imoveis' );

if ( $content_type ) {
	// Leitura pública (filtrando apenas publicados).
	$items = $content_type->db->query(
		[
			[
				'field'    => 'cct_status',
				'operator' => '=',
				'value'    => 'publish',
				'type'     => 'CHAR',
			],
		],
		10,
		0,
		[ 'orderby' => '_ID', 'order' => 'DESC' ]
	);

	// Escrita protegida por capability, nonce e sanitização.
	if (
		current_user_can( 'edit_posts' )
		&& isset( $_POST['jet_cct_nonce'] )
		&& wp_verify_nonce( sanitize_text_field( wp_unslash( $_POST['jet_cct_nonce'] ) ), 'jet_cct_create' )
	) {
		$titulo = isset( $_POST['titulo'] ) ? sanitize_text_field( wp_unslash( $_POST['titulo'] ) ) : '';
		$preco  = isset( $_POST['preco'] ) ? absint( $_POST['preco'] ) : 0;

		if ( '' !== $titulo ) {
			$new_id = $content_type->db->insert( [
				'titulo'     => $titulo,
				'preco'      => $preco,
				'cct_status' => 'publish',
			] );

			if ( $new_id ) {
				// Substitua pelo payload real de atualização (ex.: novo preço vindo de outro endpoint/etapa).
				$content_type->db->update(
					[ 'preco' => $preco ],
					[ '_ID'   => (int) $new_id ]
				);
			}
		}
	}

	// Exclusão protegida por capability e nonce.
	if (
		current_user_can( 'edit_posts' )
		&& isset( $_POST['jet_cct_delete_nonce'] )
		&& wp_verify_nonce( sanitize_text_field( wp_unslash( $_POST['jet_cct_delete_nonce'] ) ), 'jet_cct_delete' )
	) {
		$item_id = isset( $_POST['item_id'] ) ? absint( $_POST['item_id'] ) : 0;
		if ( $item_id > 0 ) {
			$content_type->db->delete( [ '_ID' => $item_id ] );
		}
	}
}
```

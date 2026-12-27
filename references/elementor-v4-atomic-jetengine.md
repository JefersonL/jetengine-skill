# Boilerplate: Elementor v4 Atomic Widget + JetEngine Query Builder

Use esta estrutura base sempre que precisar criar um **Atomic Widget nativo do Elementor v4** que consome itens de uma consulta do **JetEngine Query Builder** ou **CCT**.

## 1. Classe do Atomic Widget (`src/Widgets/Atomic_Jet_Query_List.php`)

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine\Widgets;

use Elementor\Modules\AtomicWidgets\Elements\Atomic_Widget_Base;
use Elementor\Modules\AtomicWidgets\Controls\Section;
use Elementor\Modules\AtomicWidgets\Controls\Types\Select_Control;
use Elementor\Modules\AtomicWidgets\Controls\Types\Text_Control;
use Elementor\Modules\AtomicWidgets\PropTypes\Primitives\String_Prop_Type;

class Atomic_Jet_Query_List extends Atomic_Widget_Base
{

	public static function get_element_type(): string
	{
		return 'atomic-jet-query-list';
	}

	public function get_title(): string
	{
		return esc_html__( 'JetEngine Atomic Query List', 'jetengine-skill' );
	}

	public function get_icon(): string
	{
		return 'eicon-post-list';
	}

	public function get_categories(): array
	{
		return [ 'general' ];
	}

	public static function has_element_caching(): bool
	{
		return false;
	}

	protected static function define_props(): array
	{
		return [
			'query_id'   => String_Prop_Type::make()->default( '' ),
			'wrapper_id' => String_Prop_Type::make()->default( 'jet-atomic-grid' ),
		];
	}

	protected function define_controls(): array
	{
		$query_options = [];

		if ( class_exists( '\Jet_Engine\Query_Builder\Manager' ) ) {
			$queries = \Jet_Engine\Query_Builder\Manager::instance()->get_queries_for_options();
			foreach ( $queries as $id => $label ) {
				if ( ! empty( $id ) ) {
					$query_options[] = [
						'value' => (string) $id,
						'label' => esc_html( $label ),
					];
				}
			}
		}

		return [
			Section::make()
				->set_label( esc_html__( 'Configuração JetEngine', 'jetengine-skill' ) )
				->set_items( [
					Select_Control::bind_to( 'query_id' )
						->set_label( esc_html__( 'Query do JetEngine', 'jetengine-skill' ) )
						->set_options( $query_options ),

					Text_Control::bind_to( 'wrapper_id' )
						->set_label( esc_html__( 'ID CSS (JetSmartFilters)', 'jetengine-skill' ) ),
				] ),
		];
	}

	protected function render(): void
	{
		$settings   = $this->get_atomic_settings();
		$query_id   = ! empty( $settings['query_id'] ) ? absint( $settings['query_id'] ) : 0;
		$wrapper_id = ! empty( $settings['wrapper_id'] ) ? sanitize_html_class( $settings['wrapper_id'] ) : 'jet-atomic-grid';

		if ( ! $query_id || ! class_exists( '\Jet_Engine\Query_Builder\Manager' ) ) {
			return;
		}

		$query = \Jet_Engine\Query_Builder\Manager::instance()->get_query_by_id( $query_id );

		if ( ! $query ) {
			return;
		}

		// Paginação: o Query Builder lê 'paged' automaticamente quando configurado na Query.
		// Para paginação customizada, aplique $paged = max( 1, absint( get_query_var( 'paged', 1 ) ) ) nos args da query.
		$query->setup_query();
		$items = $query->get_items();

		if ( empty( $items ) ) {
			return;
		}

		// Integração JetSmartFilters: o ID CSS abaixo deve corresponder exatamente ao campo "Query ID" no widget de filtro.
		echo '<div id="' . esc_attr( $wrapper_id ) . '" class="jet-atomic-list" data-jet-filter-id="' . esc_attr( $wrapper_id ) . '">';

		foreach ( $items as $item ) {
			$item_id = 0;
			if ( function_exists( 'jet_engine' ) && jet_engine()->listings && jet_engine()->listings->data ) {
				$item_id = jet_engine()->listings->data->get_current_object_id( $item );
			}
			$item_id = absint( $item_id );
			$title   = is_object( $item ) && isset( $item->post_title )
				? $item->post_title
				: ( isset( $item->titulo ) ? $item->titulo : '#' . $item_id );

			echo '<article class="jet-atomic-list__item"' . ( $item_id > 0 ? ' data-id="' . esc_attr( (string) $item_id ) . '"' : '' ) . '>';
			echo '<h3>' . esc_html( $title ) . '</h3>';
			echo '</article>';
		}

		echo '</div>';
	}
}
```

## 2. Registro no Plugin/Tema (`functions.php` ou plugin principal)

```php
<?php
declare(strict_types=1);

add_action( 'elementor/widgets/register', function( $widgets_manager ) {
	if ( class_exists( '\Elementor\Modules\AtomicWidgets\Elements\Atomic_Widget_Base' ) ) {
		require_once __DIR__ . '/src/Widgets/Atomic_Jet_Query_List.php';
		$widgets_manager->register( new \MeuProjeto\JetEngine\Widgets\Atomic_Jet_Query_List() );
	}
} );
```

## 3. Cache Transitório Opcional

Para reduzir consultas ao Query Builder em cada carregamento, envolva `get_items()` em um transient chaveado pelo `query_id`:

```php
<?php
declare(strict_types=1);

$transient_key = 'jet_atomic_query_' . absint( $query_id );
$items = get_transient( $transient_key );

if ( false === $items && class_exists( '\Jet_Engine\Query_Builder\Manager' ) ) {
    $query = \Jet_Engine\Query_Builder\Manager::instance()->get_query_by_id( $query_id );
    if ( $query ) {
        $query->setup_query();
        $items = $query->get_items();
        set_transient( $transient_key, $items, HOUR_IN_SECONDS );
    }
}
```

Invalidar o transient quando a Query do JetEngine for atualizada via painel.

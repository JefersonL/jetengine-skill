---
name: jetengine-skill
description: Arquitetura, desenvolvimento PHP/JS, integração com Elementor Free e automação via MCP para Crocoblock JetEngine (Query Builder, CCTs, Relations, Macros, Dynamic Tags e Listing Grids). Use para criar CPTs, CCTs, consultas dinâmicas, widgets customizados do Elementor consumindo dados do JetEngine ou ao operar o JetEngine MCP Server. Não use para temas estáticos sem dados dinâmicos ou para sites que dependem exclusivamente do Elementor Pro.
---

# Crocoblock JetEngine & Elementor Free Development Skill

Esta skill define os padrões técnicos obrigatórios para desenvolver recursos dinâmicos com **JetEngine** (v3.9+) integrados ao **Elementor Free** e ao **JetEngine MCP Server**.

---

## 1. Regras de Ouro (Architecture & Constraints)

1. **Zero Dependência do Elementor Pro:** Nunca sugira ou utilize `Loop Grid`, `Theme Builder` ou `Dynamic Tags` nativos do Elementor Pro. Toda listagem dinâmica, template condicional ou dado dinâmico deve ser resolvido via **JetEngine** (Listings, Dynamic Field/Image/Link/Repeater, Dynamic Visibility) ou via **Widgets/Tags customizados em PHP**.
2. **Lifecycle Hook Obrigatório:** Nunca acesse instâncias de CCTs, Query Builder ou Relations antes do hook `init` com prioridade `>= 12` (ex: `add_action( 'init', 'callback', 15 );`), pois os módulos dinâmicos do JetEngine ainda não foram registrados antes disso.
3. **CCTs não são Posts:** Custom Content Types possuem tabelas próprias no banco (`wp_jet_cct_<slug>`). Nunca use `WP_Query`, `get_post_meta()`, `wp_insert_post()` ou `wp_update_post()` para manipular CCTs.
4. **Tipagem Estrita:** Todos os arquivos PHP devem iniciar com `declare(strict_types=1);` e usar namespaces, tipo de retorno e tipo de parâmetros.
5. **Sanitização e Escape:** Toda entrada deve ser sanitizada e toda saída escapada (`esc_html()`, `esc_url()`, `esc_attr()`, `wp_kses_post()`).
6. **Segurança:** Verifique `current_user_can()` e valide nonces (`wp_verify_nonce()`) antes de expor dados ou permitir gravação.
7. **Validação de CCT:** Antes de acessar `wp_jet_cct_<slug>`, valide o slug contra a lista registrada pelo JetEngine (helper na seção 4).

---

## 2. Operação via JetEngine MCP Server

Quando o servidor MCP nativo do JetEngine estiver conectado ao workspace:

- **Fluxo de Criação Estrutural:** Sempre prefira criar **CPTs, Taxonomias, Meta Boxes, CCTs, Glossaries, Relations e Queries do Query Builder** via ferramentas MCP antes de escrever código PHP, garantindo que os schemas fiquem registrados no banco e editáveis pelo painel do WordPress.
- **Ordem de Execução:**
  1. Listar/inspecionar estruturas existentes antes de criar duplicatas.
  2. Criar Glossaries/Taxonomias primeiro (se forem fonte de opções de campos).
  3. Criar CPTs ou CCTs com seus respectivos `meta_fields`.
  4. Criar Relations (se houver relacionamento 1:1, 1:N ou N:N).
  5. Criar a Query no **Query Builder** e anotar o `query_id` gerado para uso nos widgets ou listings.
- **Endpoint:** Confirme o endpoint real do MCP Server (`wp-json/jet-engine/v1/mcp/` ou versão superior) e o método de autenticação exigido (nonce ou application password).

---

## 3. Query Builder PHP API

Use o Query Builder como fonte única de verdade para consultas complexas (Posts, CCTs, SQL, REST API, Relations, Repeater, Merged Queries), compartilhando a mesma regra entre o painel e o código PHP.

### Executar uma Query por ID

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine;

use Jet_Engine\Query_Builder\Manager;

if ( class_exists( Manager::class ) ) {
    $query = Manager::instance()->get_query_by_id( $query_id );

    if ( $query ) {
        $query->setup_query();
        $items = $query->get_items();
    }
}
```

### Filtrar Itens Antes da Renderização

```php
<?php
declare(strict_types=1);

add_filter(
    'jet-engine/query-builder/query/items',
    static function( array $items, object $query ): array {
        if ( (int) $query->id === 128 ) {
            usort( $items, static function( $a, $b ) {
                return (int) ( $a->preco ?? 0 ) <=> (int) ( $b->preco ?? 0 );
            } );
        }
        return $items;
    },
    10,
    2
);
```

### Obter ID do Objeto Atual (Agnóstico: Post, CCT, Term, User)

```php
<?php
declare(strict_types=1);

$object_id = jet_engine()->listings->data->get_current_object_id( $item );
```

### Cache Transitório por Query

Para consultas pesadas (SQL ou REST API), envolva os resultados em transient com expiração configurável. Use chave versionada com `query_id` + `paged` para evitar colisão de paginação e invalidar múltiplas queries/páginas sem loops.

```php
<?php
declare(strict_types=1);

$paged         = max( 1, (int) get_query_var( 'paged', 1 ) );
$cache_version = (int) get_option( 'jet_cct_cache_ver_imoveis', 1 );
$transient_key = 'jet_query_' . absint( $query_id ) . '_v' . $cache_version . '_p' . $paged;
$items         = get_transient( $transient_key );

if ( false === $items ) {
    $query = Manager::instance()->get_query_by_id( $query_id );

    if ( $query ) {
        $query->setup_query();
        $items = $query->get_items();
        set_transient( $transient_key, $items, HOUR_IN_SECONDS );
    }
}

add_action( 'jet-engine/custom-content-types/updated-item', static function( array $item, int $item_id, object $cct ): void {
    $slug = sanitize_key( $cct->get_arg( 'slug', '' ) );
    if ( '' !== $slug ) {
        update_option( 'jet_cct_cache_ver_' . $slug, time(), false );
    }
}, 10, 3 );
```

Note: confirme na versão instalada do JetEngine o nome e os parâmetros exatos do hook de atualização do CCT antes de registrar a invalidação.

---

## 4. Custom Content Types (CCT) PHP API

Sempre interaja com CCTs através do `Module::instance()->manager`. Mutations exigem checagem de capability e nonce. Valide o slug do CCT antes de acessar tabelas `wp_jet_cct_<slug>`.

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine;

use Jet_Engine\Modules\Custom_Content_Types\Module;

function jetengine_get_cct( string $cct_slug ): ?object {
    if ( ! class_exists( Module::class ) ) {
        return null;
    }
    $content_type = Module::instance()->manager->get_content_types( $cct_slug );
    if ( ! $content_type ) {
        return null;
    }
    return $content_type;
}

$cct_slug = 'imoveis';
$content_type = jetengine_get_cct( $cct_slug );

if ( $content_type ) {
    $args = [
        [
            'field'    => 'cct_status',
            'operator' => '=',
            'value'    => 'publish',
            'type'     => 'CHAR',
        ],
        [
            'field'    => 'preco',
            'operator' => '<=',
            'value'    => 500000,
            'type'     => 'NUMERIC',
        ],
    ];
    $items = $content_type->db->query( $args, 10, 0, [ 'orderby' => '_ID', 'order' => 'DESC' ] );

    if (
        current_user_can( 'edit_posts' )
        && isset( $_POST['jet_cct_nonce'] )
        && wp_verify_nonce( sanitize_text_field( wp_unslash( $_POST['jet_cct_nonce'] ) ), 'jet_cct_create' )
    ) {
        $new_id = $content_type->db->insert( [
            'titulo'     => 'Apartamento Centro',
            'preco'      => 450000,
            'cct_status' => 'publish',
        ] );

        if ( $new_id ) {
            $content_type->db->update(
                [ 'preco' => 430000 ],
                [ '_ID'   => (int) $new_id ]
            );
        }
    }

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

---

## 5. Relations API (Relacionamentos)

Para consultar filhos ou pais relacionados sem queries SQL manuais. Operações de escrita devem ser encapsuladas em camada de serviço com validação. A assinatura de `get_active_relations()` e `update()` pode variar entre versões do JetEngine — verifique a versão instalada.

```php
<?php
declare(strict_types=1);

$relation_id = 45;
$relation = jet_engine()->relations->get_active_relations( $relation_id );

if ( $relation ) {
    $children_ids = $relation->get_children( $parent_id, 'ids' );

    $parent_ids = $relation->get_parents( $child_id, 'ids' );

    $relation->update( $parent_id, $child_id );
}
```

---

## 6. Macros & Dynamic Tags Customizadas (Ponte JetEngine <-> Elementor Free)

### Executar Macros do JetEngine no PHP

```php
<?php
declare(strict_types=1);

$current_id = jet_engine()->listings->macros->do_macros( '%current_id%' );
$meta_val   = jet_engine()->listings->macros->do_macros( '%meta|nome_do_campo%' );
```

### Registrar Macro Customizada

Declare a classe no namespace/arquivo PSR-4 e apenas instancie dentro do hook, evitando `Cannot declare class` em reexecuções ou testes.

```php
<?php
declare(strict_types=1);

namespace MeuProjeto\JetEngine\Macros;

use Jet_Engine\Base\Macros\Base;

class Custom_Project_Macro extends Base
{
    public function macros_tag(): string
    {
        return 'custom_project_token';
    }

    public function macros_name(): string
    {
        return esc_html__( 'Custom Project Token', 'jetengine-skill' );
    }

    public function macros_callback( array $args = [] ): string
    {
        return 'valor_dinamico';
    }
}
```

```php
<?php
declare(strict_types=1);

use MeuProjeto\JetEngine\Macros\Custom_Project_Macro;

add_action( 'jet-engine/register-macros', static function() {
    new Custom_Project_Macro();
} );
```

### Padrão de Controle em Widgets Customizados (Elementor v3 Clássico vs. v4 Atomic)

- **Widgets Clássicos (`\Elementor\Widget_Base`):**
  - Use `SELECT2` com `\Jet_Engine\Query_Builder\Manager::instance()->get_queries_for_options()` para selecionar a query no painel.
  - Ative `'dynamic' => [ 'active' => true ]` nos controles para aceitar Dynamic Tags do JetEngine.
- **Atomic Widgets (Elementor v4 — `Atomic_Widget_Base`):**
  - Nunca use `register_controls()` ou `add_control()`. Defina as propriedades tipadas em `define_props()` e mapeie a UI em `define_controls()`.
  - Como o JetEngine retorna dados dinâmicos em tempo real (CCTs/Queries), **desative o cache estático** do Atomic Widget retornando `false` em `has_element_caching()` sempre que o widget depender de consultas variáveis ou filtros AJAX do JetSmartFilters.
  - Consulte o template completo em `references/elementor-v4-atomic-jetengine.md` antes de criar qualquer Atomic Widget conectado ao JetEngine. As seções obrigatórias são: **1. Classe do Atomic Widget** (schema de props, controles e renderização) e **2. Registro no Plugin/Tema**.

---

## 7. Performance, DOM e Auditoria (JetEngine + Elementor)

Ao auditar ou otimizar páginas com JetEngine:

- **Redução de DOM Bloat:** Evite aninhar múltiplos `Listing Grids` um dentro do outro. Quando precisar de estruturas complexas, substitua o `Listing Grid` por um **Widget Customizado do Elementor** que executa `$query->get_items()` e cospe HTML semântico limpo.
- **Cache de Queries:** Ative o cache nativo nas configurações da Query no Query Builder (`Cache Query` + `Cache Expires`) para consultas SQL ou REST API pesadas. Use transients em PHP para cache adicional quando necessário.
- **Paginação:** Adicione suporte a `paged` e links de navegação para evitar renderizar centenas de itens de uma vez.
- **Lazy Loading:** Adicione `loading="lazy"` em imagens dinâmicas renderizadas pelo widget.
- **Módulos Ociosos:** Desative em *JetEngine > Modules* todos os módulos não utilizados no projeto (ex: *Map Listings*, *Profile Builder*, *Data Stores*, *Calendar*) para evitar carregamento de scripts e queries extras.
- **JetSmartFilters:** Ao conectar filtros AJAX a um widget customizado, envolva o loop em um container com um ID CSS fixo e passe esse seletor como *Query ID* no filtro. Garanta que o widget emita `data-jet-filter-id` para o seletor JS do JetSmartFilters.

---

## 8. Edge Cases e Depuração

- Quando `Jet_Engine\Query_Builder\Manager` não estiver carregado (plugin desativado), retorne graceful degradation sem quebrar a página.
- CCTs com status `draft` ou `private` não devem ser listados em consultas públicas sem verificação de capability.
- Habilite `WP_DEBUG_LOG` para logar erros do Query Builder e Relations.
- Valide o slug do CCT contra a lista registrada pelo JetEngine antes de acessar tabelas `wp_jet_cct_<slug>`.

---

## 9. Estrutura Recomendada no Plugin/Tema WordPress

Ao implementar widgets e integrações JetEngine em um plugin ou tema filho:

```text
meu-plugin-jetengine/
├── composer.json
├── meu-plugin-jetengine.php
├── src/
│   ├── Widgets/
│   │   └── Atomic_Jet_Query_List.php
│   ├── Macros/
│   │   └── Custom_Project_Macro.php
│   └── Integrations/
│       └── JetSmartFilters.php
├── languages/
│   └── jetengine-skill.pot
└── tests/
    └── QueryBuilderTest.php
```

Use autoload PSR-4 via Composer e inclua testes de unidade para funções de CCT e Query Builder.

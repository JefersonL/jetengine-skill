---
name: jetengine-skill
description: Arquitetura, desenvolvimento PHP/JS, integração com Elementor Free e automação via MCP para Crocoblock JetEngine (Query Builder, CCTs, Relations, Macros, Dynamic Tags e Listing Grids). Use sempre que criar CPTs, CCTs, consultas dinâmicas, widgets customizados do Elementor consumindo dados do JetEngine ou ao operar o JetEngine MCP Server.
---

# Crocoblock JetEngine & Elementor Free Development Skill

Esta skill define os padrões técnicos obrigatórios para desenvolver recursos dinâmicos com **JetEngine** (v3.8+) integrados ao **Elementor Free** e ao **JetEngine MCP Server**.

---

## 1. Regras de Ouro (Architecture & Constraints)

1. **Zero Dependência do Elementor Pro:** Nunca sugira ou utilize `Loop Grid`, `Theme Builder` ou `Dynamic Tags` nativos do Elementor Pro. Toda listagem dinâmica, template condicional ou dado dinâmico deve ser resolvido via **JetEngine** (Listings, Dynamic Field/Image/Link/Repeater, Dynamic Visibility) ou via **Widgets/Tags customizados em PHP**.
2. **Lifecycle Hook Obrigatório:** Nunca acesse instâncias de CCTs, Query Builder ou Relations antes do hook `init` com prioridade `>= 12` (ex: `add_action( 'init', 'callback', 15 );`), pois os módulos dinâmicos do JetEngine ainda não foram registrados antes disso.
3. **CCTs não são Posts:** Custom Content Types possuem tabelas próprias no banco (`wp_jet_cct_<slug>`). Nunca use `WP_Query`, `get_post_meta()`, `wp_insert_post()` ou `wp_update_post()` para manipular CCTs.
4. **Sanitização e Escape:** Todo output renderizado em widgets customizados ou callbacks deve usar `esc_html()`, `esc_url()`, `esc_attr()` ou `wp_kses_post()`.

---

## 2. Operação via JetEngine MCP Server

Quando o servidor MCP nativo do JetEngine (`wp-json/jet-engine/v1/mcp/`) estiver conectado ao workspace:

- **Fluxo de Criação Estrutural:** Sempre prefira criar **CPTs, Taxonomias, Meta Boxes, CCTs, Glossaries, Relations e Queries do Query Builder** via ferramentas MCP antes de escrever código PHP, garantindo que os schemas fiquem registrados no banco e editáveis pelo painel do WordPress.
- **Ordem de Execução:**
  1. Listar/inspecionar estruturas existentes antes de criar duplicatas.
  2. Criar Glossaries/Taxonomias primeiro (se forem fonte de opções de campos).
  3. Criar CPTs ou CCTs com seus respectivos `meta_fields`.
  4. Criar Relations (se houver relacionamento 1:1, 1:N ou N:N).
  5. Criar a Query no **Query Builder** e anotar o `query_id` gerado para uso nos widgets ou listings.

---

## 3. Query Builder PHP API

Use o Query Builder como fonte única de verdade para consultas complexas (Posts, CCTs, SQL, REST API, Relations, Repeater, Merged Queries), compartilhando a mesma regra entre o painel e o código PHP.

### Executar uma Query por ID
```php
if ( class_exists( '\Jet_Engine\Query_Builder\Manager' ) ) {
    \(query = \Jet_Engine\Query_Builder\Manager::instance()->get_query_by_id(\)query_id );

    if ( \(query ) {\)query->setup_query();
        items = query->get_items(); // Retorna array de objetos (WP_Post, stdClass para CCT/SQL, WP_Term, etc.)
    }
}
```

### Filtrar Itens Antes da Renderização
```php
add_filter( 'jet-engine/query-builder/query/items', function( items, query ) {
    if ( (int) \(query->id === 128 ) { // Modifique\)items aqui
    }
    return \$items;
}, 10, 2 );
```

### Obter ID do Objeto Atual (Agnóstico: Post, CCT, Term, User)
```php
\(object_id = jet_engine()->listings->data->get_current_object_id(\)item );
```

---

## 4. Custom Content Types (CCT) PHP API

Sempre interaja com CCTs através do `Module::instance()->manager`:

```php
\$cct_slug = 'imoveis'; // Sem o prefixo 'jet-cct-'
\(content_type = \Jet_Engine\Modules\Custom_Content_Types\Module::instance()->manager->get_content_types(\)cct_slug );

if ( \(content_type ) { // 1. Consultar itens\)args = [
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
    items = content_type->db->query( args, limit = 10, offset = 0, order = [ 'orderby' => '_ID', 'order' => 'DESC' ] );

    // 2. Inserir item
    \(new_id =\)content_type->db->insert( [
        'titulo'     => 'Apartamento Centro',
        'preco'      => 450000,
        'cct_status' => 'publish',
    ] );

    // 3. Atualizar item
    \$content_type->db->update(
        [ 'preco' => 430000 ],
        [ '_ID'   => \$new_id ]
    );

    // 4. Deletar item
    \(content_type->db->delete( [ '_ID' =>\)new_id ] );
}
```

---

## 5. Relations API (Relacionamentos)

Para consultar filhos ou pais relacionados sem queries SQL manuais:

```php
\$relation_id = 45; // ID da relação em JetEngine > Relations
\(relation = jet_engine()->relations->get_active_relations(\)relation_id );

if ( \$relation ) {
    // Obter IDs dos filhos de um pai
    \$children_ids = \(relation->get_children(\)parent_id, 'ids' );

    // Obter IDs dos pais de um filho
    \$parent_ids = \(relation->get_parents(\)child_id, 'ids' );

    // Criar vínculo programaticamente
    \$relation->update( \(parent_id,\)child_id );
}
```

---

## 6. Macros & Dynamic Tags Customizadas (Ponte JetEngine <-> Elementor Free)

### Executar Macros do JetEngine no PHP
```php
\(current_id = jet_engine()->listings->macros->do_macros( '\%current_id\%' );\)meta_val   = jet_engine()->listings->macros->do_macros( '%meta|nome_do_campo%' );
```

### Registrar Macro Customizada
```php
add_action( 'jet-engine/register-macros', function() {
    class Custom_Project_Macro extends \Jet_Engine\Base\Macros\Base {
        public function macros_tag() {
            return 'custom_project_token';
        }
        public function macros_name() {
            return esc_html__( 'Custom Project Token', 'text-domain' );
        }
        public function macros_callback( \$args = [] ) {
            return 'valor_dinamico';
        }
    }
    new Custom_Project_Macro();
} );
```

### Padrão de Controle em Widgets Customizados (Elementor v3 Clássico vs. v4 Atomic)
- **Widgets Clássicos (`\Elementor\Widget_Base`):**
  - Use `SELECT2` com `\Jet_Engine\Query_Builder\Manager::instance()->get_queries_for_options()` para selecionar a query no painel.
  - Ative `'dynamic' => [ 'active' => true ]` nos controles para aceitar Dynamic Tags do JetEngine.
- **Atomic Widgets (Elementor v4 — `Atomic_Widget_Base`):**
  - Nunca use `register_controls()` ou `add_control()`. Defina as propriedades tipadas em `define_props()` (ex: `String_Prop_Type::make()->default( '' )` para receber o `query_id`) e mapeie a UI em `define_controls()`.
  - Como o JetEngine retorna dados dinâmicos em tempo real (CCTs/Queries), **desative o cache estático** do Atomic Widget retornando `false` em `has_element_caching()` sempre que o widget depender de consultas variáveis ou filtros AJAX do JetSmartFilters.
  - Consulte o template completo em `references/elementor-v4-atomic-jetengine.md` antes de criar qualquer Atomic Widget conectado ao JetEngine.

---

## 7. Performance, DOM e Auditoria (JetEngine + Elementor)

Ao auditar ou otimizar páginas com JetEngine:
- **Redução de DOM Bloat:** Evite aninhar múltiplos `Listing Grids` um dentro do outro. Quando precisar de estruturas complexas (ex: carrossel customizado com GSAP ou grid assimétrico), substitua o `Listing Grid` por um **Widget Customizado do Elementor** que executa `$query->get_items()` e cospe HTML semântico limpo.
- **Cache de Queries:** Ative o cache nativo nas configurações da Query no Query Builder (`Cache Query` + `Cache Expires`) para consultas SQL ou REST API pesadas.
- **Módulos Ociosos:** Desative em *JetEngine > Modules* todos os módulos não utilizados no projeto (ex: *Map Listings*, *Profile Builder*, *Data Stores*, *Calendar*) para evitar carregamento de scripts e queries extras.
- **JetSmartFilters:** Ao conectar filtros AJAX a um widget customizado, envolva o loop em um container com um ID CSS fixo e passe esse seletor como *Query ID* no filtro.

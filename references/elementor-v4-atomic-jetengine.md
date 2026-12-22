# Boilerplate: Elementor v4 Atomic Widget + JetEngine Query Builder

Use esta estrutura base sempre que precisar criar um **Atomic Widget nativo do Elementor v4** que consome itens de uma consulta do **JetEngine Query Builder** ou **CCT**.

## 1. Classe do Atomic Widget (`widgets/class-atomic-jet-query-list.php`)

```php
<?php
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

use Elementor\Modules\AtomicWidgets\Elements\Atomic_Widget_Base;
use Elementor\Modules\AtomicWidgets\Controls\Section;
use Elementor\Modules\AtomicWidgets\Controls\Types\Select_Control;
use Elementor\Modules\AtomicWidgets\Controls\Types\Text_Control;
use Elementor\Modules\AtomicWidgets\PropTypes\Primitives\String_Prop_Type;

class Atomic_Jet_Query_List extends Atomic_Widget_Base {

	public static function get_element_type(): string {
		return 'atomic-jet-query-list';
	}

	public function get_title(): string {
		return esc_html__( 'JetEngine Atomic Query List', 'text-domain' );
	}

	public function get_icon(): string {
		return 'eicon-post-list';
	}

	public function get_categories(): array {
		return [ 'general' ];
	}

	/**
	 * Obrigatório: desativa o cache estático do Elementor v4 para dados dinâmicos do JetEngine.
	 */
	public static function has_element_caching(): bool {
		return false;
	}

	/**
	 * Define o schema de dados (Props Tipadas do Elementor v4).
	 */
	protected static function define_props(): array {
		return [
			'query_id'  => String_Prop_Type::make()->default( '' ),
			'wrapper_id' => String_Prop_Type::make()->default( 'jet-atomic-grid' ),
		];
	}

	/**
	 * Define os controles visuais no painel do editor v4.
	 */
	protected function define_controls(): array {
		\$query_options = [];

		if ( class_exists( '\Jet_Engine\Query_Builder\Manager' ) ) {
			\$queries = \Jet_Engine\Query_Builder\Manager::instance()->get_queries_for_options();
			foreach ( \$queries as id => label ) {
				if ( ! empty( \(id ) ) {\)query_options[] = [
						'value' => (string) \$id,
						'label' => esc_html( \$label ),
					];
				}
			}
		}

		return [
			Section::make()
				->set_label( esc_html__( 'Configuração JetEngine', 'text-domain' ) )
				->set_items( [
					Select_Control::bind_to( 'query_id' )
						->set_label( esc_html__( 'Query do JetEngine', 'text-domain' ) )
						->set_options( \$query_options ),

					Text_Control::bind_to( 'wrapper_id' )
						->set_label( esc_html__( 'ID CSS (JetSmartFilters)', 'text-domain' ) ),
				] ),
		];
	}

	/**
	 * Renderiza o HTML limpo consumindo os itens do Query Builder.
	 */
	protected function render(): void {
		\$settings   = \(this->get_atomic_settings();\)query_id   = ! empty( \(settings['query_id'] ) ? absint( \)settings['query_id'] ) : 0;
		\$wrapper_id = ! empty( \(settings['wrapper_id'] ) ? sanitize_html_class( \)settings['wrapper_id'] ) : 'jet-atomic-grid';

		if ( ! \$query_id || ! class_exists( '\Jet_Engine\Query_Builder\Manager' ) ) {
			return;
		}

		\(query = \Jet_Engine\Query_Builder\Manager::instance()->get_query_by_id(\)query_id );

		if ( ! \$query ) {
			return;
		}

		\$query->setup_query();
		items = query->get_items();

		if ( empty( \$items ) ) {
			return;
		}

		echo '<div id="' . esc_attr( \$wrapper_id ) . '" class="jet-atomic-list">';

		foreach ( items as item ) {
			\(item_id = jet_engine()->listings->data->get_current_object_id(\)item );
			// Exemplo agnóstico: funciona tanto para WP_Post quanto para stdClass (CCT)
			\$title   = is_object( \(item ) && isset(\)item->post_title )
				? \$item->post_title
				: ( isset( \$item->titulo ) ? \(item->titulo : '#' . \)item_id );

			echo '<article class="jet-atomic-list__item" data-id="' . esc_attr( \$item_id ) . '">';
			echo '<h3>' . esc_html( \$title ) . '</h3>';
			echo '</article>';
		}

		echo '</div>';
	}
}
```

## 2. Registro no Plugin/Tema (`functions.php` ou plugin principal)

```php
add_action( 'elementor/widgets/register', function( \$widgets_manager ) {
	if ( class_exists( '\Elementor\Modules\AtomicWidgets\Elements\Atomic_Widget_Base' ) ) {
		require_once __DIR__ . '/widgets/class-atomic-jet-query-list.php';
		\$widgets_manager->register( new \Atomic_Jet_Query_List() );
	}
} );
```
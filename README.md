# Crocoblock JetEngine Agent Skill (Elementor Free & v4)

Skill modular no formato `SKILL.md` projetada para agentes de IA (**Google Antigravity**, **Claude Code**, **Cursor**) desenvolverem projetos WordPress dinâmicos com **Crocoblock JetEngine (v3.9+)** e **Elementor Free** (incluindo suporte a **Atomic Widgets do Elementor v4**), sem depender do Elementor Pro.

---

## 🎯 O que esta Skill resolve

Ao trabalhar com JetEngine + Elementor Free, agentes de IA costumam cometer erros recorrentes como sugerir recursos exclusivos do Elementor Pro (`Loop Grid`, `Theme Builder`), usar `WP_Query` para consultar Custom Content Types (CCTs) ou congelar listagens dinâmicas no cache estático do Elementor v4.

Esta skill instrui o agente a:
- **Trabalhar 100% com Elementor Free + JetEngine**, bloqueando dependências do Elementor Pro.
- **Operar o JetEngine MCP Server nativo** na ordem estrutural correta (Glossaries/Taxonomias → CPTs/CCTs → Relations → Query Builder).
- **Usar as APIs PHP oficiais** do Query Builder, CCTs, Relations e Macros com tipagem estrita e namespaces.
- **Criar Widgets Customizados (Clássicos e Elementor v4 Atomic)** conectados ao Query Builder com cache dinâmico e compatibilidade com JetSmartFilters.
- **Evitar DOM Bloat** substituindo `Listing Grids` aninhados por widgets customizados com HTML semântico limpo.
- **Aplicar práticas de segurança** (capabilities, nonces, sanitização e escape).

---

## 📁 Estrutura do Repositório

```text
jetengine-skill/
├── SKILL.md                                  # Regras principais, fluxos MCP e APIs PHP
├── README.md                                 # Documentação do repositório
├── LICENSE                                   # Licença MIT
└── references/
    ├── elementor-v4-atomic-jetengine.md      # Boilerplate de Atomic Widget v4 + Query Builder
    └── cct-and-cache-patterns.md             # Cache versionado e CRUD seguro em CCTs
```

---

## 🚀 Como Instalar

### Google Antigravity (Escopo de Projeto)

Clone o repositório diretamente para dentro de `.agent/skills/` na raiz do seu projeto WordPress:

```bash
mkdir -p .agent/skills && git clone https://github.com/JefersonL/jetengine-skill.git .agent/skills/jetengine-skill
```

### Google Antigravity (Escopo Global)

Para deixar a skill disponível em todos os seus workspaces:

```bash
mkdir -p ~/.gemini/antigravity/skills && git clone https://github.com/JefersonL/jetengine-skill.git ~/.gemini/antigravity/skills/jetengine-skill
```

### Claude Code / Outros Agentes compatíveis com `SKILL.md`

```bash
mkdir -p .claude/skills && git clone https://github.com/JefersonL/jetengine-skill.git .claude/skills/jetengine-skill
```

---

## ⚙️ Pré-requisitos Recomendados

- **WordPress** 6.7+
- **PHP** 8.2+
- **JetEngine** 3.9.0+ (com **MCP Server** ativado em *JetEngine > JetEngine > MCP Server* caso queira criação estrutural via IA)
- **Elementor** 3.25+ ou 4.x (Free)

---

## 🔒 Segurança

- Verifique `current_user_can()` antes de expor dados ou permitir gravação via AJAX/REST.
- Valide nonces com `wp_verify_nonce()` em endpoints e filtros AJAX do JetSmartFilters.
- Sanitize toda entrada (`absint()`, `sanitize_text_field()`, `sanitize_html_class()`) e escape toda saída (`esc_html()`, `esc_url()`, `esc_attr()`, `wp_kses_post()`).
- Valide o slug do CCT contra a lista registrada pelo JetEngine antes de acessar tabelas `wp_jet_cct_<slug>`.

---

## 🌍 Internacionalização

No plugin ou tema WordPress consumidor que implementar widgets e macros com esta skill, use `esc_html__()` / `esc_attr__()` com seu text domain e carregue as traduções em `plugins_loaded`:

```php
add_action( 'plugins_loaded', function() {
    load_plugin_textdomain( 'meu-plugin-jetengine', false, dirname( plugin_basename( __FILE__ ) ) . '/languages' );
} );
```

---

## 💡 Exemplos de Prompts para Usar com a Skill

- *"Use a skill jetengine-skill para criar via MCP um CCT de 'imoveis' com campos de preço, bairro e área, e monte uma Query no Query Builder filtrando apenas os publicados."*
- *"Crie um Atomic Widget do Elementor v4 que liste os itens da Query ID 14 do JetEngine com HTML limpo, suporte a JetSmartFilters e cache transitório por query_id."*
- *"Audite este template e substitua o Listing Grid aninhado por um widget customizado em PHP usando a API do Query Builder para reduzir o DOM."*
- *"Adicione paginação e lazy loading ao widget de listagem do JetEngine, com transients para consultas pesadas."*

---

## 📄 Licença

MIT License — sinta-se à vontade para usar, adaptar e contribuir.

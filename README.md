# JetEngine Agent Skill (Elementor Free & v4)

Skill modular no formato `SKILL.md` projetada para agentes de IA (**Google Antigravity**, **Claude Code**, **Cursor**) desenvolverem projetos WordPress dinâmicos com **Crocoblock JetEngine (v3.8+)** e **Elementor Free** (incluindo suporte a **Atomic Widgets do Elementor v4**), sem depender do Elementor Pro.

---

## 🎯 O que esta Skill resolve

Ao trabalhar com JetEngine + Elementor Free, agentes de IA costumam cometer erros recorrentes como sugerir recursos exclusivos do Elementor Pro (`Loop Grid`, `Theme Builder`), usar `WP_Query` para consultar Custom Content Types (CCTs) ou congelar listagens dinâmicas no cache estático do Elementor v4.

Esta skill instrui o agente a:
- **Trabalhar 100% com Elementor Free + JetEngine**, bloqueando dependências do Elementor Pro.
- **Operar o JetEngine MCP Server nativo** (`wp-json/jet-engine/v1/mcp/`) na ordem estrutural correta (Glossaries/Taxonomias → CPTs/CCTs → Relations → Query Builder).
- **Usar as APIs PHP oficiais** do Query Builder, CCTs (`wp_jet_cct_*`), Relations e Macros.
- **Criar Widgets Customizados (Clássicos e Elementor v4 Atomic)** conectados ao Query Builder com cache dinâmico configurado (`has_element_caching() => false`) e compatibilidade com JetSmartFilters.
- **Evitar DOM Bloat** substituindo `Listing Grids` aninhados por widgets customizados com HTML semântico limpo.

---

## 📁 Estrutura do Repositório

```text
jetengine-skill/
├── SKILL.md                                  # Regras principais, fluxos MCP e APIs PHP
├── README.md                                 # Documentação do repositório
├── LICENSE                                   # Licença MIT
└── references/
    └── elementor-v4-atomic-jetengine.md      # Boilerplate de Atomic Widget v4 + Query Builder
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

- **WordPress** 6.5+
- **JetEngine** 3.8.0+ (com **MCP Server** ativado em *JetEngine > JetEngine > MCP Server* caso queira criação estrutural via IA)
- **Elementor** 3.x ou 4.x (Free)

---

## 💡 Exemplos de Prompts para Usar com a Skill

- *"Use a skill jetengine-skill para criar via MCP um CCT de 'imoveis' com campos de preço, bairro e área, e monte uma Query no Query Builder filtrando apenas os publicados."*
- *"Crie um Atomic Widget do Elementor v4 que liste os itens da Query ID 14 do JetEngine com HTML limpo e suporte a JetSmartFilters."*
- *"Audite este template e substitua o Listing Grid aninhado por um widget customizado em PHP usando a API do Query Builder para reduzir o DOM."*

---

## 📄 Licença

MIT License — sinta-se à vontade para usar, adaptar e contribuir.

# Central de Agent Skills

> Repositório centralizado e curado com **Agent Skills portáveis organizadas por categoria e subpasta de tema/tecnologia** ([agentskills.io](https://agentskills.io/) · [skills.sh](https://www.skills.sh/)) para uso no **Antigravity**, Gemini, Claude Code, Cursor e Codex.

- **2.915 skills** com `portable: true` — catálogo **agnóstico de IDE**, sem paths nem dados de projetos/clientes
- **Índice por pasta:** clique em qualquer categoria para navegar pelas subpastas e descrições de cada skill
- **Zero sobrecarga de contexto:** copie para `.agents/skills/` de cada projeto apenas as skills realmente necessárias

---

## Categorias e Subpastas

| Pasta | Subpastas (Tema / Tecnologia) | Qtd. |
| :--- | :--- | :---: |
| [`01-criacao-de-sites/`](./01-criacao-de-sites/README.md)<br>**Criacao De Sites** | `ui-ux-e-design-system` (89), `tailwind-e-css` (29), `3d-webgl-e-canvas` (15), `acessibilidade-e-auditoria` (13), `identidade-visual-e-branding` (10), `ecommerce-e-cms` (2) | 158 |
| [`02-front-end-e-animacoes/`](./02-front-end-e-animacoes/README.md)<br>**Front End E Animacoes** | `design-it` (49), `front-end-geral` (35), `react-e-nextjs` (20), `animacoes-emil-kowalski` (17), `vue-svelte-e-angular` (12), `animacoes-gsap` (10), `animacoes-e-motion-geral` (7) | 150 |
| [`03-programacao-e-back-end/`](./03-programacao-e-back-end/README.md)<br>**Programacao E Back End** | `back-end-e-dev-geral` (295), `apis-e-graphql` (58), `mcp-e-ferramentas` (44), `arquitetura-e-padroes` (34), `nodejs-e-typescript` (25), `python` (22), `go-rust-e-c-cpp` (20), `java-dotnet-php-e-ruby` (17), `super-code-suite` (17), `web3-e-blockchain` (11), `code-review` (7), `robius` (5) | 555 |
| [`04-banco-de-dados/`](./04-banco-de-dados/README.md)<br>**Banco De Dados** | `engenharia-e-ciencia-de-dados` (73), `postgresql-e-sql` (23), `prisma-drizzle-e-orms` (8), `nosql-redis-e-mongo` (5), `supabase-e-firebase` (2) | 111 |
| [`05-seguranca/`](./05-seguranca/README.md)<br>**Seguranca** | `pentest-e-red-team` (101), `devsecops-e-hardening` (76), `auditoria-e-owasp` (53), `seguranca-de-apis-e-cloud` (21), `autenticacao-e-iam` (10) | 261 |
| [`06-automacao-e-n8n/`](./06-automacao-e-n8n/README.md)<br>**Automacao E N8N** | `git-e-workflows-dev` (61), `automacao-e-integracoes` (59), `browser-e-scraping` (26), `n8n` (15) | 161 |
| [`07-video-audio-e-apresentacoes/`](./07-video-audio-e-apresentacoes/README.md)<br>**Video Audio E Apresentacoes** | `video-e-midia-geral` (43), `audio-e-voz` (19), `remotion` (16), `hyperframes` (14), `slides-e-apresentacoes` (3) | 95 |
| [`08-marketing-seo-e-vendas/`](./08-marketing-seo-e-vendas/README.md)<br>**Marketing Seo E Vendas** | `growth-pricing-e-vendas` (110), `seo-e-ai-seo` (96), `email-social-e-outreach` (46), `copywriting-e-conteudo` (45), `ads-e-trafego-pago` (20), `cro-e-conversao` (20), `geo-ai-seo` (16), `boring-marketing` (12), `analytics-e-atribuicao` (4) | 369 |
| [`09-documentos-notas-e-escrita/`](./09-documentos-notas-e-escrita/README.md)<br>**Documentos Notas E Escrita** | `escrita-e-documentacao` (77), `obsidian-e-notas` (16), `office-pdf-docx-xlsx` (10) | 103 |
| [`10-cloud-devops-e-infra/`](./10-cloud-devops-e-infra/README.md)<br>**Cloud Devops E Infra** | `observabilidade-e-sre` (103), `aws` (34), `docker-e-kubernetes` (25), `vercel-netlify-e-deploy` (25), `ci-cd-e-iac` (15), `gcp-e-cloudflare` (14) | 216 |
| [`11-ia-agentes-e-prompts/`](./11-ia-agentes-e-prompts/README.md)<br>**Ia Agentes E Prompts** | `llms-e-mlops` (118), `agentes-e-orquestracao` (74), `prompts-e-contexto` (31), `criacao-de-skills-e-meta` (25), `rag-memoria-e-embeddings` (22) | 270 |
| [`12-mobile-e-games/`](./12-mobile-e-games/README.md)<br>**Mobile E Games** | `desenvolvimento-de-games` (25), `react-native-e-expo` (18), `ios-e-swift` (12), `android-e-flutter` (7) | 62 |
| [`13-testes-qa-e-performance/`](./13-testes-qa-e-performance/README.md)<br>**Testes Qa E Performance** | `qa-e-performance` (40), `testes-unitarios-e-tdd` (16), `e2e-playwright-e-cypress` (11) | 67 |
| [`14-negocios-produto-e-gestao/`](./14-negocios-produto-e-gestao/README.md)<br>**Negocios Produto E Gestao** | `pesquisa-e-produtividade` (167), `estrategia-e-negocios` (38), `financas-e-juridico` (35), `produto-e-brainstorming` (32), `gestao-de-projetos-e-agil` (31), `pesquisa-rh-e-people` (15), `pesquisa-financas` (10), `pesquisa-research` (9) | 337 |

---

## Como usar nos seus projetos

Execute os comandos a partir da **raiz deste repositório** (após clonar). Substitua `/caminho/do/projeto` pelo seu workspace.

### 1. Por projeto — pasta neutra (recomendado)

Copie só o necessário para `.agents/skills/` e referencie no `AGENTS.md` / regras do projeto:

```bash
# Exemplo: site / landing com Tailwind, animações e copy
mkdir -p /caminho/do/projeto/.agents/skills
cp -r 01-criacao-de-sites/ui-ux-e-design-system/ui-ux-pro-max \
      01-criacao-de-sites/tailwind-e-css/tailwind-design-system \
      02-front-end-e-animacoes/animacoes-emil-kowalski/emil-design-eng \
      02-front-end-e-animacoes/animacoes-gsap/gsap-core \
      08-marketing-seo-e-vendas/copywriting-e-conteudo/copywriting \
      /caminho/do/projeto/.agents/skills/
```

### 2. Cursor

| Escopo | Pasta de destino |
| :--- | :--- |
| **Projeto** | `/caminho/do/projeto/.cursor/skills/<nome-da-skill>/` |
| **Global (usuário)** | `~/.cursor/skills/<nome-da-skill>/` |

```bash
# No projeto
mkdir -p /caminho/do/projeto/.cursor/skills
cp -r 08-marketing-seo-e-vendas/copywriting-e-conteudo/copywriting \
      /caminho/do/projeto/.cursor/skills/

# Em todos os projetos (esta máquina)
mkdir -p ~/.cursor/skills
cp -r 05-seguranca/seguranca-de-apis-e-cloud/api-security-best-practices ~/.cursor/skills/
```

No Cursor: **Settings → Rules, Skills, Subagents** — a skill aparece quando a pasta contém `SKILL.md`.

### 3. Claude Code

| Escopo | Pasta de destino |
| :--- | :--- |
| **Projeto** | `/caminho/do/projeto/.claude/skills/<nome-da-skill>/` |
| **Global (usuário)** | `~/.claude/skills/<nome-da-skill>/` |

```bash
# No projeto
mkdir -p /caminho/do/projeto/.claude/skills
cp -r 11-ia-agentes-e-prompts/criacao-de-skills-e-meta/writing-great-skills \
      /caminho/do/projeto/.claude/skills/

# Em todos os projetos (esta máquina)
mkdir -p ~/.claude/skills
cp -r 13-testes-qa-e-performance/qa-e-performance/systematic-debugging ~/.claude/skills/
```

**Claude na web/desktop:** skills do CLI em `.claude/skills` não aparecem na UI hospedada; para upload manual, use um ZIP (cada pasta deve ter `SKILL.md` na raiz). O pacote pode seguir o formato em `11-ia-agentes-e-prompts/criacao-de-skills-e-meta/skill-installer/`.

### 4. OpenAI Codex (CLI)

| Escopo | Pasta de destino |
| :--- | :--- |
| **Global (usuário)** | `~/.codex/skills/<nome-da-skill>/` |
| **Projeto** | `/caminho/do/projeto/.codex/skills/<nome-da-skill>/` (quando o workspace usa skills locais) |

```bash
mkdir -p ~/.codex/skills
cp -r 03-programacao-e-back-end/arquitetura-e-padroes/tdd ~/.codex/skills/

# Opcional: só neste repositório
mkdir -p /caminho/do/projeto/.codex/skills
cp -r 09-documentos-notas-e-escrita/obsidian-e-notas/maintain-codex-wiki \
      /caminho/do/projeto/.codex/skills/
```

O Codex lê `AGENTS.md` na raiz do projeto; skills em `~/.codex/skills/` ficam disponíveis em qualquer workspace.

### 5. Antigravity / Gemini CLI

Para deixar uma skill disponível em **todos** os projetos da máquina:

```bash
mkdir -p ~/.gemini/config/skills
cp -r 05-seguranca/seguranca-de-apis-e-cloud/api-security-best-practices ~/.gemini/config/skills/
```

---

## Padrão de manutenção

- **Somente skills genéricas e portáveis:** skills específicas de projetos internos devem ficar **apenas no respectivo projeto** (ex.: `.agents/skills/` ou `.cursor/skills/` do projeto) e nunca nesta pasta ou repositório.
- **Nova skill:** criar em `<categoria>/<subpasta>/<nome-da-skill>/SKILL.md` (em `kebab-case`) e empacotar o `.skill` sem arquivos temporários (`.DS_Store`, `__MACOSX`).
- **Commits:** seguir os prefixos `feature/`, `fix/`, `refactor/` e `hotfix/` com descrição clara do que mudou.
- **Regra de contexto:** evite instalar centenas de skills ao mesmo tempo no ambiente global; copie para `.agents/skills/` do projeto apenas o necessário.

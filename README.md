# Kiro Dev Workflow

Framework de configuração do [Kiro](https://kiro.dev) para desenvolvimento full stack com agente de IA. Define steerings, skills e workflows que guiam o agente a seguir padrões consistentes de código, documentação e gestão de projeto.

## O que é

Um conjunto de arquivos `.kiro/` prontos para copiar no seu projeto. O agente do Kiro lê esses arquivos automaticamente e segue as regras definidas — sem precisar repetir instruções a cada sessão.

### O que resolve

- Agente "esquece" padrões entre sessões → **steerings** mantêm o contexto
- Código inconsistente (lógica no controller, strings hardcoded) → **coding-guidelines** força o padrão
- Sem processo definido pra features → **workflows** guiam de PRD até implementação
- Documentação desorganizada → **docs-management** define onde cada doc vai
- Perda de contexto ao trocar de sessão → **handoff** salva o estado

## Estrutura

```
.kiro/
├── steering/                      ← contexto do projeto (o agente lê automaticamente)
│   ├── agent.md                   ← quem é o agente, regras invioláveis
│   ├── product.md                 ← produto, público, proposta de valor
│   ├── tech.md                    ← stack, padrão arquitetural, convenções
│   ├── structure.md               ← estrutura de pastas, domínios, naming
│   └── roadmap.md                 ← fases do projeto, ordem de implementação
│
├── skills/                        ← regras especializadas (carregadas sob demanda)
│   ├── coding-guidelines/         ← como escrever código (camadas, enums, simplicidade)
│   ├── frontend-tech/             ← regras do framework frontend
│   ├── frontend-ux/               ← UX, feedback, anti-patterns
│   ├── testing/                   ← quando e como testar
│   ├── conventional-commits/      ← padrão de commits e branches
│   ├── security/                  ← auth, validação, CORS, prompt injection
│   ├── accessibility/             ← WCAG 2.1 AA
│   ├── handoff/                   ← transição entre sessões
│   ├── create-adr/                ← Architecture Decision Records
│   ├── docs-management/           ← organização de documentação
│   ├── docs-writer/               ← como escrever docs técnicos
│   └── perf-web-optimization/     ← Core Web Vitals, caching, PWA
│
└── workflows/                     ← processos de desenvolvimento
    ├── 00-module-design.md        ← design de módulo (features grandes)
    ├── 01-generate-prd.md         ← gerar PRD por funcionalidade
    ├── 02-generate-tasks.md       ← gerar lista de tarefas do PRD
    └── 03-process-task-list.md    ← executar tarefas em ordem
```

## Como usar

### 1. Copiar para o seu projeto

```bash
# Clone este repo
git clone https://github.com/SEU_USER/kiro-dev-workflow.git

# Copie a pasta .kiro para a raiz do seu projeto
cp -r kiro-dev-workflow/.kiro /caminho/do/seu/projeto/
```

Ou copie manualmente a pasta `.kiro/` para a raiz do seu projeto.

### 2. Adaptar os steerings

Os steerings são o contexto do seu projeto. Abra cada arquivo e substitua os placeholders `<!-- ADAPTE: ... -->`:

| Arquivo | O que preencher |
|---|---|
| `steering/agent.md` | Repos, stack, regras invioláveis do seu projeto |
| `steering/product.md` | Produto, público, proposta de valor, modelo de negócio |
| `steering/tech.md` | Stack completa, padrão arquitetural, integrações, convenções |
| `steering/structure.md` | Estrutura de pastas, domínios, naming conventions |
| `steering/roadmap.md` | Fases do projeto e ordem de implementação |

### 3. Adaptar os skills

A maioria dos skills é genérica e funciona sem alteração. Os que precisam de adaptação:

| Skill | O que adaptar |
|---|---|
| `coding-guidelines` | Camadas do backend (seção 5), idioma (seção 7) |
| `frontend-tech` | Stack, estrutura de pastas, regras do framework |
| `frontend-ux` | Identidade visual, componentes específicos do domínio |
| `testing` | Estrutura de testes, exemplo na linguagem do projeto |
| `conventional-commits` | Escopos (domínios do projeto) |

Skills que funcionam sem alteração: `security`, `accessibility`, `handoff`, `create-adr`, `docs-management`, `docs-writer`, `perf-web-optimization`.

### 4. Criar a estrutura de docs

```bash
mkdir -p docs/{produto,modules,prds,tasks,adr}
```

### 5. Usar os workflows

Os workflows definem o processo de desenvolvimento. Use na ordem:

```
Ideia → 00 Module Design → 01 PRD → 02 Tasks → 03 Implementação
```

Para features simples, pule o Module Design e comece pelo PRD.

#### Exemplo de uso no Kiro

```
Você: "Quero implementar sistema de notificações"
Agente: (segue workflow 00 — faz perguntas de negócio, gera module design)

Você: "Gera o PRD de notificações push"
Agente: (segue workflow 01 — faz perguntas, gera PRD completo)

Você: "Gera as tasks do PRD de notificações push"
Agente: (segue workflow 02 — gera lista de tarefas agrupadas por feature)

Você: "Implementa a tarefa 1"
Agente: (segue workflow 03 — cria branch, implementa, commita, sugere PR)
```

## Steerings vs Skills vs Workflows

| Tipo | Quando é lido | Propósito |
|---|---|---|
| **Steering** | Automaticamente, toda sessão | Contexto do projeto (produto, stack, estrutura) |
| **Skill** | Sob demanda, quando relevante | Regras especializadas (como codar, testar, commitar) |
| **Workflow** | Quando o usuário inicia o processo | Processo passo a passo (PRD → tasks → implementação) |

## Fluxo completo de uma feature

```
1. Module Design (se feature grande)
   └── docs/modules/design-{nome}.md

2. PRD
   └── docs/prds/prd-{nome}.md

3. Task List
   └── docs/tasks/tasks-{nome}.md

4. Implementação
   ├── Branch: feature/{numero}-{nome}
   ├── Commits: conventional commits
   ├── Testes: após cada feature completa
   ├── ADR: se decisão técnica significativa
   └── PR → develop → master

5. Handoff (final da sessão)
   └── handoff.md
```

## Personalização

### Adicionar novo skill

Crie uma pasta em `.kiro/skills/{nome}/` com um arquivo `SKILL.md`:

```markdown
---
name: nome-do-skill
description: Quando usar este skill. Use quando X. Não use para Y.
---

# Título do Skill

## Regras
- ...
```

Depois adicione na tabela de skills do `steering/agent.md`.

### Adicionar novo workflow

Crie um arquivo em `.kiro/workflows/` seguindo a numeração:

```
04-nome-do-workflow.md
```

### Remover o que não precisa

Se seu projeto não tem frontend, remova:
- `skills/frontend-tech/`
- `skills/frontend-ux/`
- `skills/accessibility/`
- `skills/perf-web-optimization/`

Se não usa PWA, remova a seção de Service Worker do `perf-web-optimization`.

## Créditos

Alguns skills são baseados no [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) (CC-BY-4.0):
- `coding-guidelines`
- `security`
- `docs-writer`
- `perf-web-optimization`
- `create-adr`

## Licença

MIT — use, adapte e compartilhe livremente.

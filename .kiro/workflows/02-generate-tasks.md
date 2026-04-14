## Objetivo
Criar lista de tarefas passo a passo baseada em um PRD. Guia implementação full stack.

## Processo (Use o Plan Mode)
1. **Receber PRD:** Usuário indica qual PRD ler.
2. **Carregar Contexto:** Ler PRD + Module Design + steerings.
3. **Fase 1 — Tarefas Pai por Feature:** Agrupar por funcionalidade (NÃO por camada técnica). Cada tarefa pai tem: título, contexto, dependências, requisitos do PRD. Parar e aguardar confirmação.
4. **Fase 2 — Sub-Tarefas:** Detalhar sub-tarefas na ordem vertical (Migration/Model → Service → Validação → Formatação → Controller → Route).
5. **Salvar:** `docs/tasks/tasks-[nome-do-prd].md`

## Formato

```markdown
# Tasks — [Nome]

**PRD:** `docs/prds/prd-[nome].md`

---

## 1. [Feature] [ ]
> **Contexto:** O que entrega ao usuário.
> **Dependências:** Independente | Depende de: Tarefa X

- [ ] **1.1** [Sub-tarefa]
  - **Arquivo:** `caminho/arquivo` (criar/editar)
  - Detalhes.
```

## Regras
- NUNCA agrupar por camada técnica. Sempre por feature.
- Cada feature auto-contida: ao concluir, funciona de ponta a ponta.
- Ordem respeita dependências.

## Objetivo
Executar tarefas de implementação. O agente implementa cada sub-tarefa, marca como concluída e segue para a próxima.

## Fonte de verdade

<!-- ADAPTE: defina onde ficam as issues do projeto -->
<!-- Exemplo: GitHub Project, Linear, Jira, ou o próprio arquivo de tasks -->

O arquivo `docs/tasks/tasks-*.md` é referência de planejamento. Se usar GitHub Projects, Issues ou outra ferramenta, defina aqui como fonte de verdade para execução.

## Processo
1. **Receber Tarefa:** Usuário indica qual tarefa/issue executar.
2. **Carregar Contexto:** Ler PRD, Module Design, steerings. Carregar skills:
   - `coding-guidelines` — sempre
   - `accessibility` — se envolve frontend
   - `security` — se envolve endpoints ou dados do usuário
   - `conventional-commits` — antes de commitar
3. **Criar Branch:** `feature/{numero}-{nome-curto}` a partir de `develop`
4. **Executar Sub-tarefas:** Seguir checklist de cima pra baixo.
5. **Criar Testes:** Após concluir todas as sub-tarefas de uma tarefa pai. Carregar skill `testing`.
6. **Commitar:** Cada sub-tarefa = um commit. Conventional commits.
7. **Validar Feature:**
   - Backend: rodar testes
   - Frontend: build sem erros
8. **Atualizar documentação:** Se mudou stack, estrutura, endpoint ou fluxo, atualizar steerings.
9. **Avaliar ADR:** Se decisão técnica significativa, criar ADR via skill `create-adr`.
10. **Sugerir Merge:** Squash merge pra develop.

## Regras
- Não commitar automaticamente — sugerir e esperar confirmação
- Se encontrar erro ou ambiguidade, parar e perguntar
- Feature branches sempre partem de `develop`
- **NUNCA commitar direto em `develop` ou `master`** — sempre via PR

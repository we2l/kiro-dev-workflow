---
name: docs-management
description: Regras de organização e gestão de documentação do projeto. Use SEMPRE antes de criar, mover ou editar qualquer documento. Não use para código ou commits.
---

# Docs Management

## Estrutura de diretórios

```
docs/
├── produto/          ← documentação de produto e negócio
├── modules/          ← module designs (gerados pelo workflow 00)
├── prds/             ← PRDs por funcionalidade (gerados pelo workflow 01)
├── tasks/            ← task lists (geradas pelo workflow 02)
└── adr/              ← Architecture Decision Records
```

## Steerings — fonte rápida de contexto

| Steering | O que contém |
|---|---|
| `product.md` | Resumo do produto, público, proposta de valor |
| `tech.md` | Stack, padrão arquitetural, integrações, convenções |
| `roadmap.md` | Fases do projeto, ordem de implementação |
| `structure.md` | Estrutura de pastas, domínios, naming conventions |

## Regras

### Antes de criar qualquer documento
1. Verificar se a informação já existe em algum doc
2. Se existe, atualizar o doc existente em vez de criar novo
3. Se é informação nova, criar no diretório correto

### Não duplicar informação
- Steerings são resumos dos docs de produto — ao atualizar um, verificar se o outro precisa de sync
- PRDs referenciam o doc de visão, não copiam conteúdo dele
- Task lists referenciam o PRD, não repetem requisitos

### Quando criar novo documento
- Module design: funcionalidade grande → `docs/modules/design-{nome}.md`
- PRD: funcionalidade específica → `docs/prds/prd-{nome}.md`
- Task list: derivada de um PRD → `docs/tasks/tasks-{nome}.md`
- ADR: decisão técnica significativa → `docs/adr/{NNN}-{nome}.md`
- Nunca criar doc solto na raiz do projeto

### Manutenção
- Docs desatualizados são piores que sem doc — manter sincronizado com o código
- Ao concluir uma fase, atualizar `roadmap.md` e docs de produto

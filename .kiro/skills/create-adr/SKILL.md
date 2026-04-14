---
name: create-adr
description: Cria Architecture Decision Records para documentar decisões técnicas significativas. Use quando disser "criar ADR", "documentar decisão", "registrar por que escolhemos X".
---

# ADR — Architecture Decision Records

Fonte: [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) — CC-BY-4.0

## Quando usar

- Decisão técnica significativa (escolha de lib, padrão, integração)
- Escolha entre alternativas com trade-offs claros

## Formato

```markdown
# ADR-{NNN}: {Título}

## Status
Accepted | Proposed | Superseded by ADR-{NNN}

## Contexto
O que levou a essa decisão?

## Decisão
O que decidimos e por quê. Por que NÃO escolhemos as alternativas.

## Consequências
O que fica mais fácil. O que fica mais difícil.
```

## Regras

- ADRs são imutáveis — nunca editar, criar novo com "Superseded by"
- Salvar em `docs/adr/{NNN}-{kebab-case-titulo}.md`

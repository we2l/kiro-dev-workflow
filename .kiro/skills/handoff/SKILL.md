---
name: handoff
description: Gera resumo de sessão para manter contexto entre sessões. Use quando o usuário disser "handoff", "resumo da sessão", "salvar contexto", "encerrar sessão". Não use para documentação de produto ou ADRs.
---

# Handoff — Transição entre sessões

## Quando ativar

Ao final de uma sessão ou quando o usuário pedir para salvar contexto.

## O que gerar

Criar/atualizar o arquivo `handoff.md` na raiz do projeto com:

```markdown
# Handoff

**Última atualização:** YYYY-MM-DD HH:MM
**Fase atual:** (ex: Fase 1 — Core)

## O que foi feito nesta sessão
- (lista objetiva do que foi implementado, configurado ou decidido)

## Estado atual do projeto
- (o que está funcionando, o que está parcialmente feito)

## Próximos passos
- (o que ficou pendente ou foi planejado)

## Decisões tomadas
- (decisões importantes que afetam sessões futuras)

## Contexto importante
- (qualquer informação que o agente da próxima sessão precisa saber)
```

## Regras

- Sempre sobrescrever `handoff.md` (é um arquivo vivo, não histórico)
- Ser objetivo — fatos, não narrativa
- Referenciar arquivos específicos em vez de repetir conteúdo

---
name: docs-writer
description: Escrever, revisar e editar documentação técnica com estrutura consistente. Use quando criar docs, revisar markdown, escrever READMEs, atualizar documentação. Não use para comentários de código ou JSDoc.
---

# Docs Writer

Fonte: [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) — CC-BY-4.0

## Quando usar

- Criar ou atualizar README de projeto/subprojeto
- Documentar APIs, fluxos, decisões
- Revisar/melhorar documentação existente
- Criar guias de setup, deploy, contribuição

## Processo

1. **Entender o objetivo:** O que precisa ser documentado? É conteúdo novo ou edição?
2. **Investigar:** Ler o código relevante pra garantir que a doc reflete a implementação real
3. **Escrever/editar:** Seguir o guia de estilo abaixo
4. **Verificar:** Reler, checar links, garantir formatação correta

## Guia de estilo

### Tom e voz
- Direto e técnico, sem enrolação
- Voz ativa: "O sistema gera X" (não "X é gerado pelo sistema")

### Estrutura
- Um H1 por arquivo (título do documento)
- Hierarquia lógica (H1 > H2 > H3, sem pular)
- Tabelas pra dados estruturados
- Code blocks com linguagem especificada
- Listas pra itens relacionados (máximo 7 itens antes de agrupar)

### Regras
- Manter docs sincronizadas com o código — doc desatualizada é pior que sem doc
- Referenciar arquivos específicos em vez de descrever código inline
- Se mudou comportamento, atualizar a doc no mesmo commit
- Links relativos entre docs do mesmo projeto
- Verificar links antes de finalizar

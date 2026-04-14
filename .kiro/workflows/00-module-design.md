## Objetivo
Orientar a criação de um documento de design de módulo para funcionalidades grandes antes de gerar PRDs individuais.

## Quando usar
- Módulo novo com múltiplas funcionalidades relacionadas
- Sistema que interage com áreas já existentes do projeto

Para features simples e pontuais, pule direto para `01-generate-prd.md`.

## Processo (Use o Plan Mode)

1. **Receber Visão Inicial:** O usuário descreve o módulo em alto nível.
2. **Identificar Domínio:** Pergunte a qual domínio pertence.
3. **Perguntas de Negócio:**
   * Qual problema esse módulo resolve?
   * Quem são os usuários?
   * Quais são as entidades principais?
   * Interage com domínios existentes? Quais?
   * Envolve serviço externo?
   * O que é MVP? O que pode ficar pra depois?
4. **Gerar Module Design Document**
5. **Salvar:** `docs/modules/design-[nome-do-modulo].md`

## Estrutura do Module Design Document

```markdown
# Design de Módulo — [Nome]

**Data:** YYYY-MM-DD

## 1. Problema e Objetivo
## 2. Usuários e Permissões
## 3. Entidades e Relacionamentos
## 4. Mapa de Funcionalidades (MVP / Fase 2 / Futuro)
## 5. Integrações Externas
## 6. Regras de Negócio
## 7. Decisões Tomadas
```

## Após o Module Design

Gere PRDs individuais para cada funcionalidade do MVP usando `01-generate-prd.md`.

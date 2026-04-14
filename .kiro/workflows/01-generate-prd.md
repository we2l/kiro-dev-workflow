## Objetivo
Criar PRD detalhado em Markdown, cobrindo backend e frontend de ponta a ponta.

## Contexto
Todo PRD descreve endpoints da API e telas/componentes do frontend.

## Processo (Use o Plan Mode)
1. **Receber Prompt Inicial:** Descrição da funcionalidade.
2. **Identificar Domínio:** Ler Module Design se existir.
3. **Perguntas Esclarecedoras:** Problema, auth, permissões, dados, jobs, integrações, telas, UX.
4. **Gerar PRD**
5. **Salvar:** `docs/prds/prd-[nome].md`

## Estrutura do PRD
1. Visão Geral (incluindo dependências)
2. Histórias do Usuário
3. Requisitos Funcionais (3.1 Backend, 3.2 Frontend)
4. Contrato de API (método, URL, request/response)
5. Regras de Negócio
6. Estrutura de Dados Preliminar
7. Fora do Escopo
8. Questões Abertas

## Regras
- NÃO gere o PRD antes das perguntas serem respondidas
- Todo PRD inclui contrato de API na seção 4
- Descrever telas com nível suficiente para implementar

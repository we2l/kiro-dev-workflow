---
name: frontend-ux
description: Regras de UX e design do projeto. Use SEMPRE que criar, editar ou revisar componentes visuais, páginas, formulários ou qualquer UI. Não use para lógica de backend.
---

# Frontend UX

## Identidade

<!-- ADAPTE: descreva o tom e a identidade visual do seu produto -->

## Feedback e estados

- Loading: spinner no botão, não na página inteira
- Sucesso: toast/notificação + ação clara
- Erro: alert com mensagem acionável
- Vazio: ilustração + texto + CTA (ex: "Nenhum item ainda. Criar primeiro")

## Cores semânticas

<!-- ADAPTE: defina as cores do seu design system -->

- Primária: ação principal
- Sucesso/verde: operação concluída
- Alerta/âmbar: atenção necessária
- Erro/vermelho: falha, ação destrutiva
- Fundo: (defina o tom)

## Anti-patterns (NUNCA fazer)

- Elementos aparecendo sem transição
- Texto técnico pro usuário final (IDs, JSON, stack traces)
- Mais de 2 CTAs competindo na mesma tela
- Formulários sem feedback de validação inline

## Componentes específicos do domínio

<!-- ADAPTE: descreva as regras de UX dos componentes principais do seu produto -->
<!-- Exemplo: -->
<!--
### Listagem de itens
- Skeleton loading ao carregar
- Paginação ou infinite scroll
- Filtros visíveis e acessíveis
-->

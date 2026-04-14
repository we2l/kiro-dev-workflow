---
name: frontend-tech
description: Regras técnicas do frontend. Use quando estiver escrevendo ou revisando código do frontend. Não use para backend ou documentação.
---

# Frontend Tech

<!-- ADAPTE: preencha com a stack e regras do seu frontend -->

## Stack

<!-- Exemplo: -->
- Nuxt 4 + Vue 3 (Composition API)
- TypeScript estrito (`<script setup lang="ts">`)
- Tailwind CSS 4
- Pinia (stores)

## Estrutura de pastas

<!-- ADAPTE: descreva a estrutura do seu frontend -->

```
app/
├── assets/css/
├── components/
│   ├── ui/                    ← componentes genéricos (botão, modal, input)
│   └── dominio/               ← componentes por domínio
├── composables/
├── pages/
├── plugins/
├── stores/
└── types/
```

## Regras do framework

<!-- ADAPTE: liste as regras específicas do seu framework -->
<!-- Exemplo para Nuxt 4: -->

- NÃO importe `ref`, `computed`, `watch`, `onMounted` — auto-importados
- NÃO importe componentes de `components/` — auto-importados
- IMPORTE tipos explicitamente

## Componentes

- Sempre `<script setup lang="ts">`
- Props tipadas
- Emits tipados
- Organizados por domínio

## API Client

<!-- ADAPTE: descreva como o frontend se comunica com o backend -->

## Stores

<!-- ADAPTE: descreva o padrão de state management -->

## Tipos

<!-- ADAPTE: onde ficam os tipos TypeScript -->

---
name: testing
description: Regras de testes do projeto. Use SEMPRE após concluir uma tarefa pai (feature completa). Não use para documentação.
---

# Testing

## Quando criar testes

Após concluir **cada tarefa pai** (feature completa de ponta a ponta).

### Criar testes quando:
- Endpoints novos ou alterados → feature/integration tests
- Lógica de negócio em services → unit tests ou feature tests via endpoint
- Validação de input → feature tests (erros de validação)
- Jobs, commands, workers → feature tests
- Algoritmos ou cálculos complexos → unit tests

### NÃO criar testes para:
- Migrations puras, seeders, mudanças de config
- Componentes visuais puros sem lógica

## Organização

<!-- ADAPTE: descreva a estrutura de testes do seu projeto -->

```
tests/
├── Unit/
│   └── Domain/
│       └── NomeDoDominio/
├── Feature/
│   └── Domain/
│       └── NomeDoDominio/
```

## Padrão de test

<!-- ADAPTE: exemplo na linguagem do seu projeto -->

```
// Arrange — preparar dados
// Act — executar ação
// Assert — verificar resultado
```

## O que testar por tipo

### Endpoint CRUD
- Happy path
- Validação (input inválido)
- Auth (não autenticado)
- Permissão (sem acesso)
- Not found

### Regras
- Banco limpo entre testes (RefreshDatabase, truncate, etc.)
- Factories para criar dados de teste
- Mock de serviços externos

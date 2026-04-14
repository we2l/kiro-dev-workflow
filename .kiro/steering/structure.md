# Estrutura do Projeto

## Repositórios

<!-- ADAPTE: liste seus repos -->

| Repo | Descrição |
|---|---|
| `org/projeto-api` | Backend API |
| `org/projeto-web` | Frontend |

## Estrutura local

<!-- ADAPTE: descreva a estrutura de diretórios do seu projeto -->

```
projeto/                           ← raiz (orquestração)
├── .kiro/                         ← configuração do Kiro (steering, skills, workflows)
├── docs/                          ← documentação organizada
│   ├── produto/                   ← visão, pesquisa, custos
│   ├── modules/                   ← module designs (workflow 00)
│   ├── prds/                      ← PRDs por funcionalidade (workflow 01)
│   ├── tasks/                     ← task lists (workflow 02)
│   └── adr/                       ← Architecture Decision Records
├── projeto-api/                   ← backend
└── projeto-web/                   ← frontend
```

## Backend — Estrutura modular por domínio

<!-- ADAPTE: descreva a estrutura do seu backend -->

```
app/
├── Domain/
│   ├── NomeDoDominio/
│   │   ├── Models/
│   │   ├── Repositories/
│   │   │   └── Contracts/
│   │   ├── Services/
│   │   │   └── Contracts/
│   │   └── Http/
│   │       ├── Controllers/
│   │       ├── Requests/
│   │       └── Resources/
│   └── User/
│       ├── Models/
│       ├── Services/
│       │   └── Contracts/
│       └── Http/
│           ├── Controllers/
│           ├── Requests/
│           └── Resources/
├── Support/
│   ├── Enums/
│   └── Services/
│       └── Contracts/
└── Providers/
```

## Frontend — Estrutura

<!-- ADAPTE: descreva a estrutura do seu frontend -->

```
app/
├── assets/
├── components/
│   ├── ui/                    ← componentes genéricos reutilizáveis
│   └── dominio/               ← componentes por domínio
├── composables/
├── layouts/
├── middleware/
├── pages/
├── plugins/
├── stores/
└── types/
```

## Regras de modularização

- Cada domínio é auto-contido: Models, Repos, Services, Controllers dentro da sua pasta
- Domínios se comunicam apenas via Services (interfaces), nunca acessam Models de outro domínio diretamente
- Services compartilhados ficam em `Support/Services/`
- Novos módulos: criar seguindo o mesmo padrão

## Domínios

<!-- ADAPTE: liste os domínios do seu projeto -->

| Domínio | Responsabilidade |
|---|---|
| User | Auth, perfil |
| ... | ... |

## Naming conventions

<!-- ADAPTE: defina as convenções de nomenclatura -->

| Item | Padrão | Exemplo |
|---|---|---|
| Domínio | PascalCase singular | `User`, `Product` |
| Model | PascalCase singular | `User`, `Order` |
| Controller | PascalCase + Controller | `UserController` |
| Service interface | PascalCase + Interface | `UserServiceInterface` |
| Rotas | kebab-case plural | `/api/users`, `/api/orders` |

## Workflows de desenvolvimento

Os workflows em `.kiro/workflows/` definem o processo:

1. `00-module-design.md` — design de módulo (features grandes)
2. `01-generate-prd.md` — gerar PRD por funcionalidade
3. `02-generate-tasks.md` — gerar lista de tarefas do PRD
4. `03-process-task-list.md` — executar tarefas em ordem

# Stack Tecnológico

## Stack

<!-- ADAPTE: preencha com sua stack -->

| Camada | Tecnologia |
|---|---|
| Backend | (ex: Laravel 13, NestJS, Django) |
| Frontend | (ex: Nuxt 4, Next.js, SvelteKit) |
| Banco de dados | (ex: PostgreSQL, MySQL, MongoDB) |
| Cache | (ex: Redis, Memcached) |
| Auth | (ex: Sanctum, NextAuth, JWT) |
| Infra | (ex: Docker, Kubernetes) |
| Hosting | (ex: VPS, Vercel, AWS) |
| Deploy | (ex: Docker + GitHub Actions) |

## Padrão arquitetural

<!-- ADAPTE: descreva o padrão do seu backend -->
<!-- Exemplo para Repository Pattern + Service Layer: -->

```
Controller → Service (via interface) → Repository (via interface) → Model
```

- Controller nunca acessa Repository diretamente
- Service nunca faz query diretamente (usa Repository)
- Repository é a única camada que faz queries
- Bindings de interface → implementação no Service Provider

## Integrações externas

<!-- Liste serviços externos que o projeto usa -->

| Serviço | Interface | Uso |
|---|---|---|
| ... | ... | ... |

## Ambiente de desenvolvimento

<!-- Portas, timezone, variáveis de ambiente relevantes -->

## Convenções gerais

<!-- ADAPTE: defina as convenções do seu projeto -->

- Idioma do código: inglês
- Idioma dos commits: (português BR / inglês)
- Idioma da documentação: (português BR / inglês)
- Testes: organizados por domínio

## Documentação de dependências

Ao implementar código que envolva frameworks ou libs do projeto, **sempre consultar a documentação oficial atualizada** antes de codar. Isso evita usar APIs deprecated ou padrões antigos.

### Context7 (MCP) — quando usar

Se o MCP Context7 estiver configurado, usar sempre que:

- Implementar algo com API que pode ter mudado entre versões
- Integrar lib nova ou pouco familiar
- Dúvida sobre sintaxe ou padrão atual de uma dependência

**Fluxo:** `resolvelibraryid` → `querydocs` → implementar com base na doc atualizada.

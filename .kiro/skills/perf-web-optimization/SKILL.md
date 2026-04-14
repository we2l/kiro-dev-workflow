---
name: perf-web-optimization
description: Otimização de performance web. Use quando o site estiver lento, reduzir bundle, corrigir layout shifts, melhorar Time to Interactive, ou otimizar Lighthouse. Não use para lógica de backend.
---

# Web Performance Optimization

Fonte: [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) — CC-BY-4.0

Abordagem: Medir → Identificar → Priorizar → Implementar → Verificar.

## Metas (Core Web Vitals)

| Métrica | Bom | Precisa melhorar | Ruim |
|---|---|---|---|
| LCP | < 2.5s | 2.5-4s | > 4s |
| INP | < 200ms | 200-500ms | > 500ms |
| CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| TTFB | < 800ms | 800ms-1.8s | > 1.8s |

## Quick wins

### Imagens
- Formatos modernos (WebP/AVIF)
- `width`/`height` sempre definidos (previne CLS)
- `loading="lazy"` abaixo do fold
- `fetchpriority="high"` na imagem LCP

### Fontes
- `font-display: swap`
- Preconnect pro origin da fonte
- Subset se possível

### JavaScript
- Bundle < 200KB gzipped
- Code splitting por rota
- Libs pesadas em lazy load
- Sem dependências não usadas

### CSS
- Critical CSS inline
- Tree-shaking automático

### Third-party scripts
- Defer/async em tudo que não é crítico
- Analytics e tracking: carregar após interação

## Caching

```
# Assets estáticos (hash no nome)
Cache-Control: public, max-age=31536000, immutable

# HTML
Cache-Control: no-cache

# API responses
Cache-Control: private, max-age=0, must-revalidate
```

## Service Worker (PWA)

<!-- ADAPTE: se seu projeto é PWA -->

- Precache: shell do app, CSS, JS crítico
- Runtime cache: API responses (stale-while-revalidate)
- Assets pesados: cache-first

## Checklist

- [ ] Imagens em WebP/AVIF com width/height
- [ ] Bundle < 200KB gzipped
- [ ] Libs pesadas em lazy load
- [ ] Critical CSS inline
- [ ] font-display: swap + preconnect
- [ ] Service worker com precache (se PWA)

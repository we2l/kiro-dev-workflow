---
name: accessibility
description: Acessibilidade web WCAG 2.1. Use quando criar componentes, formulários, modais, ou qualquer UI. Não use para lógica de backend.
---

# Acessibilidade Web

Meta: conformidade WCAG 2.1 AA.

## Formulários
- Todo `<input>` deve ter `<label>` associado via `for`/`id`
- Erros: `aria-invalid="true"` + `aria-describedby` apontando para mensagem
- Mensagens de erro com `role="alert"`
- Focar primeiro campo com erro no submit

## Contraste
- Texto normal: mínimo 4.5:1
- Texto grande (≥18px): mínimo 3:1
- Não depender apenas de cor para indicar estado

## Teclado
- Toda funcionalidade acessível via teclado
- `:focus-visible` em todos os elementos interativos
- Sem keyboard traps (especialmente modais)

## Geral
- `<html lang="...">` com idioma correto
- Respeitar `prefers-reduced-motion: reduce`
- Imagens com `alt` descritivo
- Landmarks semânticos (`<main>`, `<nav>`, `<header>`, `<footer>`)

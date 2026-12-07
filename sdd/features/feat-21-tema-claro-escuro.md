# feat-21 · Tema claro e escuro

**Status:** done (aguardando merge)
**Branch:** `feat/tema-claro-escuro` (a partir de `feat/tokens-design-system`, PR #34)
**Origem:** `sdd/discovery/criteria-05-reposicionamento-metodo.md` §3 C

## Entregas
- `data-theme` no `<html>` (`claro` ou `escuro`). Script inline bloqueante no `<head>` de `RetroLayout.astro`: `localStorage` (`tema`), depois `prefers-color-scheme`, depois claro.
- Botão `#tema-toggle` na barra superior: `<button>` com `aria-pressed` e `aria-label`. Funciona com teclado.
- Tema escuro com os tokens do DS pessoal (`--bg #0d0f14`, `--surface #1a1d24`, `--accent #4f8ef7`, etc.). Os valores do tema claro não mudaram.
- `color-scheme` por tema, para o Auto Dark Mode não escurecer seções do tema claro.
- Aliases da feat-20 removidos. Os nomes antigos foram trocados em todo o `src`.
- Cores fixas fora da impressão viraram tokens (`--surface-solid`, `--chrome-bg`, `--accent-soft`, `--on-accent`, `--shadow-card`, `--glow`, `--glow-strong`). Verde do WhatsApp e impressão ficam fixos.
- Versões escuras das 3 imagens da home (`*-escuro.svg`), trocadas por CSS. Impressão mostra só a versão clara.
- Constituição atualizada: "Tema claro e escuro", tema visual e Regra 4.

## Decisão registrada
- `--on-accent` no tema escuro é `#0d0f14`, e não branco. O DS manda branco só em texto grande. O botão principal e o "Vamos conversar" têm texto pequeno, e branco sobre `#4f8ef7` fica abaixo de 4,5:1.

## Verificação
- `npm run build` passou (14 páginas).
- Navegador: `/`, `/projetos` e um post do blog nos dois temas. Texto legível e imagens trocando conforme o tema.
- Alternância pelo botão: grava `localStorage`, atualiza `aria-pressed` e troca as imagens.
- Não verificado: `prefers-color-scheme` do sistema operacional (sem emulação no navegador de teste).

## Fora de escopo
- Transições (feat-22). Mensagem da home (feat-23). Biblioteca (feat-24).

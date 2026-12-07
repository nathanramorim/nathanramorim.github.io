# feat-22 · Transições

**Status:** done (aguardando merge)
**Branch:** `feat/transicoes` (a partir de `feat/tema-claro-escuro`)
**Origem:** `sdd/discovery/criteria-05-reposicionamento-metodo.md` §3 D. Referência: `website-busize/site/index.html`.

## Entregas
- Revelação por seção: `IntersectionObserver` (threshold 0,12) marca `.is-in`. Itens entram com opacidade, `translateY(28px)` e `blur(6px)`, 800ms, escalonados por `--i` × 90ms.
- Rótulo gigante vazado no fundo de cada seção (`.rv-bg`), com paralaxe leve e grade sutil (`.rv-grid`). Rótulo vem de `data-rv-bg` na seção da home: Método, Decisões, Experiência, Skills, Escuta.
- Pílula de vidro (`backdrop-filter: blur(14px)`) no botão secundário da home, com tokens `--glass-*` por tema.
- Barra superior translúcida no topo da página (`.at-top`) e com fundo ao rolar.
- Tokens novos por tema: `--rv-stroke`, `--rv-grid`, `--glass-bg`, `--glass-border`, `--glass-shadow`, `--ease-out`.

## Sem JS e com movimento reduzido
- `<html class="rv-on">` é marcado pelo JS. Sem JS, nada fica oculto.
- Com `prefers-reduced-motion: reduce`, o script nem começa, o CSS desliga transições, paralaxe e `scroll-behavior`.

## Verificação
- `npm run build` passou (14 páginas).
- Navegador, tema escuro: revelação em andamento visível na rolagem, rótulos vazados presentes, barra translúcida após rolar.
- Navegador, tema claro: rótulos vazados e grade visíveis e sutis.
- **Não verificado**: `prefers-reduced-motion` por emulação. A regra está no CSS e no início do script, mas não foi testada no navegador.

## Fora de escopo
- Mensagem da home (feat-23). Biblioteca (feat-24).

# feat-29 · Cabeçalho do celular com menu hambúrguer

**Origem:** discovery 07, frente B (`sdd/discovery/criteria-07-mobile-first.md` §3 B).
**Branch:** `feat/cabecalho-celular`

## Decisão do Nathan
- Links do menu (Início, Extensões de IA, Blog) e o tema vão para um menu hambúrguer no celular.
- "Vamos conversar" fica na barra, com destaque maior e mais espaço.

## Escopo
- `src/layouts/RetroLayout.astro`: `nav#chrome-menu`, `.chrome-cta` fora do nav, botão `.chrome-menu-btn` com `aria-expanded` e `aria-controls`; script que abre e fecha (toque, `Esc`, toque fora, clique num link, volta para o computador).
- `src/styles/global.css`: cabeçalho escrito do celular para o computador; a partir de 760 px volta a linha de links atual.

## O que já existe
| Item | Decisão | Justificativa |
|------|---------|---------------|
| `.chrome`, `.chrome-nav`, `.chrome-cta` | estender | Mesma barra, reescrita do celular para o computador |
| `#tema-toggle` | reusar | Ganha texto visível fixo e chave liga/desliga no painel |
| Botão `.chrome-menu-btn` e seu script | criar | Não havia menu no celular |

## Critérios de aceitação
- [x] Em 360 e 390 px: barra em uma linha, 64 px, sem texto quebrado e sem rolagem lateral.
- [x] "Vamos conversar" com 44 px de altura, 15 px de texto e sombra de destaque.
- [x] Botão de menu com 44 x 44 px; links do painel com 48 px de altura.
- [x] Menu abre e fecha por toque, `Esc` e toque fora; foco vai para o primeiro link.
- [x] Tema claro e escuro conferidos; botão com nome fixo "Tema escuro" e estado em `aria-pressed`. Substitui o rótulo que mostrava o tema de destino, que contradizia o nome acessível (WCAG 2.5.3).
- [x] 1280 px sem mudança visual.
- [x] Com o menu aberto, Tab e Shift+Tab ficam presos no painel e no botão de fechar.
- [x] Link do nome com 44 px de altura no celular.
- [ ] Teste no iPhone (Nathan).

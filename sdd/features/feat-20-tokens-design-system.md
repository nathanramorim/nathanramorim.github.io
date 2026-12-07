# feat-20 · Tokens do design system pessoal

**Status:** done (aguardando merge)
**Branch:** `feat/tokens-design-system`
**Origem:** `sdd/discovery/criteria-05-reposicionamento-metodo.md` §3 B e §8

## Objetivo
Trocar os nomes e a tipografia do site pelos tokens do design system pessoal
(`resources-ia/design-systems/nathan-amorim`), sem mudar a paleta do tema claro.

## Entregas
- `src/styles/global.css`: tokens semânticos com os nomes do DS (`--bg`,
  `--surface`, `--text`, `--muted`, `--accent`, `--accent2`, `--success`,
  `--danger`, `--title`, `--body`, `--mono`). Valores do tema claro iguais aos
  atuais.
- Aliases dos nomes antigos (`--panel`, `--cyan`, `--green`, `--red`,
  `--text-dim`, `--panel-border`) apontando para os novos. Remover na feat-21.
- Fontes: Inter (títulos e texto) e JetBrains Mono (mono), com fallback.
  `RetroLayout.astro` carrega as duas do Google Fonts (Inter 400 a 900).

## Fora de escopo
- Tema escuro e atualização da constituição (feat-21).
- Mensagem da home (feat-23).

## Critérios de aceitação
- [x] Mapeamento dos valores antigos para os novos tokens confere, uma a uma.
- [x] `npm run build` passa (14 páginas).
- [x] Home e `/projetos` conferidas em preview local: layout igual, fonte Inter.
- [x] Sem nome de fonte antigo no código (`grep Montserrat` vazio).
- [ ] Tema escuro (feat-21).

# feat-27 · Cena 3D no hero

Origem: `sdd/discovery/criteria-06-landing-leigo.md` §3 C.

## Tasks
- [x] `HeroScene.astro`: rede de pontos que se conectam (Three.js), atrás do hero.
- [x] Three.js carrega com `requestIdleCallback` depois do `load`.
- [x] Pontos ocupam a área visível da câmera; menos pontos abaixo de 768 px.
- [x] Pausa fora da tela (IntersectionObserver) e com a aba escondida.
- [x] Cor lida de `--accent` e atualizada na troca de tema.
- [x] Sem WebGL ou com movimento reduzido: sem cena.
- [ ] Medir Lighthouse mobile antes e depois (critério: queda máxima de 5 pontos).

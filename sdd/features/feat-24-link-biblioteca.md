# feat-24 · Link para a Biblioteca de estudo

**Status:** done (aguardando merge)
**Branch:** `feat/link-biblioteca`

## Objetivo
Apontar para `https://estudos.nathanramorim.com` a partir do site, com aviso de acesso restrito.

## Entregas
- Link no rodapé (`SiteFooter.astro`), com `title` avisando que é acesso restrito.
- O link só vai ao ar depois que o endereço respondeu com o login do Cloudflare Access (verificado).

## Fora de escopo
- Publicação, DNS e Access: ficam com o repositório `biblioteca-estudo`.

## Critérios
- [x] Link abre `estudos.nathanramorim.com` em nova aba.
- [x] Endereço responde com a tela de login do Access (302).
- [x] `npm run build` passa e o HTML gerado contém o link.

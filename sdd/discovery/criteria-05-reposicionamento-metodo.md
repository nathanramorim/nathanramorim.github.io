# Critérios e Definições Técnicas 05 · Reposicionamento, design system, tema e Biblioteca

## 1. Escopo técnico
Referência: `discovery-05-reposicionamento-metodo.md`.

Seis frentes independentes, cada uma vira uma feature (ver §8):

| # | Frente | Onde mexe |
|---|---|---|
| A | Mensagem central e ponte com a Busize | `src/pages/index.astro`, `bio.astro`, `SEO.astro`, JSONs de conteúdo |
| B | Novo design system com a paleta atual | `src/styles/global.css` (tokens), componentes em `src/presentation/components/` |
| C | Tema claro/escuro com alternância | `RetroLayout.astro`, `global.css`, imagens em `public/images/` |
| D | Transições no estilo Busize | `RetroLayout.astro` (script), `global.css` |
| E | Ferramentas abertas: novos itens | `src/data/sources/ferramentas.json`, `public/images/ferramentas/` |
| F | Biblioteca de estudo (privada) | Só o link no site; publicação fica no repo `biblioteca-estudo` |

## 2. Restrições
- **Constituição precisa mudar antes de C.** A Regra 4 e "Dark mode do
  navegador" declaram o site como light-only (`color-scheme: light only` no
  `<meta>` de `RetroLayout.astro:26` e no `:root`). A frente C é a "decisão
  explícita de suportar dark mode" que a regra exige. Registrar em
  `constitution.md` (Decisões resolvidas + Regras 4 e 7) na mesma feature.
- **Paleta mantida no tema claro.** Os valores atuais de `--bg`, `--panel`,
  `--text`, `--cyan:#2563eb` etc. continuam sendo o tema claro, sem mudança.
- **Tema escuro = design system pessoal.** O DS `nathan-amorim` v1.2
  (`nathanramorim/resources-ia`, `design-systems/nathan-amorim/`) é escuro
  só e da mesma família azul. Os tokens dele viram o tema escuro do site, sem
  inventar cor: `--bg:#0d0f14`, `--surface:#1a1d24`, `--text:#e9ecf4`,
  `--muted:#99a2b8`, `--accent:#4f8ef7`, `--accent2:#8aa4ff`,
  `--success:#22c55e`, `--danger:#ef4444`. As regras de contraste do DS
  (decisão 5) valem: branco sobre `--accent` só em botão com texto grande.
- **Busize é referência de conceito e de movimento**, não de cor: o teal e o
  fundo dela não entram.
- **Avatar mantido** (`src/assets/avatar.jpg`, `Avatar.astro`).
- **Site continua estático** (Astro + GitHub Pages), sem backend e sem segredo.
  A Biblioteca é outro projeto, em outra hospedagem.
- **Conteúdo fora do código** (Regra 5 / Regra de Ouro): textos novos de
  pilares, método e Busize vão para `src/data/sources/*.json`, não hardcoded.
- **Regra 6**: nada de travessão no texto do site; usar `·`.
- **Sem emoji nos componentes novos** (voz do DS). Os emojis atuais nos
  pilares e botões saem junto com a troca de componentes.

## 3. Decisões técnicas por frente

### A · Mensagem
- Frase central nova no `<h1>` do hero, na `description` de `RetroLayout`/`SEO`
  e no título da página. Proposta final sai da feature, aprovada pelo usuário.
- Bloco "Método" substitui ou absorve os 4 pilares atuais. Ordem sugerida:
  entender o problema → decidir com critério → construir só o necessário →
  IA no jeito de entregar.
- Bloco "Busize": um card de destaque (padrão `Card` destaque do DS) com uma
  frase, os três serviços (diagnóstico, mentoria, desenvolvimento) e um único
  CTA para `https://busize.com.br`. O WhatsApp continua sendo o CTA primário
  do hero.
- Seções mantidas: experiência, decisões, ferramentas, podcast, blog. Só o
  texto de abertura de cada uma muda se não combinar com a nova mensagem.

### B · Design system
- Fonte da verdade: **`nathanramorim/resources-ia` →
  `design-systems/nathan-amorim/`** (`DESIGN.md` v1.2, `tokens.css`,
  `components.css`). Repositório privado: copiar só os valores de token e os
  padrões de componente, nunca os assets de personagem (o DS proíbe enviar a
  serviço externo; o site é público).
- Implementação: camada de tokens semânticos em `global.css` com os nomes do
  DS (`--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--accent2`,
  `--success`, `--danger`, `--title`, `--body`, `--mono`). Um bloco para o tema
  claro (valores atuais) e outro para o escuro (valores do DS). Os nomes
  atuais (`--cyan`, `--green`, `--panel`) viram alias durante a migração e
  são removidos no fim.
- Componentes do DS que fazem sentido em página web (o DS nasceu para
  carrossel): `eyebrow`, título com trecho destacado (`.hl`), `card`
  (`.solucao` / `.alerta`), `chip`, botão em pílula, número grande (`.num`) e
  assinatura (`.sig`). Portar como CSS puro, sem as medidas fixas de slide.
- **Tipografia: Inter** (títulos e texto) e **JetBrains Mono** (eyebrow,
  rótulos, números), como define o DS. Montserrat sai. Atualizar a linha
  "Tema visual" da constituição.
- **Avatar:** o site mantém a foto atual (`src/assets/avatar.jpg`), pedido do
  usuário. O avatar cartoon do DS não entra.

### C · Tema claro/escuro
- Atributo `data-theme="light|dark"` no `<html>`, igual ao DS.
- Ordem de decisão: escolha salva em `localStorage` → `prefers-color-scheme`
  → claro.
- Script **inline e bloqueante no `<head>`**, antes do CSS pintar, para não
  piscar o tema errado (FOUC).
- `color-scheme` passa a ser `light dark` e acompanha o tema ativo, mantendo o
  objetivo da regra antiga: impedir que o "Auto Dark Mode" do navegador
  escureça seções por conta própria.
- Botão de alternância na `Nav` (ícone sol/lua, `aria-label` e
  `aria-pressed`), acessível por teclado.
- **Imagens**: os SVGs de `public/images/home/` (`fluxo-entrega`, `principios`,
  `cases`) têm fundo branco fixo (`fill="#fff…"`). Opções: (a) gerar a versão
  escura de cada SVG e trocar via `<picture>` ou classe por tema, ou
  (b) emoldurar a imagem num card claro também no tema escuro. A recomendação é
  (a) para os 3 da home e (b) para banners de terceiros (ferramentas).

### D · Transições (referência: `website-busize/site/index.html`)
- Revelação por seção: `IntersectionObserver` com `threshold:.12` adiciona
  `.is-in`. Itens `.rv-item` entram com opacidade, `translateY(28px)` e
  `blur(6px)`, 800ms, escalonados por `--i` × 90ms.
- Texto de fundo gigante vazado (`.rv-bg`, `-webkit-text-stroke`) com leve
  paralaxe e grade sutil mascarada (`.rv-grid`).
- Pílulas de vidro (`backdrop-filter: blur(14px)`) nos botões secundários.
- Nav que fica translúcida ao rolar.
- **Obrigatório**: tudo desligado com `prefers-reduced-motion: reduce`, e o
  conteúdo visível sem JS (a classe `.rv-on` só entra via script).
- As cores das transições (rgba branco) precisam de variante por tema.

### E · Ferramentas abertas (incremento)
Hoje há 3 em `ferramentas.json` (diagram-studio, readme-studio,
drive-hub-sync) + Forge SDD no texto. Entram os repositórios públicos que
são skill ou plugin e têm banner no README:

| Repositório | Banner no repo | Frase-base (do repo) |
|---|---|---|
| site-map-studio | `docs/banner.svg` | Mapa da página antes do primeiro clique |
| design-system-studio | `docs/banner.svg` | O design system de qualquer site, pela URL |
| mcp-picker | `docs/img/banner.svg` | Escolha quais MCPs ativar no início de cada sessão |
| reel-studio | `docs/banner.svg` | Seus vídeos, virando reels |
| voice-studio | `docs/img/banner.svg` | Narre um texto ou duble um vídeo |

- Banners copiados para `public/images/ferramentas/<nome>.svg` (mesmo padrão
  dos 3 atuais, 1280×420).
- Fora por agora: `brag` (público, mas sem banner; entra quando tiver um) e
  `gta-vi-design` (não é skill nem plugin, e o nome cita uma marca de terceiros).
- O stat "4 Ferramentas abertas" do hero passa a ser **calculado** a partir de
  `ferramentas.json` + 1 (Forge SDD), em vez de número fixo. Com isso, fica 9.
- O texto da seção ("três plugins abertos") também deixa de ser fixo.
- **Nova chamada da seção: skills de IA.** O termo "skill do Claude" está em
  alta, e a seção passa a falar a língua de quem procura isso. Eyebrow "Skills
  de IA · abertas", título com a ideia de "habilidades prontas que o Claude
  aprende e que facilitam o dia a dia" (texto final na feature) e um lead
  curto explicando o que é uma skill para quem é leigo. Cada card ganha um
  chip com o tipo (`Skill`, `Plugin Claude Code`, `agy`) e uma frase do
  problema que resolve, no estilo da tabela do perfil do GitHub. O Forge SDD
  continua à parte, como a metodologia que sustenta as skills.
- SEO: usar "skills para Claude Code" e "skills de IA" no título e no lead da
  seção, e na meta description da home quando fizer sentido.

### F · Biblioteca de estudo
- Endereço definido: **`estudos.nathanramorim.com`**.
- **Publicação, DNS e Cloudflare Access ficam com o repositório
  `biblioteca-estudo`** (decisão do usuário, já delegada à sessão dele). Este
  repositório não configura infraestrutura da Biblioteca.
- Aqui entra só o link "Biblioteca de estudo" (nav ou rodapé) para
  `https://estudos.nathanramorim.com`, com indicação de acesso restrito
  ("com login"). A URL fica em `src/data/sources/` (Regra 5), não hardcoded.
- O link só é publicado depois que o endereço responder com o login do Access,
  para não levar o visitante a uma página quebrada.

## 4. Visão C4 · Contexto
```mermaid
C4Context
title Ecossistema nathanramorim.com
Person(visitante, "Visitante", "Decisor, líder técnico ou comunidade")
Person(leitor, "Leitor autorizado", "Nathan e convidados")
System(site, "nathanramorim.com", "Site pessoal estático: método, experiência, ferramentas, podcast, blog")
System(biblio, "estudos.nathanramorim.com", "Biblioteca de estudo, privada")
System_Ext(busize, "busize.com.br", "Serviço: diagnóstico, mentoria, desenvolvimento")
System_Ext(github, "GitHub", "Perfil, ferramentas abertas, hospedagem do site")
System_Ext(whats, "WhatsApp", "Contato principal")
System_Ext(access, "Cloudflare Access", "Login e controle de acesso")
Rel(visitante, site, "Lê")
Rel(site, busize, "Leva para contratar")
Rel(site, github, "Leva para ferramentas e perfil")
Rel(site, whats, "Abre conversa")
Rel(site, biblio, "Link com aviso de acesso restrito")
Rel(leitor, access, "Faz login")
Rel(access, biblio, "Libera acesso")
```

## 5. Visão C4 · Contêiner
```mermaid
C4Container
title Contêineres e hospedagem
Person(visitante, "Visitante")
Person(leitor, "Leitor autorizado")
System_Boundary(cf, "Cloudflare") {
  Container(dns, "DNS nathanramorim.com", "Cloudflare DNS", "Apex e www → GitHub Pages; biblioteca → Pages")
  Container(access, "Access", "Zero Trust", "Política por e-mail")
  Container(pages, "Biblioteca", "Cloudflare Pages · Astro Starlight", "Build estático do biblioteca-estudo")
}
System_Boundary(gh, "GitHub") {
  Container(ghp, "Site pessoal", "GitHub Pages · Astro static", "Tokens, tema claro/escuro, transições")
  Container(repo, "Repositório do site", "Actions", "Build e deploy a cada push em main")
}
Rel(visitante, dns, "Resolve")
Rel(dns, ghp, "A/AAAA/CNAME")
Rel(leitor, access, "Login")
Rel(access, pages, "Libera")
Rel(dns, pages, "CNAME biblioteca")
Rel(repo, ghp, "Deploy")
```

## 6. Critérios de aceitação
- [ ] O hero não usa mais "sistema funcionando". A nova frase aparece no `<h1>`,
      na meta description e no README do perfil do GitHub.
- [ ] Bloco da Busize com um único CTA para busize.com.br. O WhatsApp continua
      sendo o CTA primário do hero.
- [ ] Experiência, decisões, ferramentas, podcast e blog continuam na home.
- [ ] Todas as cores vêm de tokens semânticos. Nenhum hex solto em componente
      novo.
- [ ] Os valores da paleta clara atual não mudam (comparar com `global.css` de
      `main`). Avatar inalterado.
- [ ] O botão de tema alterna claro/escuro, guarda a escolha e respeita
      `prefers-color-scheme` na primeira visita. A página não pisca o tema
      errado ao carregar.
- [ ] Contraste WCAG AA (4.5:1 texto, 3:1 componentes) nos dois temas.
- [ ] As imagens da home ficam legíveis no tema escuro.
- [ ] Revelação por seção funciona, desliga com `prefers-reduced-motion` e o
      conteúdo aparece sem JS.
- [ ] 5 ferramentas novas na seção, com banner do README. O contador do hero é
      calculado.
- [ ] A seção é apresentada como "Skills de IA", com lead para leigos e um chip
      de tipo em cada card.
- [ ] Link para `estudos.nathanramorim.com` no site, com aviso de acesso
      restrito, publicado só depois que o endereço estiver no ar.
- [ ] `constitution.md` atualizada: tema claro/escuro, tokens, regra de
      movimento.
- [ ] `npm run build` sem erro. Lighthouse de acessibilidade ≥ 95 nos dois
      temas.

## 7. Riscos técnicos
| Risco | Mitigação |
|---|---|
| FOUC do tema | Script inline bloqueante no `<head>` |
| `backdrop-filter` e `blur` pesados em celular fraco | Aplicar só em poucos elementos; desligar com reduced-motion |
| Migração de tokens quebra estilos scoped espalhados | Aliases temporários dos nomes antigos e remoção só no fim |
| SVGs de terceiros (banners) ilegíveis no escuro | Moldura clara nos banners |

## 8. Handoff para `/nova-feature`
Ordem sugerida (E e F são independentes e podem ir antes):

1. **feat-19 · skills-de-ia**: frente E (5 ferramentas novas + chamada "Skills de IA"). Pequena, sem dependência.
2. **feat-20 · tokens-design-system**: frente B (tokens e componentes, ainda
   só no tema claro). Fonte: DS `nathan-amorim` do `resources-ia`.
3. **feat-21 · tema-claro-escuro**: frente C. Depende da 20; atualiza a
   constituição.
4. **feat-22 · transicoes**: frente D. Depende da 21 (variantes por tema).
5. **feat-23 · mensagem-metodo-busize**: frente A. Conteúdo, pode correr em
   paralelo à 20 se o texto for aprovado antes.
6. **feat-24 · link-biblioteca**: frente F. Só o link no site. Depende de
   `estudos.nathanramorim.com` estar no ar (responsabilidade do repo
   `biblioteca-estudo`).

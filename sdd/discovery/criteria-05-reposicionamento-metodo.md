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
| F | Biblioteca de estudo (privada) | Infra Cloudflare (Pages + Access + DNS) e link no site |

## 2. Restrições
- **Constituição precisa mudar antes de C.** A Regra 4 e "Dark mode do
  navegador" declaram o site como light-only (`color-scheme: light only` no
  `<meta>` de `RetroLayout.astro:26` e no `:root`). A frente C é a "decisão
  explícita de suportar dark mode" que a regra exige. Registrar em
  `constitution.md` (Decisões resolvidas + Regras 4 e 7) na mesma feature.
- **Paleta mantida.** Os valores atuais de `--bg`, `--panel`, `--text`,
  `--cyan:#2563eb` etc. continuam sendo a base do tema claro. Do Busize Design
  System entram a **estrutura** (nomes semânticos de token, raios, bordas de 1px
  sem sombra, componentes, voz) e **não** o teal `#04A8B4` nem o fundo
  `#090B10`. O tema escuro deriva da mesma família azul (ex.: fundo
  azul-marinho bem escuro, acento `#2563eb` clareado para passar contraste).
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
- Fonte da verdade: artifact **Busize Design System** (`project/tokens.json`,
  `project/components/bundle.css`), **a confirmar com o usuário** (ver
  pergunta 1 do discovery).
- Implementação: camada de tokens semânticos em `global.css`
  (`--bg`, `--surface`, `--surface-solid`, `--line`, `--text`, `--muted`,
  `--subtle`, `--accent`, `--accent-text`, `--accent-soft`, `--accent-line`,
  `--focus`, `--radius-lg:12px`, `--radius-xl:16px`). Os nomes atuais
  (`--cyan`, `--green`, `--panel`) viram alias durante a migração e são
  removidos no fim.
- Componentes a portar como CSS puro, reaproveitando as classes do DS:
  `Eyebrow`, `Button`, `Chip`, `Card`, `Kpi`, `Callout`, `Nav`. Nada de React.
- Tipografia: Geist + Geist Mono se o usuário aprovar. Senão, Montserrat fica
  e só a escala tipográfica do DS é adotada.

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
- Repositório `biblioteca-estudo` (Astro 7 + Starlight, privado) publicado no
  **Cloudflare Pages**, conta "Nathan Amorim".
- Endereço proposto: `biblioteca.nathanramorim.com` (CNAME para o
  `*.pages.dev`), a confirmar.
- **Cloudflare Access** (Zero Trust) com aplicação self-hosted cobrindo o
  subdomínio **e** o `*.pages.dev` do projeto (senão o endereço do Pages fica
  aberto). Política: lista de e-mails permitidos, login por código de uso
  único (One-time PIN) ou Google.
- O token DNS atual (`~/.cf-dns-token`) só cria o CNAME. Pages e Access exigem
  um token com permissão de Pages e Zero Trust, ou a configuração feita no
  painel.
- No site: link "Biblioteca de estudo" (nav ou rodapé), com indicação de acesso
  restrito ("com login").

## 4. Visão C4 · Contexto
```mermaid
C4Context
title Ecossistema nathanramorim.com
Person(visitante, "Visitante", "Decisor, líder técnico ou comunidade")
Person(leitor, "Leitor autorizado", "Nathan e convidados")
System(site, "nathanramorim.com", "Site pessoal estático: método, experiência, ferramentas, podcast, blog")
System(biblio, "biblioteca.nathanramorim.com", "Biblioteca de estudo, privada")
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
- [ ] `biblioteca.nathanramorim.com` sem login redireciona para o Access. O
      `*.pages.dev` do projeto também é bloqueado.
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
| `*.pages.dev` aberto mesmo com Access no subdomínio | Incluir os dois hostnames na aplicação do Access |
| SVGs de terceiros (banners) ilegíveis no escuro | Moldura clara nos banners |

## 8. Handoff para `/nova-feature`
Ordem sugerida (E e F são independentes e podem ir antes):

1. **feat-19 · skills-de-ia**: frente E (5 ferramentas novas + chamada "Skills de IA"). Pequena, sem dependência.
2. **feat-20 · tokens-design-system**: frente B (tokens e componentes, ainda
   só no tema claro). Depende da resposta sobre "Resource AI" e da fonte.
3. **feat-21 · tema-claro-escuro**: frente C. Depende da 20; atualiza a
   constituição.
4. **feat-22 · transicoes**: frente D. Depende da 21 (variantes por tema).
5. **feat-23 · mensagem-metodo-busize**: frente A. Conteúdo, pode correr em
   paralelo à 20 se o texto for aprovado antes.
6. **feat-24 · biblioteca-access**: frente F. Infra Cloudflare e link no site.
   Depende do endereço e da lista de acesso.

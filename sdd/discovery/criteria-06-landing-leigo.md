# Critérios e Definições Técnicas 06 · Landing para quem não é técnico

## 1. Escopo técnico
Referência: `discovery-06-landing-leigo.md`.

| # | Frente | Onde mexe |
|---|---|---|
| A | Home enxuta e ponte para o GitHub | `src/pages/index.astro`, `src/data/sources/decisoes.json` (deixa de ser usado na home), `public/images/home/*` |
| B | Avatar que vira moeda | `src/presentation/components/Avatar.astro` (ou novo `AvatarFlip.astro`), `src/assets/` |
| C | Cena 3D na primeira dobra | novo `src/presentation/components/HeroScene.astro`, `src/pages/index.astro` |
| D | README do perfil (externo) | repo `nathanramorim/nathanramorim`, branch `feat/alinhar-perfil-sugestao` |

## 2. Restrições
- **Constituição precisa mudar antes de A.** A Missão cita "tomada de decisão
  (decisões de arquitetura, princípios, cases)" no site, e a decisão "Estrutura
  de conteúdo" diz "página única com todas as seções". A frente A muda isso:
  registrar em `constitution.md` que a home é para o leigo e que o conteúdo
  técnico mora no perfil do GitHub.
- **Sem dependência nova.** `three@0.187.0` já está no projeto (usado no hover
  da biblioteca). A moeda do avatar é CSS 3D, sem Three.js.
- **Site estático.** Nada de backend. Tudo roda no navegador.
- **Regras de texto da constituição.** Eyebrow só com `.eyebrow`, sem travessão,
  `·` como separador, sem hex novo em componente (usar tokens).
- **Temas.** Cena 3D e avatar funcionam no claro e no escuro, lendo tokens
  (`--accent`, `--bg`) e reagindo à troca de tema sem recarregar.
- **Movimento reduzido.** Com `prefers-reduced-motion: reduce`: sem animação da
  cena (quadro estático ou só o fundo) e troca do avatar sem giro (troca direta).
- **README do perfil é publicação externa.** Só com aprovação explícita.

## 3. Decisões técnicas por frente

### A · Home enxuta
- Remover da home as seções `#como-entrego`, `#decisoes` e as duas
  `.img-section` (princípios e cases). As imagens ficam em `public/` por ora
  (o `/bio` ou outras páginas podem usar); limpar só se nada mais usar.
- Novo bloco "Para quem é técnico": eyebrow, uma frase, botão
  `github.com/nathanramorim` (abre em nova aba). Reaproveita `.btn-outline`.
- Experiência resumida: lista de empresas, cargo atual e anos, com link
  "Ver currículo completo" para `/cv`. Os tempos continuam calculados por
  `comTempoCalculado`.
- Revelação por seção (`.rv-item`) e textos de fundo (`data-rv-bg`) continuam
  nas seções que ficam.

### B · Avatar que vira moeda
- Botão (`<button type="button">`) envolve as duas faces: frente = foto atual
  (`src/assets/avatar.jpg` via `astro:assets`), verso = cartoon.
- CSS: contêiner com `perspective`, cartão interno com `transform-style:
  preserve-3d` e `transition: transform .6s`; classe `is-virado` aplica
  `rotateY(180deg)`; faces com `backface-visibility: hidden`.
- Estado: `aria-pressed` alterna; `aria-label` "Ver versão cartoon" ou
  "Ver foto". Teclado: Enter e Espaço (nativo do botão). Foco visível.
- Ícone pequeno (girar, 14 a 16 px) num selo no canto inferior direito do
  avatar, com fundo `--panel` e borda `--panel-border`. Novo nome no
  `Icon.astro` (ex.: `rotate`), traço igual aos demais.
- Cartoon com `loading="lazy"` só depois da primeira pintura, para não pesar
  o LCP. Precisa de arquivo de pelo menos 360 px (ideal 512 px).
- Sem persistência: recarregar a página volta para a foto.
- Escopo: só no cartão do hero da home. O `/cv` mantém a foto.

### C · Cena 3D
- Conceito recomendado: rede de pontos que se conectam por linhas quando estão
  perto, com leve rotação e reação suave ao ponteiro (remete a rede neural).
- Componente `HeroScene.astro` com um `<canvas aria-hidden="true">` atrás do
  hero (`position:absolute; inset:0; z-index` abaixo do texto).
- Carregamento: `import('three')` dentro de `requestIdleCallback` (fallback
  `setTimeout`) depois do `load`. Nunca bloqueia a primeira pintura.
- Desempenho: `devicePixelRatio` limitado a 2; quantidade de pontos menor
  abaixo de 768 px; `IntersectionObserver` pausa o `requestAnimationFrame`
  quando o hero sai da tela; pausa também com `document.hidden`.
- Cores: lidas de `getComputedStyle(document.documentElement)` (`--accent`)
  e relidas quando `data-theme` muda (`MutationObserver` no `<html>`).
- Sem WebGL: o canvas não aparece e o hero fica como hoje.
- Movimento reduzido: não inicia a animação; no máximo um quadro estático.

### D · README do perfil
- Fechar a sugestão da branch `feat/alinhar-perfil-sugestao` com o
  posicionamento de treinamento (tirar "sistema funcionando" e "agentes que
  vão da tarefa ao deploy"). Merge só com ok do usuário.

## 4. Visão C4 · Contexto
```mermaid
C4Context
  title Contexto · nathanramorim.com depois do discovery 06
  Person(leigo, "Visitante não técnico", "Dono de negócio, gestor, quem quer aprender")
  Person(tecnico, "Visitante técnico", "Dev, tech lead, recrutador técnico")
  System(site, "nathanramorim.com", "Landing curta: o que ele faz, treinamento, skills, prova leve")
  System_Ext(github, "Perfil do GitHub", "Decisões, princípios, fluxo de entrega, cases")
  System_Ext(busize, "busize.com.br", "Treinamento e mentoria")
  System_Ext(whats, "WhatsApp", "Contato direto")
  Rel(leigo, site, "Entende o que ele faz")
  Rel(tecnico, site, "Passa pela home")
  Rel(site, github, "Bloco 'Para quem é técnico'")
  Rel(site, busize, "Conhecer a Busize")
  Rel(site, whats, "Conversar")
```

## 5. Visão C4 · Contêiner
```mermaid
C4Container
  title Contêiner · home
  Person(visitante, "Visitante")
  System_Boundary(site, "Site estático (Astro, GitHub Pages)") {
    Container(index, "index.astro", "Astro", "Ordem das seções e textos")
    Container(avatar, "AvatarFlip", "Astro + CSS 3D", "Foto e cartoon, botão com aria-pressed")
    Container(scene, "HeroScene", "Astro + Three.js sob demanda", "Rede de pontos atrás do hero")
    Container(dados, "src/data/sources/*.json", "JSON", "Experiências, skills, podcasts")
  }
  System_Ext(github, "Perfil do GitHub")
  Rel(visitante, index, "Abre a home")
  Rel(index, avatar, "Renderiza no cartão do hero")
  Rel(index, scene, "Carrega depois da pintura")
  Rel(index, dados, "Lê no build")
  Rel(index, github, "Link para o técnico")
```

## 6. Critérios de aceitação
**A · Home enxuta**
- [ ] A home não tem mais as seções de fluxo, decisões, princípios e cases.
- [ ] Existe um bloco "Para quem é técnico" com botão para `github.com/nathanramorim`.
- [ ] Experiência aparece resumida, com link para `/cv`.
- [ ] `constitution.md` registra a mudança de missão e de estrutura.
- [ ] Build sem erro; nenhum link interno quebrado.

**B · Avatar**
- [ ] Clique, Enter ou Espaço gira o avatar e mostra o cartoon; repetir volta à foto.
- [ ] `aria-pressed` e `aria-label` mudam a cada troca.
- [ ] O ícone de girar aparece no canto do avatar nos dois temas.
- [ ] Com movimento reduzido, a troca acontece sem giro.
- [ ] O cartoon não aparece serrilhado em tela de alta densidade.

**C · Cena 3D**
- [ ] A cena começa só depois da primeira pintura; o texto do hero aparece antes.
- [ ] Lighthouse mobile da home: desempenho não cai mais de 5 pontos em relação
      à medição feita antes da feature (registrar o número de partida na spec).
- [ ] A animação pausa com o hero fora da tela e com a aba em segundo plano.
- [ ] Cores acompanham a troca de tema sem recarregar.
- [ ] Sem WebGL ou com movimento reduzido, o hero fica legível e sem animação.

**D · Perfil**
- [ ] README do perfil sem "sistema funcionando", publicado antes ou junto da frente A.

## 7. Riscos técnicos
- Three.js no hero pode pesar no celular: mitigado com carregamento tardio,
  menos pontos em tela pequena e pausa fora da tela.
- Faces do avatar com `backface-visibility` têm bugs antigos no Safari: testar
  no Safari do Mac e do iPhone; se falhar, trocar por crossfade.
- Cartoon em 192 px: sem arquivo maior, o verso fica borrado. Bloqueia B.

## 8. Handoff para `/nova-feature`
| Feature | Frente | Depende de |
|---|---|---|
| feat-25 · home enxuta e ponte para o GitHub | A | resposta às perguntas 2 e 3; constituição atualizada; feat do perfil (D) |
| feat-26 · avatar que vira moeda | B | cartoon em alta resolução (pergunta 1) |
| feat-27 · cena 3D no hero | C | conceito aprovado (pergunta 4) |
| perfil · README alinhado ao treinamento | D | ok do usuário (pergunta 5) |

Ordem sugerida: D e A juntas (para o técnico não cair na mensagem antiga),
depois B, depois C. B e C são independentes e podem andar em paralelo.

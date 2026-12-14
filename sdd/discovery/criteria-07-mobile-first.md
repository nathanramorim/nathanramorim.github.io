# Critérios e Definições Técnicas 07 · Site pensado primeiro para o celular

## 1. Escopo técnico
- `src/styles/global.css`: tokens de ponto de quebra, tipografia e espaço; cabeçalho (`.chrome`, `.chrome-nav`, `.chrome-cta`); botão flutuante (`.wa-float`).
- `src/layouts/RetroLayout.astro`: marcação do cabeçalho e do menu no celular.
- `src/pages/index.astro`: hero (`.hero-stage`, `.hero-grid`, `.hero-card`), selo do topo, seções.
- `src/presentation/components/`: `SkillsSection`/grade de ferramentas, `EstudeComigo`, `ExperienceTimeline`, `SiteFooter`, `HeroScene`, `AvatarFlip`.
- Páginas `/projetos`, `/cv`, `/blog` herdam o cabeçalho e os tokens; só ajustes pontuais.

## 2. Restrições
- Constituição: selo só com `.eyebrow`, sem travessão, `·` como separador, nenhuma cor hex nova em componente.
- Sem dependência nova. CSS puro para menu, faixas com rolagem lateral (`scroll-snap`) e pontos de quebra.
- Tema claro e escuro (`data-theme`) e `prefers-reduced-motion` continuam funcionando em tudo.
- O menu precisa funcionar sem JavaScript pesado: `<details>`/`<summary>` ou um botão com `aria-expanded` e poucas linhas de script.
- Páginas estáticas no GitHub Pages; nada de detecção de aparelho no servidor.
- Não piorar o desempenho medido no fim da feat-27 (FCP e LCP em torno de 110 ms no teste local).

## 3. Decisões técnicas por frente

### A · Base mobile-first
- Pontos de quebra viram 3 tokens, sempre com `min-width`: `--bp-sm: 640px`, `--bp-md: 960px`, `--bp-lg: 1200px`. Como `@media` não lê variável CSS, os valores ficam documentados no topo do `global.css` e repetidos literalmente nas regras.
- Os 6 pontos de quebra atuais (540, 640, 820, 860, 900, 960) migram para esses 3.
- Escala de texto com `clamp()` para h1, h2 e texto de abertura (o h1 hoje vai de 32 px a 44,8 px por saltos).
- Texto corrido com no mínimo 14 px no celular; `.eyebrow` pode ficar em 12 px.
- Área de toque com no mínimo 44 x 44 px em links e botões (`min-height` e `padding`, sem mudar o tamanho visual do texto).
- `env(safe-area-inset-*)` no cabeçalho fixo e no botão flutuante, para o iPhone com notch.

### B · Cabeçalho
- No celular, uma linha de até 64 px: nome, botão de tema e botão de menu.
- Links (Início, Extensões de IA, Blog) entram num painel que abre abaixo do cabeçalho; foco preso no painel enquanto aberto e `Esc` fecha.
- `.chrome-cta` ("Vamos conversar") fica na barra do celular, com destaque maior (decisão do Nathan, feat-29).
- A partir de `--bp-sm`, volta o cabeçalho atual em linha.

### C · Primeira tela (hero)
- Selo do topo com texto curto no celular (uma linha em 360 px).
- Avatar (`AvatarFlip`, 72 a 88 px no celular) junto do título, dentro da primeira tela; o selo de virar continua visível.
- Os 4 números do card viram uma faixa compacta de 2 x 2 abaixo dos botões, ou descem para depois da Busize.
- Botão principal com largura total no celular; "Ver no GitHub" como link secundário.
- Meta: título, avatar e botão principal visíveis em 390 x 844 sem rolar.

### D · Seções longas
- Skills de IA: faixa com rolagem lateral (`overflow-x:auto`, `scroll-snap-type:x mandatory`, card com 82% da largura para mostrar a borda do próximo), banner menor. Alternativa, conforme a resposta do Nathan: 3 cards e link para `/projetos`.
- Biblioteca: mesma faixa com rolagem lateral, ou grade de 2 x 2 com capa compacta.
- Experiência e podcasts: rever espaçamentos; sem mudar a estrutura.
- Meta: home com até 5.100 px de altura em 390 px (hoje 9.448 px).

### E · Botão flutuante do WhatsApp
- Menor no celular (48 px) e com espaço reservado: `padding-bottom` no `main` para o último conteúdo não ficar embaixo dele.
- Opcional, conforme a resposta do Nathan: esconder com `IntersectionObserver` quando a chamada final ou o rodapé estiverem na tela.

### F · Cena 3D no celular
- Abaixo de `--bp-sm`: menos pontos (de 50 para 24) e sem ligações, ou imagem estática, conforme a resposta do Nathan.
- Continua carregando só depois do evento `load` e respeitando `prefers-reduced-motion`.

## 4. Visão C4 · Contexto
```mermaid
C4Context
  title Contexto · visitante no celular
  Person(leigo, "Visitante não técnico", "Chega pelo celular via WhatsApp, Instagram, LinkedIn ou podcast")
  Person(tec, "Visitante técnico", "Chega pelo GitHub ou LinkedIn")
  System(site, "nathanramorim.com", "Site estático Astro no GitHub Pages")
  System_Ext(wa, "WhatsApp", "Conversa direta")
  System_Ext(gh, "GitHub", "Decisões, princípios e cases")
  System_Ext(busize, "busize.com.br", "Treinamento")
  Rel(leigo, site, "Lê no celular")
  Rel(tec, site, "Lê no celular ou no computador")
  Rel(site, wa, "Botão flutuante")
  Rel(site, gh, "Ver no GitHub")
  Rel(site, busize, "Conhecer a Busize")
```

## 5. Visão C4 · Contêiner
```mermaid
C4Container
  title Contêiner · onde o mobile-first mexe
  Container(tokens, "global.css", "CSS", "Tokens de quebra, texto, espaço, toque; cabeçalho; botão flutuante")
  Container(layout, "RetroLayout.astro", "Astro", "Cabeçalho e menu do celular")
  Container(home, "index.astro", "Astro", "Hero, ordem e espaçamento das seções")
  Container(comp, "Componentes", "Astro", "Skills, EstudeComigo, Experiência, Rodapé")
  Container(fx, "HeroScene e AvatarFlip", "Astro + Three.js", "3D leve e avatar na primeira tela")
  Rel(layout, tokens, "Usa")
  Rel(home, tokens, "Usa")
  Rel(comp, tokens, "Usa")
  Rel(home, fx, "Inclui")
  Rel(home, comp, "Inclui")
```

## 6. Critérios de aceitação
- [ ] Em 360, 390 e 430 px: nenhuma rolagem lateral em `/`, `/projetos`, `/cv`, `/blog` e num post do blog.
- [ ] Cabeçalho do celular em uma linha, até 64 px, sem texto quebrado.
- [ ] Menu do celular abre e fecha por toque e teclado, com `aria-expanded` correto e `Esc` fechando.
- [ ] Em 390 x 844: título, avatar e botão principal visíveis sem rolar.
- [ ] O avatar continua virando com o toque, e o selo de virar fica visível.
- [ ] Home com até 5.100 px de altura em 390 px.
- [ ] Nenhum texto coberto pelo botão flutuante em nenhuma seção.
- [ ] Texto corrido com no mínimo 14 px no celular; `.eyebrow` com no mínimo 12 px.
- [ ] Todos os links e botões com área de toque de no mínimo 44 x 44 px.
- [ ] No máximo 3 pontos de quebra no CSS, todos com `min-width`.
- [ ] Tema claro e escuro conferidos no celular.
- [ ] Lighthouse modo celular: acessibilidade de 90 ou mais e desempenho de 90 ou mais (o pacote `lighthouse` precisa de autorização para baixar).
- [ ] Teste num iPhone com Safari e num Android com Chrome, feito pelo Nathan.
- [ ] Computador (1280 px ou mais) sem regressão visual em relação ao de hoje.

## 7. Riscos técnicos
| Risco | Mitigação |
|---|---|
| Trocar de `max-width` para `min-width` quebra o computador | Migrar componente por componente e comparar capturas em 390 e 1280 px a cada passo |
| Faixa com rolagem lateral passa despercebida | Card com 82% da largura mostra a borda do próximo; indicador de posição opcional |
| Menu do celular piora a acessibilidade | `aria-expanded`, foco preso, `Esc`, teste com leitor de tela do iPhone |
| Servidor de desenvolvimento serve CSS antigo | Reiniciar e limpar `node_modules/.vite`; conferir o CSS do `dist` |
| Medir no quadro de 390 px não é igual ao aparelho | Teste final no iPhone e no Android |

## 8. Handoff para `/nova-feature`
Ordem sugerida, uma branch e um PR por feature:
1. **feat-28-base-mobile-first** · frente A: tokens, 3 pontos de quebra com `min-width`, escala de texto, área de toque, safe area. Sem mudança visual grande; prepara o resto.
2. **feat-29-cabecalho-celular** · frente B, mais frente E (botão flutuante).
3. **feat-30-hero-celular** · frentes C e F.
4. **feat-31-secoes-longas-celular** · frente D.

Bloqueio para começar: respostas às 5 perguntas do `discovery-07-mobile-first.md` §7 (só as perguntas 1 a 4 mudam a implementação).

# Constituição — nathan-amorim (site pessoal)

## Missão
Site pessoal (portfólio + currículo + blog) de Nathan Amorim. A home fala
com quem não é técnico: o que ele faz (treinamento e mentoria em IA pela
Busize), skills abertas, experiência e conteúdo. A tomada de decisão
(fluxo de entrega, decisões de arquitetura, princípios, cases) mora no perfil
do GitHub, e a home leva o técnico até lá (discovery 06).

## Stack
| Camada | Escolha | Motivo |
|--------|---------|--------|
| Framework | Astro (output static) | Site estático, deploy simples em GitHub Pages |
| Linguagem | TypeScript | Tipagem em entidades/usecases (Clean Architecture) |
| Estilo | CSS puro com variáveis (`src/styles/global.css`) + `<style>` scoped por página/componente | Sem framework CSS; tema claro/azul + Montserrat |
| Hospedagem | GitHub Pages | `.github/workflows/deploy.yml`, deploy automático a cada push em `main` |
| Config | `src/data/sources/*.json` + `blog.config.toml` + `pages.config.toml` | Conteúdo (experiências, skills, certificações, posts) fora do código; liga/desliga incremental de posts e páginas |
| Secrets | nenhum (site 100% estático, sem backend) | — |

## Decisões resolvidas
| Decisão | Resolução |
|---------|-----------|
| Tema visual | Claro (padrão) e escuro, ambos com tokens semânticos do design system pessoal (`resources-ia/design-systems/nathan-amorim`). Claro: fundo branco, `--accent:#2563eb`. Escuro: `--bg:#0d0f14`, `--accent:#4f8ef7`. Tipografia Inter e JetBrains Mono (feat-20) |
| Estrutura de conteúdo | Home curta para o leigo; conteúdo técnico (decisões, princípios, fluxo, cases) no perfil do GitHub, com um bloco "Para quem é técnico" na home (discovery 06). `/cv` existe à parte para impressão/PDF, reaproveitando `ResumeSection` |
| Contato principal | WhatsApp (`wa.me/553198953514`) via CTA no hero, banner, footer e bolha flutuante — não formulário |

## Design System (padrões obrigatórios)

### Eyebrow (badge de rótulo de seção)
- Todo rótulo de seção é `<p class="eyebrow">texto</p>`. Nunca estilizar um
  badge do zero — sempre reutilizar essa classe.
- Sobre fundo escuro (ex. cards com `background: var(--text)`), adicionar
  `eyebrow-on-dark`: `<p class="eyebrow eyebrow-on-dark">texto</p>`.
- Para centralizar um eyebrow dentro de uma seção, usar
  `style="text-align: center;"` no próprio elemento — o CSS global já trata
  isso via `.eyebrow[style*="center"]` (não esticar a pill; ela deve ficar
  do tamanho do conteúdo, centralizada).
- `.eyebrow` define `color`/`font-size`/`font-weight` com `!important` de
  propósito: containers costumam ter regras genéricas tipo `.algo p { color:
  ...; font-size: ...; }` que vazam por especificidade para qualquer `<p>`
  filho, incluindo o eyebrow. Ao criar uma nova seção com texto solto em
  `<p>`, prefira seletor `.algo > p` (filho direto) em vez de `.algo p`
  quando o container também tiver um `.eyebrow` dentro.

### Chip (rótulo curto de tipo ou categoria)
- `.chip` é global (`global.css`). Para espaçar, envolver num container
  (ex. `.ferramenta-tipo`), sem sobrescrever o próprio `.chip` (Regra 1).

### Ritmo vertical
- Toda seção de nível superior de uma página usa `padding: 72px 0`. Não usar
  margens ad-hoc em grids/listas internos para espaçamento externo — quem
  controla o espaço entre seções é sempre o `padding` da própria `<section>`.

### Títulos de seção
- `.section-title` (1.5rem / peso 800) é o tamanho padrão de todo `<h2>` de
  seção. Títulos que fogem desse padrão (ex. layouts em duas colunas) devem
  manter o mesmo `font-size`/`font-weight`, ajustando só alinhamento.

### Blog — linkagem interna
- Todo post novo ou editado passa pela skill
  [`blog-internal-linking`](../../.claude/skills/blog-internal-linking/SKILL.md):
  checar conexão temática genuína com posts já publicados e adicionar
  link interno contextual (`[âncora descritiva](/blog/slug)`) dentro do
  texto corrido — nunca uma seção solta de "posts relacionados", nunca
  link forçado sem conexão real. Objetivo: SEO on-page e navegabilidade
  entre posts.

### Publicação incremental (páginas e posts)
- Qualquer página ou post que precise de liga/desliga sem deploy de
  código novo usa o padrão `*.config.toml` + `*ConfigRepository`:
  `blog.config.toml`/`BlogConfigRepository` para posts,
  `pages.config.toml`/`PagesConfigRepository` para páginas fixas (ex.
  `/cv`). Página desabilitada faz `Astro.redirect('/', 302)` (o build
  estático gera meta-refresh + `noindex`) em vez de sumir do repositório
  — nenhum dado ou componente é apagado, só fica indisponível até
  religar. Ao criar uma nova página que pode precisar ser
  desligada/religada no futuro, seguir esse mesmo padrão em vez de
  inventar um mecanismo novo.

### Tema claro e escuro
- O tema é escolhido por `data-theme` no `<html>` (`claro` ou `escuro`).
  Ordem: escolha salva em `localStorage` (`tema`), depois
  `prefers-color-scheme`, depois claro. O script inline bloqueante no `<head>`
  de `RetroLayout.astro` define o atributo antes da primeira pintura.
- Botão `#tema-toggle` na barra superior, com `aria-pressed`. É um `<button>`,
  então funciona com teclado.
- O nome acessível e o texto visível do botão são fixos ("Tema escuro"). Quem
  diz o estado é só o `aria-pressed` (`true` = tema escuro ligado). Nunca trocar
  o texto conforme o tema. O estado também aparece sem depender só de cor: lua
  preenchida quando ligado, mais a chave liga/desliga no menu do celular.
- `color-scheme` é declarado por tema (`light` em `:root`, `dark` em
  `[data-theme="escuro"]`). Isso impede que o Auto Dark Mode do navegador
  escureça seções do tema claro por conta própria.
- Cores só por token. Quem precisa de cor fixa (WhatsApp, impressão) fica de
  fora, com justificativa no próprio código.
- Imagens com fundo claro têm versão `-escuro.svg`, trocada por CSS
  (`.img-tema-claro` / `.img-tema-escuro`). Impressão mostra só a versão clara.

### Cabeçalho (barra superior)
- Fica em `RetroLayout.astro` e é escrito do celular para o computador. Página
  com `hideChrome` (ex. `/bio`) não tem barra.
- Celular: uma linha de 64 px com nome, "Vamos conversar" em destaque (44 px de
  altura) e botão hambúrguer `.chrome-menu-btn` (44 x 44 px).
- O hambúrguer usa `aria-expanded`, `aria-controls="chrome-menu"` e nome
  "Abrir menu" / "Fechar menu".
- O painel `nav#chrome-menu` tem os links (48 px de altura) e o botão de tema.
  "Vamos conversar" fica sempre fora dele.
- Menu aberto: foco vai para o primeiro link, Tab e Shift+Tab circulam entre o
  painel e o botão de fechar. Fecha com `Esc`, toque fora, clique num link ou ao
  passar para a largura de computador.
- A partir de 760 px: links em linha, botão de tema só com ícone, sem hambúrguer.

## Regras (máx. 10)
1. Nunca sobrescrever badges/pills (`.eyebrow`, `.chip`, `.hashtag`) com
   estilos ad-hoc — seguir o Design System acima.
2. Toda seção de nível superior usa `padding: 72px 0` (ver Design System).
3. Antes de declarar `.algo p { ... }`, verificar se `.algo` contém um
   `.eyebrow` ou outro badge que vazaria a regra.
4. `color-scheme` acompanha o tema ativo (ver "Tema claro e escuro"). Não
   declarar `light only` de novo: o site suporta os dois temas.
5. Conteúdo do currículo (experiências, formação, skills, certificações,
   idiomas) vive só em `src/data/sources/*.json` — nunca hardcoded em
   componente ou página.
6. Todo texto do site evita travessão (`—`/`–`); usar `·` como separador,
   conforme já padronizado em datas e headers.
7. Mudanças visuais relevantes (novo padrão de componente, nova cor, etc.)
   devem ser registradas aqui, não só no código.
8. Todo post de blog novo/editado passa pela skill `blog-internal-linking`
   antes de publicar (ver Design System > Blog).

# feat-19 · Skills de IA

**Status:** done (aguardando merge)
**Branch:** `feat/skills-de-ia`
**Origem:** `sdd/discovery/criteria-05-reposicionamento-metodo.md` §3 E

## Objetivo
Mostrar todas as skills e plugins abertos do Nathan e apresentar a seção
como **Skills de IA**, falando a língua de quem procura "skill do Claude".

## Entregas
1. **5 itens novos em `src/data/sources/ferramentas.json`**, com os campos
   atuais (`nome`, `frase`, `problema`, `solucao`, `imagem`, `url`) e um novo
   campo `tipo`:
   - `site-map-studio` · Skill
   - `design-system-studio` · Skill
   - `mcp-picker` · Plugin Claude Code
   - `reel-studio` · Plugin Claude Code
   - `voice-studio` · Plugin Claude Code
   Os 3 atuais também ganham `tipo` (Plugin Claude Code · agy). A ordem e
   os textos saem do README de cada repositório, em linguagem para leigos.
2. **Banners** copiados do README de cada repositório para
   `public/images/ferramentas/<nome>.svg` (mesmo padrão dos atuais).
3. **Seção "Skills de IA"** na home (`index.astro`) e em `/projetos`:
   - Eyebrow "Skills de IA · abertas" (separador `·`, Regra 6).
   - Título sobre habilidades prontas que o Claude aprende e que facilitam o
     dia a dia.
   - Lead curto que explica o que é uma skill para quem é leigo. O Forge SDD
     continua citado como a metodologia por trás.
   - Chip de tipo em cada card, usando o padrão `.chip` existente (Regra 1).
   - Nenhum número fixo no texto ("três plugins" sai).
4. **Contador do hero calculado**: `ferramentas.length + 1` (Forge SDD), com
   rótulo "Skills e ferramentas abertas".
5. **SEO**: "skills para Claude Code" e "skills de IA" no título ou no lead da
   seção.

## Fora de escopo
- `brag` (sem banner) e `gta-vi-design` (não é skill).
- Novo design system, tema escuro e transições (feat-20 a feat-22).

## Critérios de aceitação
- [x] 8 cards na seção, cada um com banner, chip de tipo e link para o repo.
- [x] O hero mostra 9, calculado a partir do JSON.
- [x] Nenhum "três"/"3" fixo no texto da seção, e nenhum travessão.
- [x] Banners carregam sem erro (`npm run build` e conferência visual).
- [x] Os chips não sobrescrevem o estilo de `.chip` (Regra 1).

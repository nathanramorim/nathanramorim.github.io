# Discovery 07 · Site pensado primeiro para o celular

## 1. Contexto / Porquê
O site foi desenhado e revisado no computador. Cada seção nova (discoveries 03 a
06) ganhou um ajuste de celular depois, com um `@media (max-width: …)` próprio.
O resultado no celular é ruim: funciona, mas não foi pensado para ele.

O visitante que o discovery 06 quer atingir (dono de negócio, gestor, pessoa que
quer aprender IA) chega quase sempre pelo celular: link no WhatsApp, Instagram,
LinkedIn ou podcast. Se a primeira tela no celular não responde "o que ele faz e
como falo com ele", a home enxuta do discovery 06 perde o efeito.

## 2. O que medimos (home em 390 px, largura de um iPhone)
Medição feita no Chrome do computador, com a página num quadro de 390 px e de
360 px. Não substitui o teste num aparelho de verdade.

| Ponto | O que acontece | Por que incomoda |
|---|---|---|
| Rolagem lateral | Não tem, nem em 360 px | Base boa, manter |
| Cabeçalho | 97 px fixos no topo. "Extensões de IA" e "Vamos conversar" quebram em duas linhas | Ocupa 12% da tela o tempo todo e parece desalinhado |
| Primeira tela | Título, texto e botões cabem. O selo do topo quebra em duas linhas. O avatar e os números só aparecem em 759 px, fora da primeira tela | A foto e o avatar que vira moeda (feat-26) não são vistos sem rolar |
| Botão flutuante do WhatsApp | 58 px fixos no canto e cobre o fim das linhas de texto em todas as seções | Atrapalha a leitura e repete o "Vamos conversar" do cabeçalho |
| Tamanho da home | 9.448 px, cerca de 11 telas | Muita rolagem para quem só quer entender e chamar |
| Skills de IA | 8 cards com banner grande, um embaixo do outro: 2.443 px, quase 3 telas | A seção mais longa da home fala de ferramenta técnica para o leigo |
| Biblioteca de estudo | 4 capas, uma por linha: 1.621 px, quase 2 telas | Longa para uma seção de apoio |
| Texto pequeno | Selos com 12 px (9 vezes), chips com 12,5 px, menu com 13 px, períodos da experiência com 13,6 px | Difícil de ler no celular |
| Área de toque | Links do menu com 16 px de altura, links do rodapé com 17 px, link "Forge SDD" com 19 px | Abaixo dos 44 px que Apple e Google recomendam |
| Cena 3D | Roda no celular com 50 pontos | Gasta bateria para um efeito que no celular aparece pouco |

As outras páginas (`/projetos`, `/cv`, `/blog`) não têm rolagem lateral, mas
têm o mesmo cabeçalho de 97 px e o mesmo botão flutuante.

Na raiz técnica: o CSS tem 6 pontos de quebra diferentes (540, 640, 820, 860, 900
e 960 px), todos no sentido do computador para o celular. Não existe uma base
comum de tamanhos.

## 3. Hipótese
Se a home for desenhada primeiro para a tela de 360 a 430 px, com cabeçalho de
uma linha, primeira tela completa (quem é, o que faz, foto e como chamar) e
seções longas resumidas, o visitante do celular entende a proposta e chama no
WhatsApp com menos rolagem. O computador ganha com isso, porque passa a ser a
versão ampliada de uma base que já funciona.

## 4. Para quem
| Persona | Como chega | O que precisa no celular |
|---|---|---|
| Dono de negócio ou gestor | Link no WhatsApp ou LinkedIn | Ler a frase, ver a foto e chamar com um toque |
| Pessoa que quer aprender IA | Instagram, podcast | Ver a Busize e a biblioteca sem rolar 2 telas por seção |
| Técnico | GitHub ou LinkedIn | Achar o botão do GitHub rápido; o resto ele vê no computador |

## 5. Como (macro)
1. **Base primeiro para o celular.** Tamanhos de texto, espaços e pontos de quebra
   viram poucos tokens comuns, escritos do celular para o computador.
2. **Cabeçalho de uma linha.** Nome, tema e um botão de menu no celular. Os links
   vão para um menu que abre. Altura de até 64 px.
3. **Primeira tela completa.** Selo curto, título, avatar pequeno perto do título
   e um botão principal. Os números do card descem ou ficam numa faixa compacta.
4. **Um só jeito de chamar no celular.** O botão flutuante do WhatsApp fica, mas
   sem cobrir texto, e o "Vamos conversar" sai do cabeçalho no celular.
5. **Seções longas resumidas.** Skills de IA e biblioteca viram faixas com rolagem
   lateral (com a borda do próximo card aparecendo) ou mostram poucos itens e um
   link para ver todos.
6. **Leitura e toque.** Texto de no mínimo 14 px (selos podem ficar em 12 px,
   que já são maiúsculos e espaçados) e área de toque de no mínimo 44 px.
7. **3D mais leve no celular.** Menos pontos ou imagem parada, a decidir.

## 6. Fora do escopo
- Conteúdo e textos (decididos nos discoveries 05 e 06).
- Novo design visual: cores, fontes e componentes continuam os mesmos.
- Aplicativo ou PWA.

## 7. Perguntas para o Nathan
1. **Menu no celular:** botão de menu que abre uma lista (recomendado) ou links
   numa faixa com rolagem lateral abaixo do nome?
2. **Skills de IA na home:** faixa com rolagem lateral com os 8 cards
   (recomendado) ou só 3 cards e "ver todas" para `/projetos`?
3. **Cena 3D no celular:** versão mais leve com menos pontos (recomendado),
   imagem parada ou desligada?
4. **Botão flutuante do WhatsApp:** manter sempre, ou esconder quando a chamada
   final ou o rodapé estiverem na tela?
5. **Aparelhos de teste:** você testa no seu iPhone; tem algum Android à mão?

## 8. Como saber se deu certo
- Primeira tela do celular (390 x 844) mostra título, foto e botão de conversar.
- Home com no máximo 6 telas de altura no celular (hoje são 11).
- Nenhum texto coberto pelo botão flutuante.
- Lighthouse modo celular: acessibilidade e desempenho de 90 ou mais.
- Depois de publicar: mais cliques no WhatsApp vindos do celular (se houver
  medição; hoje o site não tem analytics).

# Discovery 06 · Landing para quem não é técnico

## 1. Contexto / Porquê
A home de nathanramorim.com cresceu seção por seção. Hoje ela tem, nesta ordem:
hero, Busize com treinamento, pilares, como eu entrego (fluxo), decisões de
arquitetura, princípios de decisão, cases, experiência, skills de IA, podcasts,
blog, chamada final e biblioteca de estudo.

Boa parte disso é conteúdo técnico: o fluxo de entrega com agentes, as duas
decisões de arquitetura, os seis princípios e os cases. Tudo isso já existe no
perfil do GitHub (`github.com/nathanramorim`), com os mesmos diagramas.

Dois visitantes chegam à home com perguntas diferentes:
- **Quem não é técnico** (dono de negócio, gestor, pessoa que quer aprender)
  quer saber em poucos segundos: "o que esse cara faz e como ele me ajuda?".
  Hoje essa resposta fica diluída entre diagramas que ele não precisa ler.
- **Quem é técnico** quer ver como a pessoa pensa e decide. Esse visitante vai
  para o GitHub de qualquer forma.

O posicionamento já foi decidido em sessões anteriores: treinamento e mentoria
em IA, não fábrica de sistema. A seção Busize já fala isso. Falta a home inteira
contar a mesma história, de forma curta, e chamar atenção logo na primeira dobra.

## 2. Hipótese
Uma home mais curta, que responde "o que ele faz" para o leigo e manda o técnico
para o GitHub, gera mais conversas qualificadas do que a home longa de hoje.
Um efeito 3D no topo e o avatar que vira o personagem cartoon passam, sem
precisar explicar, a ideia de alguém que domina IA e tecnologia, e deixam a
página memorável.

## 3. Para quem
| Persona | O que procura | O que a home entrega |
|---|---|---|
| Dono de negócio ou gestor, não técnico | Saber se Nathan resolve o problema dele com IA | Frase clara, treinamento e mentoria pela Busize, prova leve (experiência, podcasts), WhatsApp |
| Pessoa que quer aprender IA | Saber se dá para estudar com ele | Busize treinamento, biblioteca de estudo, skills abertas |
| Técnico (dev, tech lead, recrutador técnico) | Ver como ele decide e entrega | Um bloco curto que leva ao GitHub, onde estão decisões, princípios, fluxo e cases |

## 4. Como (macro)
1. **Home enxuta.** Saem da home: como eu entrego (fluxo), decisões de
   arquitetura, princípios de decisão e cases. No lugar entra **um bloco curto
   "Para quem é técnico"**, com uma frase e um botão para o perfil do GitHub.
2. **Ordem que responde ao leigo.** Hero → Busize e treinamento → pilares →
   skills de IA → experiência resumida → podcasts e blog → chamada final.
3. **Efeito 3D na primeira dobra.** Uma cena leve atrás do hero que remete a IA
   (por exemplo, uma rede de pontos que se conectam e reage ao mouse). Chama
   atenção sem competir com o texto.
4. **Avatar que vira moeda.** No cartão do hero, clicar no avatar gira em 3D,
   como uma moeda, e mostra o personagem cartoon. Clicar de novo volta para a
   foto. Um ícone pequeno no canto do avatar avisa que dá para virar.
5. **Perfil do GitHub como destino.** Como a home passa a mandar o técnico para
   o GitHub, o README do perfil precisa estar com o posicionamento novo antes
   (hoje ele ainda fala em "sistema funcionando").

## 5. Fora de escopo
- Reescrever o currículo (`/cv`) e a página de skills (`/projetos`).
- Versão em inglês.
- Mudar a seção Busize, já publicada.
- Novos posts do blog.

## 6. Riscos
- **Peso na primeira dobra.** Uma cena 3D mal feita deixa a página lenta no
  celular. Mitigação técnica em `criteria-06` (carregar depois da pintura,
  pausar fora da tela, desligar com movimento reduzido).
- **Perder o técnico.** Se o README do perfil não estiver atualizado, o técnico
  cai numa mensagem antiga. Depende do item 5 do §4.
- **Avatar cartoon em baixa resolução.** O único arquivo encontrado tem 192 px,
  e o avatar aparece com 120 px em telas de alta densidade (precisa de ~360 px).
- **Efeito pelo efeito.** Se o 3D não remeter a IA, vira enfeite. O conceito
  precisa ser aprovado antes de codar.

## 7. Perguntas em aberto (para o usuário)
1. **Avatar cartoon:** você tem o personagem em alta resolução (512 px ou mais,
   fundo transparente)? O que encontrei está em
   `caso-autenticacao-cognito/assets/avatar/avatar-192.png`.
2. **O que sai da home:** tirar de vez fluxo, decisões, princípios e cases, ou
   deixar um bloco curto com três links para essas partes no GitHub?
   Recomendação: um bloco só, com um botão.
3. **Experiência:** manter a linha do tempo completa ou resumir (empresas e
   anos) com link para `/cv`? Recomendação: resumir.
4. **Conceito do 3D:** rede de pontos conectados (remete a rede neural e IA),
   partículas que formam o seu nome, ou outro? Recomendação: rede de pontos.
5. **README do perfil:** atualizar antes desta entrega, já com o posicionamento
   de treinamento? A sugestão está na branch `feat/alinhar-perfil-sugestao`
   do repositório `nathanramorim/nathanramorim`.

# Discovery 05 · Reposicionamento: de "sistema funcionando" para método e conhecimento

## 1. Contexto / Porquê
Hoje o site (nathanramorim.com) promete **"Transformo problema de negócio em
sistema funcionando"**. A frase coloca o código como produto final. Ela também
está no perfil do GitHub, e por isso o site e o perfil falam a mesma língua.

O usuário quer subir um nível: o que ele entrega de verdade é **metodologia e
conhecimento aplicados para resolver problemas de negócio**. Sistema é só uma
das saídas possíveis, e às vezes nem é a certa. A Busize (busize.com.br, empresa
do usuário) já fala assim: "IA sem método vira tentativa e erro", diagnóstico
antes de construir, recomendação por escrito, "inclusive não usar IA", e
desenvolvimento só "quando a decisão é construir".

Hoje site pessoal e Busize contam histórias diferentes. O site vende entrega
técnica. A Busize vende método, diagnóstico e mentoria. O reposicionamento
alinha as duas.

Junto com a mudança de mensagem vêm três mudanças de forma:
- Adotar o novo design system, mantendo **as cores atuais e o avatar**.
- Trazer as transições já validadas no site da Busize.
- Oferecer **tema claro e escuro** com um botão de alternância.

E entra uma nova peça no ecossistema: a **Biblioteca de estudo**, a camada de
leitura do arsenal-ia. Ela é privada e fica num endereço separado, com login
pelo Cloudflare Access.

## 2. Hipótese
Quem contrata (dono de negócio, diretor, gestor de tecnologia) confia mais em
quem mostra **como pensa e decide** do que em quem promete "entregar sistema".
Um site que:
- abre com o **método** (entender o problema, decidir com critério, só então
  construir, com IA no jeito de trabalhar),
- prova o método com **experiência, decisões reais e ferramentas abertas**,
- e se conecta com a Busize como o lugar onde esse método vira serviço,

gera mais conversas qualificadas do que o posicionamento atual de executor
técnico, sem perder o público técnico, que continua achando experiência,
ferramentas, blog e podcast.

## 3. Para quem
- **Decisor de negócio**: quer saber se o Nathan resolve o problema dele, não
  qual linguagem usa. Precisa ver método, critério e resultado.
- **Gestor / líder técnico**: avalia senioridade, liderança e forma de decidir.
  Lê experiência, decisões de arquitetura, Forge SDD e blog.
- **Comunidade técnica**: chega por ferramentas abertas, podcast e blog.
- **O próprio Nathan e convidados** (Biblioteca): leitura privada do
  conhecimento organizado, com acesso controlado.

## 4. Como (macro)
1. **Nova mensagem central.** Trocar "sistema funcionando" por uma promessa de
   método e conhecimento aplicados a problemas de negócio. O sistema aparece
   como uma das saídas possíveis, não como a entrega principal.
2. **Ponte com a Busize.** A Busize aparece como o serviço desse método
   (diagnóstico, mentoria, desenvolvimento quando faz sentido), com link para
   busize.com.br. Os conceitos se repetem nos dois sites, sem copiar o texto.
3. **Manter o que funciona.** Experiência, ferramentas abertas, podcast e blog
   ficam, com textos revistos para a nova mensagem quando preciso.
4. **Perfil do GitHub em sincronia.** O README do perfil acompanha a nova frase
   central. Ajustar o perfil é uma entrega separada, fora deste repositório.
5. **Forma.** Novo design system com a paleta e o avatar atuais, transições no
   estilo da Busize e alternância de tema claro/escuro.
6. **Biblioteca de estudo.** Link no site para `estudos.nathanramorim.com`,
   publicado pelo próprio repositório da Biblioteca no Cloudflare Pages e
   protegido por login (Cloudflare Access). O site deixa
   claro que o acesso é restrito.

## 5. Fora de escopo
- Trocar o avatar ou a paleta de cores (pedido explícito do usuário).
- Reescrever posts do blog (a seção está ok).
- Mudar o conteúdo da Biblioteca. Ela tem repositório próprio
  (`biblioteca-estudo`); aqui só entra a publicação e a ligação com o site.
- Formulário de contato (o WhatsApp continua sendo o contato principal).

## 6. Riscos
| Risco | Mitigação |
|---|---|
| A mensagem nova ficar abstrata ("método", "conhecimento") e perder a clareza de hoje | Cada promessa vem acompanhada de prova: decisão real, case, ferramenta |
| Confundir o visitante sobre Nathan × Busize | Nathan é a pessoa e o método; Busize é onde contratar. Um bloco só, com um CTA claro |
| O design system da Busize puxar a identidade para teal/escuro e o site perder a cara própria | Usar a estrutura e os componentes do DS com os tokens de cor atuais (azul, fundo claro) |
| Tema escuro mal feito (contraste, imagens SVG com fundo branco) | Critérios de contraste e revisão das imagens em `criteria-05` |
| Link da Biblioteca levar a página quebrada ou sem login | Publicar o link só depois que `estudos.nathanramorim.com` estiver no ar com o Access |

## 7. Perguntas em aberto (para o usuário)
1. **"Resource AI"**: não achei nada com esse nome. O único design system nos
   seus artifacts é o **Busize Design System**. É esse? Se não for, onde está?
2. **Tipografia**: o DS usa Geist (e Geist Mono). O site usa Montserrat. Trocar
   para Geist ou manter Montserrat? Pela regra de "manter as cores", minha
   leitura é que a fonte pode mudar, mas preciso confirmar.
3. ~~Endereço da Biblioteca~~ **Resolvido:** `estudos.nathanramorim.com`.
   A publicação e o acesso ficam com o repositório `biblioteca-estudo`.
4. **Frase central**: quer propor a sua, ou que eu proponha 2 ou 3 opções
   na feature de conteúdo?

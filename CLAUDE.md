# Facial Scale: guia de marca, layouts e motion para vídeo

Para quem é: o Claude (e o editor que trabalha com ele) que vai montar vídeo e motion graphics da Facial Scale.
Tudo aqui saiu dos arquivos e das páginas no ar em 03/12/2026. Os valores marcados **(do código)** são os que as
páginas usam de fato; os marcados **(sugestão para vídeo)** são tradução minha para a linha do tempo e podem ser
ajustados.

---

## 0. Leia antes de começar

1. **Este kit é só leitura.** Copie o que precisar para o seu projeto de vídeo. Não há site para editar aqui.
2. **Ordem de verdade, quando duas fontes discordarem:**
   1. o design system da marca (`marca/tokens/`, versão 1.3.0);
   2. a página no ar de que o vídeo fala (prints em `paginas/`);
   3. este guia.
3. **Um mundo de cor por peça.** A Scale tem três mundos (escuro roxo, lavanda, champanhe; ver seção 4), um por
   página, por decisão do Ed. Daí a regra para vídeo: uma peça fica num mundo só, sem misturar lavanda e champanhe.
   Se o vídeo precisar mostrar várias páginas, pergunte ao Ed como combinar antes de montar.
4. **Nunca invente número, data, depoimento ou promessa.** Texto na tela só com o que já está nas páginas (seção 6).
   Faltou dado: deixe um marcador visível (`[VALOR A CONFIRMAR]`) e pergunte ao Ed.
5. **Fonte Silka:** licença comercial (atipo foundry, conforme o próprio arquivo). Use só em peças da Facial Scale e
   não repasse os arquivos.

---

## 1. O que é a Facial Scale

Consultoria de aceleração comercial e vendas para clínicas de Harmonização Facial, da Facial Academy. Não ensina
técnica (isso é a Facial Class): transforma técnica em faturamento. Público: profissional de saúde habilitada em HOF,
com clínica própria, boa na técnica e travada no comercial. Tom de CEO e de ROI: trata a profissional como par capaz,
nunca infantiliza.

Rostos da marca nas páginas: **Vinicius Souza (Vini)**, **Dra. Camila Dias** e **Diego Engel**. Cargo e descrição de
cada um: copie da página (`paginas/04-aula-semanal/`), não reescreva.

---

## 2. Mapa do kit

| Pasta | O que tem |
|---|---|
| `marca/logo/` | Logotipo em SVG (vetor) e PNG grande, um arquivo por tipo de fundo |
| `marca/fontes/` | Silka em .otf: Light, Regular, Medium, SemiBold, Bold |
| `marca/paleta/` | Paleta oficial (SVG e PNG 5834×2000) |
| `marca/degrades/` | Degradês da marca em PNG, 1920×1080 e 1080×1920 |
| `marca/tokens/` | Tokens do DS da marca: `facial-scale-design-tokens.json` e o CSS com tema escuro e claro |
| `fotos/recortes/` | Vini e o trio com fundo transparente (WebP com alfa) |
| `fotos/retratos/` | Vinicius, Camila e Diego, 1000×1241, fundo escuro de estúdio (sem transparência) |
| `fundos/` | Degradês desfocados que as páginas usam atrás das seções |
| `prova-social/` | Prints de conversas de alunas, como publicados (só o primeiro nome) |
| `paginas/` | Prints de cada página no ar: computador (1440 de largura, página inteira), celular (390, página inteira, 2x) e primeira tela 1920×1080; `og/` tem a imagem de compartilhamento de cada uma |

---

## 3. Marca

### 3.1 Logotipo

A Facial Scale **é só logotipo**: "facial" em caixa baixa, fino, e "SCALE" em caixa alta, pesado, com degradê. Não
existe símbolo ou ícone isolado da marca.

| Arquivo | Fundo | Cores |
|---|---|---|
| `logo-para-fundo-escuro.svg` / `-3710.png` | escuro (#0C0A12 e afins) | "facial" nude #E8D5CE; "SCALE" degradê roxo #8A5EBA → rosé #CDA29B |
| `logo-para-fundo-claro.svg` | claro (lavanda, champanhe, branco quente) | "facial" roxo; "SCALE" degradê #3E1968 → #8A5EBA → rosé. É o das páginas claras no ar |
| `logo-para-fundo-claro-roxo-medio.svg` / `-3709.png` | claro | versão original do arquivo de identidade, roxo médio #644389 → rosé |

Regras:
- Use sempre o arquivo. **Nunca redigite o logo em Silka**: o "SCALE" é desenho próprio (o E é cortado).
- Não recolorir, não distorcer, não separar "facial" de "SCALE", não pôr contorno nem sombra.
- Respiro mínimo em volta (sugestão para vídeo): a altura do "S" de SCALE em todos os lados.

### 3.2 Cores

Paleta institucional (7 cores) mais o champanhe, que é derivado:

| Nome | Hex | Papel |
|---|---|---|
| Roxo profundo | `#3E1968` | estrutura e botão de ação no claro |
| Roxo claro | `#644389` | apoio, hover |
| Variação | `#8A5EBA` | ponta do degradê do logo, acentos |
| Rosé | `#CDA29B` (`#D6A99F` no escuro) | acento quente principal |
| Nude | `#E8D5CE` | apoio, "facial" do logo no escuro |
| Grafite | `#2B2730` | texto no claro |
| Branco quente | `#FBF6F4` | texto no escuro, fundo do claro |
| Champanhe | `#E1C9AC` | botão de ação **no escuro** (texto do botão `#2A1149`) |

Lei de cor: **o roxo é a estrutura e a ação no claro; o champanhe é a ação no escuro; rosé e nude são acentos
quentes.** Nunca marrom, nunca fundo rosado. Cor de estado (erro, sucesso) nunca usa cor de marca.

Escuro da marca (DS): fundo `#0C0A12`, fundo 2 `#161120`, cartão `#1E1828`, cartão 2 `#282132`, texto `#FBF6F4`,
texto de apoio `#C8B6AF`, fio `rgba(205,162,155,.16)`, sombra roxa `rgba(62,25,104,.40)`.

### 3.3 Degradês

Arquivos prontos em `marca/degrades/` (cada um em 1920×1080 e 1080×1920):

| Arquivo | CSS (do código) | Uso |
|---|---|---|
| `primario-*` | `linear-gradient(120deg,#3E1968,#2A1149)` | botão de ação no claro, fundo de cartão de destaque |
| `cta-escuro-champanhe-*` | `linear-gradient(120deg,#ECDDC6,#DABF9D)` | botão de ação no escuro |
| `espectral-*` | `linear-gradient(110deg,#2A1149,#3E1968 28%,#D6A99F 54%,#E8D5CE 80%,#DDB9AE)` | faixa de marca, abertura |
| `malha-*` | 4 manchas radiais (rosé, nude, roxo, pêssego) sobre `#0C0A12` | fundo de cena no escuro |
| `spot-*` | luz rosé de cima sobre `#0C0A12` | fundo de cena com foco no centro |

`fundos/` traz os degradês desfocados reais das páginas (Diagnóstico em 1280×540, vendas em 2560×1080). Nas páginas
eles entram **esmaecidos** (opacidade por volta de 0,5), nunca em cheio.

Regra: degradê só em **ação** (botão) e em **número grande**. Nunca em texto pequeno nem em rótulo. Nas páginas
claras, a palavra de destaque do título é **cor sólida**, não degradê.

### 3.4 Tipografia

Silka (arquivos em `marca/fontes/`). Reserva, se faltar: Poppins.

| Papel | Peso | Detalhes (do código) |
|---|---|---|
| Título | Medium 500 | entrelinha 1,05 a 1,2; espaço entre letras −2,5% a −3,5%; quebra equilibrada |
| Texto corrido | Light 300 | entrelinha 1,6 |
| Negrito dentro do texto | Medium 500 | |
| Rótulo pequeno em caixa alta (eyebrow) | Medium 500 ou SemiBold 600 | espaço entre letras +16%; cor roxo claro no claro |
| Número grande | Bold 700 | algarismos tabulares |

Destaque no título: **uma** palavra ou expressão por título, na cor de acento do mundo (ex.: "dinheiro na mesa" em
`#7650A8` no Diagnóstico; "faturamento recorrente" em `#965652` na Sala Secreta; "R$ 100 mil por mês" em rosé na Aula
semanal). Na página de vendas a segunda frase do título inteira vai em rosé `#D6A99F`.

Tamanho no vídeo (sugestão para vídeo): título com 6% a 8% da largura do quadro (≈ 64 a 86 px em 1080 de largura);
texto de apoio no mínimo 3,5% (≈ 38 px em 1080), para ler no celular.

### 3.5 Ícones

Linha fina e cantos redondos (o DS da marca usa Phosphor Thin), na cor de acento do mundo, dentro de um quadrado de
canto arredondado com fundo do acento a 14%. Ícone é apoio: nunca vira símbolo da marca.

### 3.6 Fotos

| Arquivo | Transparência | Onde aparece |
|---|---|---|
| `recortes/vini-sala-secreta-com-painel-900.webp` (900×1194) | sim, com o painel champanhe | Sala Secreta, topo da página |
| `recortes/vini-sala-secreta-900.webp` (900×1127) | sim, só a pessoa | imagem de compartilhamento da Sala Secreta |
| `recortes/trio-vini-cami-diego-1200.webp` (1200×1015) | sim | Aula semanal, topo: Vini na frente e maior, Camila e Diego atrás |
| `retratos/vinicius-1000.webp`, `camila-1000.webp`, `diego-1000.webp` (1000×1241) | não (fundo escuro) | Aula semanal, "Quem vai abrir os bastidores" (a página usa as mesmas fotos em 720) |

Regras (decisões aprovadas pelo Ed):
- Recorte **não pode parecer colado**: sai de um painel na cor do mundo ou some com um fade suave só na base. Nunca
  esmaecer nem escurecer rosto.
- No trio, ninguém cobre o rosto de ninguém, e os de trás não ficam escurecidos.
- Em fundo claro, confira o cabelo do recorte ampliado (2x): fundo claro denuncia borda dura.
- Foto dentro de cartão continua com o fundo escuro do estúdio.

### 3.7 Prova social

`prova-social/print-1` a `print-10` e `depoimento-diagnostico-1` a `4`: prints de conversas do grupo de alunas, com
**só o primeiro nome** (sobrenome e telefone desfocados). O `print-10` é novo (pasta do Drive, 03/12/2026) e foi
desfocado para este kit (ainda não está em nenhuma página). A página de vendas mostra os mesmos 9 prints do grupo com um
desfoque mais fraco; nos prints dela que estão em `paginas/07-vendas/`, eles foram trocados pelas versões deste kit.
- Use **só estes arquivos**. Nunca um print cru nem um que mostre sobrenome ou telefone.
- Não corte o print de um jeito que mude o sentido nem edite valores.
- Há uma foto de paciente no `print-1` (com tarja nos olhos): mantenha a tarja.

---

## 4. Os layouts

Capturas da lp.facialscale (4.1 a 4.3): coluna de até 1240 px, margem lateral entre 16 e 56 px, cantos 24 px
(cartão) e 16 px (campo), botão em pílula com 58 px de altura e seta num círculo à direita, logo no canto superior
esquerdo. A página de vendas (4.4) usa cantos de 14 a 18 px e botões a partir de 44 px de altura.

### 4.1 Sessão de Diagnóstico: mundo **lavanda**
`https://lp.facialscale.com.br/` · prints em `paginas/01-diagnostico/`

| Token | Valor |
|---|---|
| Base | `#F8F6FC` |
| Dobra | `#EEE8F7` |
| Dobra funda (fechamento e rodapé) | `#E6DEF3` |
| Cartão | `#FFFFFF` |
| Texto / apoio | `#2A2633` / `#5F586B` |
| Acento (destaques, ícones, números) | `#7650A8` |
| Luz do topo | lavanda `rgb(224,212,244)` |
| Sombra e fio | lavanda escura `rgb(60,42,98)` a 6% a 24% |
| Botão de ação | degradê roxo `#3E1968 → #2A1149`, texto branco |

Seções, na ordem: abertura (título centrado em 3 linhas com estrela de 4 pontas antes da última linha; ficha
"Sessão de Diagnóstico" com 4 itens e o **selo redondo giratório** "30 minutos · gratuita · vagas limitadas") → dor
("Trabalha muito e o dinheiro não sobra?") → Teto da Cadeira (frase grande que acende palavra por palavra) → a sessão
em 3 passos numerados (01, 02, 03) → prova (prints das alunas em duas colunas) → perguntas frequentes → fechamento
(cartão branco com **brilho roxo correndo pelo contorno**).

### 4.2 Sala Secreta: mundo **champanhe**
`https://lp.facialscale.com.br/sala-secreta` · prints em `paginas/02-sala-secreta/`

| Token | Valor |
|---|---|
| Base | `#FBF7F1` |
| Dobra | `#F3EADF` |
| Faixa (barra do topo) | `#ECDFCD` |
| Cartão | `#FFFFFF` |
| Texto / apoio | `#2B2622` / `#6B5A50` |
| Acento rosé-ouro | `#965652` |
| Sombra e fio | caramelo `rgb(98,72,46)` a 6% a 24% |
| Painel do Vini | `#EADAC5 → #DCC4A7` |
| Botão de ação | degradê roxo `#3E1968 → #2A1149`, texto branco |

Barra fina no topo, com cadeado: "SALA SECRETA · SÁBADO, 05/12 · 9h-12h · NO MEET · EXCLUSIVO PARA DONAS DE CLÍNICAS". Topo em duas
colunas: título à esquerda (destaque "faturamento recorrente" em rosé-ouro) com o formulário num cartão branco; Vini à
direita saindo do painel champanhe. Depois: dor (3 cartões) → "O que o Vini vai abrir" (lista 01 a 03) → para quem é →
quem abre (foto do Vini) → prova → "A agenda de janeiro se constrói em dezembro" → "Como vai ser".

Obrigado da Sala Secreta (`paginas/03-sala-secreta-obrigado/`): **escuro da marca**, barra de progresso no topo
(degradê roxo → champanhe), questionário em cartão claro, cartão do grupo do WhatsApp.

### 4.3 Aula semanal (Live): mundo **escuro**
`https://lp.facialscale.com.br/aula-semanal` · prints em `paginas/04-aula-semanal/`

| Token | Valor |
|---|---|
| Fundo / fundo 2 | `#0C0A12` / `#161120` |
| Cartão / cartão 2 | `#1E1828` / `#282132` |
| Texto / apoio | `#FBF6F4` / `#C8B6AF` |
| Rosé / rosé 2 / nude / champanhe | `#CDA29B` / `#D6A99F` / `#E8D5CE` / `#E1C9AC` |
| Botão de ação | degradê champanhe `#ECDDC6 → #DABF9D`, texto `#2A1149` |

Faixa champanhe no topo com a **contagem regressiva** até a próxima aula (dias, horas, minutos, segundos em
quadradinhos roxos). Topo: título à esquerda ("R$ 100 mil por mês" em rosé), formulário em cartão escuro; trio à
direita com brilho roxo atrás. Depois: prova ("A nossa clínica não é um caso isolado", prints num **trilho que corre
de lado**) → arquitetura comercial (4 blocos com ícone: Precificação, Conversão, Recorrência, Gestão) → "Quem vai
abrir os bastidores" (3 retratos) → botão final.

Obrigado (`05-aula-semanal-obrigado/`) e Entrar na aula (`06-aula-semanal-entrar/`): mesmo escuro, layout centrado.

### 4.4 Página de vendas: mundo **escuro com brilho roxo**
`https://www.facialacademy.com.br/facialscale/scale` · prints em `paginas/07-vendas/`

Mesmos tokens do escuro da marca (4.3), com manchas de luz roxa grandes e desfocadas atrás das seções (`fundos/
vendas-*.webp`). Menu no topo com botão champanhe "Agendar conversa". Título "Você domina a técnica. Falta a
arquitetura comercial." com a segunda frase em rosé. Seções: tabela de ações e caixa novo por semana → números →
depoimento → Teto da Cadeira (O que é / Como resolver) → "O que dizem sobre a Scale" (prints) → caminho em 16 semanas
(linha do tempo vertical com barra de progresso champanhe → rosé) → calculadora de retorno → para quem é e para quem
não é → três passos até a conversa → perguntas → "Aqui, a sua execução é levada a sério" → formulário final.

---

## 5. Motion

### 5.1 Princípios

1. **Chega rápido e assenta devagar.** Toda entrada usa curva de saída forte (expo.out). Nada quica, nada passa do
   ponto e volta.
2. **A palavra sai de uma máscara.** Título entra palavra por palavra subindo de dentro de uma janela invisível, não
   aparecendo do nada.
3. **Pouca distância, muita suavidade.** Blocos sobem pouco (36 px numa tela de 1440) e ganham opacidade junto.
4. **Laço só com motivo.** As páginas não têm nada em laço, com duas exceções aprovadas: o selo giratório e o brilho
   do contorno do cartão final.
5. **Troca de cor nunca é corte seco.** Entre seções, a cor passa por uma rampa suave (ver 5.6).

### 5.2 Curvas

As duas colunas do After Effects são conta feita a partir da bézier (influência e velocidade), não testadas no programa:
confira no editor de gráfico antes de aplicar em série.

| Nome | Curva | Onde (do código) | After Effects: 1º quadro-chave (saída) | 2º quadro-chave (entrada) |
|---|---|---|---|---|
| `marca-entrada` (expo.out) | `cubic-bezier(.16,1,.3,1)` | padrão das 3 capturas; título e itens do topo | influência 16%, velocidade 6,25 × média | influência 70%, velocidade 0 |
| `marca-titulo` (power3.out) | `cubic-bezier(.33,1,.68,1)` | palavras dos títulos ao rolar | 33%, 3 × média | 32%, 0 |
| `marca-bloco` (power2.out) | `cubic-bezier(.5,1,.89,1)` | blocos subindo, luz do fundo | 50%, 2 × média | 11%, 0 |
| `vendas-entrada` | `cubic-bezier(.22,1,.36,1)` | página de vendas | 22%, 4,55 × média | 64%, 0 |
| `interface` | `cubic-bezier(.2,.8,.2,1)` | DS: botões e estados (0,15 / 0,2 / 0,4 s) | 20%, 4 × média | 80%, 0 |
| `linear` | sem curva | só laços (selo, brilho) e texto que acende | | |

"Média" = (valor final − valor inicial) ÷ duração, na unidade da propriedade por segundo. Faça posição com dimensões
separadas para a velocidade valer. Em ferramenta de código (Remotion, HyperFrames, GSAP), use a curva direto. As curvas
power e expo do GSAP equivalem às bézier da tabela com pequena diferença, que não aparece no vídeo.

### 5.3 Biblioteca de movimentos

| Movimento | Do código | Versão para vídeo (sugestão para vídeo) |
|---|---|---|
| **Título da abertura** | palavras sobem de dentro da máscara: de 115% da própria altura até 0; 1,15 s cada; 0,045 s entre palavras; `marca-entrada` | igual, a 30 ou 60 qps; a máscara corta exatamente na linha de base (entrelinha 1,2 para não cortar perna de letra) |
| **Itens do topo** (linha de apoio, botão, ficha) | sobem 22 a 24 px com opacidade 0 → 1; 1 a 1,1 s; 0,08 a 0,1 s entre itens; começam 0,35 s depois que o título **começa** a entrar (os dois se sobrepõem); `marca-entrada` | igual; deslocamento ≈ 1,6% da altura do quadro |
| **Título de seção** | palavras sobem da máscara (110% → 0), 0,06 s entre palavras, `marca-titulo`, preso à rolagem | 0,9 s por palavra, 0,06 s entre palavras |
| **Bloco** (cartão, parágrafo, lista) | sobe 36 px com opacidade 0 → 1, `marca-bloco`, preso à rolagem | 0,8 s; cartões em cascata de 0,08 s |
| **Texto que acende** (Teto da Cadeira) | cada palavra vai de opacidade 0,18 a 1, uma depois da outra, `linear` | 0,1 s por palavra, em sincronia com a narração |
| **Selo giratório** | entra de escala 0,6 e −40° até 1 e 0°, 1,2 s, `marca-entrada`; depois o anel gira 540° ao longo da página inteira | entrada igual; giro contínuo lento, cerca de 20° por segundo |
| **Brilho do contorno** (cartão final) | luz roxa (`#644389` a 90% e `#8A5EBA` a 60%) corre pela borda; uma volta a cada 9 s, `linear`, em laço | igual: 9 s por volta. No escuro, troque por champanhe |
| **Luz de fundo** | degradê desfocado vai de 0 a 0,5 de opacidade em 1,8 s (`marca-bloco`) | igual; nunca passar de 0,5 |
| **Prints em duas colunas** | colunas andam em sentidos opostos, ±50 px, com a rolagem | deriva lenta e contínua, ±50 px ao longo da cena |
| **Trilho de prints** (Aula semanal) | a seção para e os prints correm de lado, ≈ 1,4 px por px rolado | pan horizontal constante, `linear` ou `marca-bloco` |
| **Número que conta** (vendas) | de 0 até o valor em 0,9 s, curva cúbica de saída | igual; só números que estão na página |
| **Pergunta que abre** | altura 0 → automática com opacidade, 0,55 s, `marca-entrada`; fecha em 0,45 s | igual |
| **Rolagem suave** | Lenis, lerp 0,085 | gravação de tela: rolagem com aceleração e freio suaves, nunca aos trancos |

### 5.4 Saídas e transições entre cenas (sugestão para vídeo)

- Saída mais curta que a entrada: 0,3 a 0,4 s, só opacidade (ou opacidade e 12 px para cima). Sem curva que acelera
  forte.
- Entre cenas do mesmo mundo, a cor de fundo alterna entre base e dobra (ex.: lavanda `#F8F6FC` ↔ `#EEE8F7`) com
  dissolve de 0,6 a 0,8 s ou uma rampa que varre a tela. Nunca corte seco entre cores diferentes.

### 5.5 Logo

- **Pode:** entrar com opacidade 0 → 1 e subida curta (12 a 16 px) em 0,8 a 1 s, `marca-entrada`; "facial" e "SCALE"
  podem entrar com 0,1 s de diferença; uma passada lenta de brilho no degradê do "SCALE" (1,5 a 2 s, uma vez). Use
  uma única assinatura de entrada em todo o vídeo, de preferência só na abertura e no fim.
- **Nunca:** esticar, girar, quicar, separar as letras, trocar as cores, pôr contorno ou sombra colorida, ou animar o
  logo em toda cena.

### 5.6 Faça e não faça

| Faça | Não faça |
|---|---|
| Palavra subindo da máscara, 0,045 a 0,06 s entre palavras | Letra por letra datilografada, ou título inteiro de uma vez |
| `cubic-bezier(.16,1,.3,1)` em toda entrada | Quique, elástico, passar do ponto |
| Bloco subindo 36 px (na escala da tela de 1440) | Bloco voando de longe, girando ou crescendo do zero |
| Luz de fundo a no máximo 0,5 de opacidade | Degradê em cheio atrás de texto |
| Destaque em cor sólida numa palavra por título | Degradê em texto pequeno, mais de um destaque por título |
| Laço só no selo e no brilho do contorno | Brilhos, partículas e pulsos em laço por toda parte |
| Troca de cor com rampa ou dissolve | Corte seco entre lavanda e dobra, faixa dura |
| Sombra no tom do fundo (caramelo no champanhe, lavanda no lavanda) | Sombra roxa sobre fundo quente |

### 5.7 Acessibilidade no vídeo

- No máximo 3 clarões por segundo; nada de piscar a tela inteira.
- Contraste do texto sobre o fundo: no mínimo 4,5:1. Os acentos das páginas claras foram medidos no código (lavanda
  `#7650A8`: 5,6:1 na base; rosé-ouro `#965652`: 5,2:1 na base) e o botão de ação passa nos dois temas; qualquer outra
  combinação, meça antes. Branco sobre o degradê espectral não passa na ponta clara.
- Toda fala com legenda; estado (certo, errado) sempre com texto, nunca só com cor.

---

## 6. Texto na tela

- pt-BR. **Sem travessão** (o traço longo e o médio): use vírgula, dois-pontos ou ponto. **Sem "&"**: escreva "e".
- Sem hipérbole ("a melhor", "incrível", "revolucionário"), sem frase de aquecimento, sem "desbloqueie", "eleve",
  "transforme", "potencialize".
- Botão diz a ação ("Quero meu diagnóstico", "Participar das aulas semanais"), nunca "Saiba mais".
- **"Consultoria", nunca "mentoria".** Nunca: "fórmula mágica", "fique rico", "aprenda a aplicar com segurança".
- Não comparar tipos de profissional ("quem briga por preço" contra "o estrategista").
- **Sala Secreta (briefing):** não usar "mentoria", "turma", "garantia", "fórmula mágica", "KPI", "funil",
  "alavanca"; não prometer pauta completa, faturamento garantido ou "janeiro lotado".
- Dados fixos das páginas (conferir no print antes de usar): Sala Secreta é **sábado, 05/12/2026, das 9h às 12h, no
  Meet, sem gravação** (depois dessa data a página e o texto podem mudar: confira a página no ar). Aula semanal é **toda terça às 9h, ao vivo e gratuita**. Sessão de Diagnóstico: **30 minutos,
  gratuita**.
- Número na tela só se estiver na página ou no print da aluna, com o mesmo valor.

---

## 7. Formatos (sugestão para vídeo)

| Formato | Tamanho | Mundo mais natural |
|---|---|---|
| Reels e Stories | 1080×1920, 9:16 | qualquer um; use os prints `celular-390` como referência de ritmo |
| Feed | 1080×1350, 4:5 | |
| YouTube, apresentação | 1920×1080, 16:9 | use `primeira-tela-1920x1080` como referência de quadro |

- 30 qps (60 qps se tiver gravação de rolagem de tela).
- No 9:16, deixe livres cerca de 250 px em cima, 400 px embaixo e 60 px nas laterais (interface do Instagram).
- Gravação de tela das páginas: use a página no ar, rolagem suave e janela limpa (sem abas nem barras).

---

## 8. Existe, mas não está no kit

Peça ao Ed se o vídeo precisar:
- arquivos abertos da identidade (logo em .ai e .eps, `FS - Sample.psd`, `fs-apresentacao`);
- decks comerciais (Pitch Deck e Pós Reunião, em InDesign e PDF);
- capa da Hotmart e fundo de reunião (PSD);
- telas do app Facial Scale Pass (ainda não lançado; fora do kit de propósito).

---

## 9. Antes de entregar

- [ ] A peça fica num mundo de cor só (seção 4).
- [ ] Logo de arquivo, no fundo certo, sem deformar; anima no máximo na abertura e no fim.
- [ ] Toda entrada com `cubic-bezier(.16,1,.3,1)` ou as curvas da 5.2; nada quica.
- [ ] Título entra palavra por palavra da máscara; uma palavra de destaque em cor sólida.
- [ ] Texto sem travessão, sem "&", sem palavra proibida (seção 6); todo número confere com a página.
- [ ] Prints só da pasta `prova-social/`, sem sobrenome nem telefone.
- [ ] Recorte de foto sem cara de colado; nenhum rosto escurecido ou coberto.
- [ ] Contraste de texto 4,5:1 ou mais; no máximo 3 clarões por segundo.
- [ ] Assista em tela de celular antes de mandar.

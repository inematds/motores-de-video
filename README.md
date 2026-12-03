# motores-de-video

[![motores-de-video](guia/assets/banner.jpg)](https://inematds.github.io/motores-de-video/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Este repositório é um índice: ele explica, em uma página, cada motor que o INEMA usa para produzir vídeos — explicativos, reels, radares diários, vídeos feitos em código. Serve para quem quer saber qual motor usar, ou estudar um deles. Cada motor tem o que faz, para que tipo de vídeo serve, o formato, se usa avatar, como é acionado, o link do código e até 3 vídeos reais publicados no YouTube. Para ler, não precisa instalar nada.

## 📖 Guia de uso

Página completa (motores em cartões, com os vídeos): **https://inematds.github.io/motores-de-video/guia/**

## Os motores

Exemplos atualizados em 03/12/2026. Os links vêm do histórico de publicações e abrem no YouTube.

### Explicativos com avatar

#### 🎬 explicavideos (explicavideo)

Motor base dos vídeos explicativos: o roteiro vira cenas com ilustrações, capítulos e legenda, e o avatar do Nei fala o texto. Tem um perfil viral, com gancho na abertura e imagens de impacto.

- **Serve para:** Explicar um assunto, uma ferramenta ou um projeto do INEMA, do vídeo longo ao corte curto.
- **Formato:** 16:9 e 9:16
- **Avatar:** Sim — avatar e voz do Nei pelo estúdio HeyGen (há versão sem avatar, com voz local)
- **Como é acionado:** Terminal (sessão com o agente) ou bot: /explicavideo <assunto> no inemaccbot
- **Repositório:** [github.com/inematds/explicavideos](https://github.com/inematds/explicavideos)
- **Exemplos publicados:**
  - [Pessoas com QI zero estão viciadas no ChatGPT](https://www.youtube.com/watch?v=813p2HqpMP4) — INEMA FTD, 24/11/2026, 16:9
  - [Promessa de IA pode queimar sua credibilidade: use a escada das quatro assinaturas](https://www.youtube.com/watch?v=6lvVLvCngJg) — INEMA Futuros, 23/11/2026, 16:9
  - [Eu perguntei 'qual a situação' 68 vezes para a IA: o que você repete e não vê #shorts](https://www.youtube.com/watch?v=cEHKKEnX4GU) — INEMA LOOPY, 15/11/2026, 9:16

#### 🔁 refazvideo

Passo a passo para um agente de IA refazer um vídeo de referência como explicativo próprio, em português: baixa, transcreve, escreve um roteiro novo, mostra uma prévia e só gera o avatar depois do "pode fazer".

- **Serve para:** Explicar em português um assunto que apareceu num bom vídeo, sem gravar a si mesmo.
- **Formato:** 16:9 e 9:16
- **Avatar:** Sim — avatar e voz do Nei (HeyGen); renderiza no explicavideos
- **Como é acionado:** Terminal (sessão com o agente), com prévia e OK antes do avatar
- **Repositório:** [github.com/inematds/refazvideo](https://github.com/inematds/refazvideo)
- **Exemplos publicados:**
  - [Criando Jogos com os 4 Modelos do Claude](https://www.youtube.com/watch?v=EiHjb-KYimI) — INEMA TDS, 23/11/2026, 9:16
  - [Você pode recuperar sua empresa no ChatGPT (fiz com a minha)](https://www.youtube.com/watch?v=b76_IUEDREU) — lives12, 22/11/2026, 16:9
  - [A IA travou no limite? Veja quando uma rota reserva resolve](https://www.youtube.com/watch?v=R_Mf8iMYAQk) — INEMA FTD, 19/11/2026, 16:9

#### 🗺️ r7exp

Explicativo visual que ensina opções: um gráfico que funciona como mapa, a mesma pessoa atravessando cada cenário, painéis que entram na palavra falada e, no fim, o que você pode fazer.

- **Serve para:** Temas com caminhos ou cenários ("qual futuro", "qual escolha"), em que cada opção precisa ser explicada.
- **Formato:** 16:9 completo + um reel 9:16 por opção
- **Avatar:** Sim — avatar do Nei (meia tela no começo, depois no canto)
- **Como é acionado:** Terminal (sessão com o agente); motor ainda em protótipo
- **Repositório:** [github.com/inematds/r7exp](https://github.com/inematds/r7exp)
- **Exemplos publicados:**
  - [A agulha de 1917 que a IA resolveu #shorts](https://www.youtube.com/watch?v=4n5asoQAVfA) — INEMA Futuros, 12/11/2026, 9:16
  - [A IA resolveu 100 anos de ciência? As 3 descobertas explicadas no mapa](https://www.youtube.com/watch?v=PJIsN8MMHVE) — INEMA Futuros, 29/10/2026, 16:9
  - [PHP2Shell: seu site está exposto? Veja como se proteger](https://www.youtube.com/watch?v=YkqpuErgrqE) — INEMA TDS, 23/10/2026, 16:9

#### 🌎 Tradução de vídeo EN/ES

Leva um vídeo pronto para inglês e espanhol no mesmo formato do português: roteiro e deixas traduzidos pelo tradutor central, avatar e voz do Nei no idioma novo, montagem no explicavideos. Em espanhol, cada vídeo entra numa fila que publica aos poucos no canal Inema Espanhol.

- **Serve para:** Versões EN/ES de explicativos, reels e aulas.
- **Formato:** 16:9 e 9:16 (igual ao original)
- **Avatar:** Sim — avatar e voz do Nei no idioma
- **Como é acionado:** Terminal (sessão) + fila-espanhol com timer (1 vídeo a cada 2 h, até 8 por dia)
- **Repositório:** [github.com/inematds/explicavideos](https://github.com/inematds/explicavideos) · fila-espanhol: repositório privado
- **Exemplos publicados:**
  - [REA: tu agente de IA sin trabas para adaptar programas en tu computadora](https://www.youtube.com/watch?v=S1uTys1xGnc) — Inema Espanhol, 17/10/2026, 16:9
  - [IA Cultivada: por qué tu IA repite errores y cómo hacer que mejore](https://www.youtube.com/watch?v=hzuNcPqHOEI) — Inema Espanhol, 14/10/2026, 16:9
  - [Codex + Claude: uno planifica, el otro critica #Shorts](https://www.youtube.com/watch?v=L3-LqTC_qeI) — Inema Espanhol, 14/10/2026, 9:16

### Reels virais 9:16

#### ⚡ r7ex

Linha de produção de reels com roteiro de 7 etapas de gatilho, do gancho com número ao pedido de comentário, e acabamento de telejornal: título desenhado na abertura, painéis no tempo da fala, contador e legenda que acende com a voz.

- **Serve para:** Reel viral de 40 a 50 segundos a partir de uma tese ou opinião forte.
- **Formato:** 9:16
- **Avatar:** Sim — Nei em meia tela no gancho, depois no canto (HeyGen)
- **Como é acionado:** Terminal (/r7ex) ou bot: /r7ex <tema> no inemaccbot; publicação por fila com timer
- **Repositório:** [github.com/inematds/r7ex](https://github.com/inematds/r7ex)
- **Exemplos publicados:**
  - [Enxame de agentes pode quebrar sua empresa: a ideia é genial, a conta não #shorts](https://www.youtube.com/watch?v=AR2vGZMOe9k) — INEMA Tec, 17/11/2026, 9:16
  - [Essa placa de R$ 256 vira um robô que conversa (e não paga API) #shorts](https://www.youtube.com/watch?v=ckhcNbClXNs) — INEMA Robot, 15/11/2026, 9:16
  - [Minha IA anotou 199 erros e aprendeu com eles #shorts](https://www.youtube.com/watch?v=Y7VrT6ljwlM) — INEMA FTD, 12/11/2026, 9:16

#### 🧩 rtex

Reel de "N peças": um tema por vídeo, gancho forte no quadro de abertura, os passos do método e, no fim, uma pergunta de opinião para o público responder. Validador, crítico automático e QA conferem o formato antes de publicar.

- **Serve para:** Reel de método ou lista ("as 3 peças de…") que puxa comentário.
- **Formato:** 9:16 (60–90 s)
- **Avatar:** Sim — avatar do Nei pelo estúdio HeyGen
- **Como é acionado:** Terminal ou bot: /rtex <tema> no inemaccbot; fila com timer
- **Repositório:** [github.com/inematds/rtex](https://github.com/inematds/rtex)
- **Exemplos publicados:**
  - [VIGIA: seu agente não precisa esperar render (sem créditos) #shorts](https://www.youtube.com/watch?v=fAbHaCgTj74) — INEMA Tec, 26/11/2026, 9:16
  - [VIGIA: sua IA não precisa esperar (rode sem créditos) #shorts](https://www.youtube.com/watch?v=sRoQb5OZWBw) — INEMA FTD, 26/11/2026, 9:16
  - [Pare de escolher IA pelo placar: o GPT-6.2 Astra esconde o erro em dobro #shorts](https://www.youtube.com/watch?v=FuH4TTFisDk) — INEMA TDS, 18/11/2026, 9:16

#### 🖌️ rtexjp

Monta reels ilustrados em azul-marinho a partir de um roteiro.json: gera a voz no próprio computador, desenha cada cena, mistura a trilha e confere sozinho o formato. Sem gravar e sem serviço de avatar pago.

- **Serve para:** Reel no padrão rtex quando não há avatar gravado: tudo ilustrado.
- **Formato:** 9:16
- **Avatar:** Personagem ilustrado do Nei (sem HeyGen), voz local
- **Como é acionado:** Terminal ou bot: /rtexjp <tema> no inemaccbot
- **Repositório:** [github.com/inematds/rtexjp](https://github.com/inematds/rtexjp)
- **Exemplos publicados:**
  - [Você paga 200 dólares. A IA custa até 5 mil. #shorts](https://www.youtube.com/watch?v=UKqxVXTDVfI) — INEMA TDS, 05/11/2026, 9:16
  - [E se a China fechar a torneira da IA grátis? #shorts](https://www.youtube.com/watch?v=78O5l2Coiv4) — INEMA TDS, 05/11/2026, 9:16
- Por enquanto, só 2 exemplos encontrados no histórico.

#### 7️⃣ reel7etapas (antecessor do r7ex)

O primeiro modelo de reel em 7 etapas de gatilho (gancho, desejo, medo, facilidade, descoberta, benefício, comentário), com uma imagem por etapa e montagem em Python. Desde 18/10/2026 o padrão é o r7ex; o repositório guarda o motor antigo e o histórico.

- **Serve para:** Referência do roteiro de 7 etapas; reels novos saem pelo r7ex.
- **Formato:** 9:16
- **Avatar:** Sim — avatar do Nei (HeyGen)
- **Como é acionado:** Terminal (/reel7etapas) — substituído pelo r7ex
- **Repositório:** [github.com/inematds/reel7etapas](https://github.com/inematds/reel7etapas)
- **Exemplos publicados:**
  - [Vem aí demissão em massa de gerentes? A IA vai cobrar preparo #shorts](https://www.youtube.com/watch?v=xpDV5qQe5oE) — INEMA FTD, 18/10/2026, 9:16
- Motor antigo: o exemplo mostra o padrão anterior, que levou ao r7ex. Para ver o formato atual, veja os exemplos do r7ex.

### Radares diários automáticos

#### 💰 finviral

Assiste por transcrição aos vídeos dos maiores influenciadores de finanças, separa números, fatos e polêmicas e monta um vídeo com números grandes animados, a fonte de cada dado na tela e o Nei comentando. Sem recomendação de investimento.

- **Serve para:** Resumo diário do que se falou de finanças; no fim de semana, "A semana explicada".
- **Formato:** 9:16 diário + 16:9 longo no fim de semana
- **Avatar:** Sim — Nei comentando (HeyGen)
- **Como é acionado:** Timer: segunda a sexta 02:00, balanço no sábado
- **Repositório:** [github.com/inematds/finviral](https://github.com/inematds/finviral)
- **Exemplos publicados:**
  - [Lucro do BB −66,5% e dólar a R$ 5,60: o que esperar da semana](https://www.youtube.com/watch?v=-Xa6-UV8AiQ) — INEMA TIA, 15/11/2026, 16:9
  - [Lucro do Banco do Brasil cai 66,5%: o que os 10 maiores esperam agora](https://www.youtube.com/watch?v=VxAnd23wsns) — INEMA TIA, 15/11/2026, 16:9
  - [Banco do Brasil perde 2/3 do lucro: o que dizem os 10 maiores](https://www.youtube.com/watch?v=24mXNmadvXk) — INEMA TIA, 13/11/2026, 16:9

#### 🩺 saudeviral

O mesmo radar para médicos, nutricionistas e psicólogos de maior audiência: tudo relatado e atribuído, e o que não tem consenso na medicina sai com o carimbo "SEM CONSENSO". Não substitui consulta médica.

- **Serve para:** Resumo diário do que os influenciadores de saúde disseram.
- **Formato:** 9:16 diário + 16:9 longo no fim de semana
- **Avatar:** Sim — Nei comentando (HeyGen)
- **Como é acionado:** Timer: segunda a sexta 05:00, balanço no sábado
- **Repositório:** [github.com/inematds/saudeviral](https://github.com/inematds/saudeviral)
- **Exemplos publicados:**
  - [Poluição em SP: Drauzio cita índice acima de 6 vezes a referência](https://www.youtube.com/watch?v=F6gl8FmVRcU) — INEMA TIA, 17/11/2026, 16:9
  - [1ª geração com QI menor? Telas, ansiedade, café e autismo explicados](https://www.youtube.com/watch?v=05DFvs06g9A) — INEMA TIA, 15/11/2026, 16:9
  - [76% dos anúncios enganosos e o médico que não existe | Radar Saúde](https://www.youtube.com/watch?v=NojzzNcnjwQ) — INEMA TIA, 14/11/2026, 16:9

#### ⚖️ advviral

Radar do que os maiores advogados do YouTube disseram sobre direitos: consumidor, previdência, trabalho, dívidas, imóvel, família e golpes. Nada vira conselho para o seu caso, e proposta de lei é chamada de proposta.

- **Serve para:** Resumo diário de direitos, em linguagem simples.
- **Formato:** 9:16 diário + 16:9 longo no fim de semana
- **Avatar:** Sim — Nei comentando (HeyGen)
- **Como é acionado:** Timer: segunda a sexta 08:00, balanço no sábado
- **Repositório:** [github.com/inematds/advviral](https://github.com/inematds/advviral)
- **Exemplos publicados:**
  - [82% com dívidas não significa atraso: o radar dos advogados](https://www.youtube.com/watch?v=RMTTv7vWu3M) — INEMA TIA, 17/11/2026, 16:9
  - [7 sinais de todo golpe, PIX e folga da 6x1 | A semana explicada](https://www.youtube.com/watch?v=4e1HEymk8gI) — INEMA TIA, 15/11/2026, 16:9
  - [Golpista agora espera semanas: os 7 sinais e as regras novas da semana](https://www.youtube.com/watch?v=o-WFTggXQuk) — INEMA TIA, 15/11/2026, 16:9

#### ⚽ futviral

Resumo do que os 10 maiores canais de futebol disseram: Brasileirão, futebol europeu, mercado da bola e negócios, com carimbos (RUMOR, NEGOCIANDO, FECHADO, POLÊMICA). Rumor é tratado como rumor e aposta não entra.

- **Serve para:** Radar diário de futebol.
- **Formato:** 9:16 diário + 16:9 longo no fim de semana
- **Avatar:** Sim — Nei comentando (HeyGen)
- **Como é acionado:** Timer: gera às 9h, publica ao meio-dia
- **Repositório:** [github.com/inematds/futviral](https://github.com/inematds/futviral)
- **Exemplos publicados:**
  - [Corinthians: 50% de risco; Ronaldinho volta e Real reage](https://www.youtube.com/watch?v=tw6__o7UWjI) — Inema Club24, 17/11/2026, 9:16
  - [R$ 131 milhões urgentes no Corinthians: o alerta de Nicola](https://www.youtube.com/watch?v=z7HUrDgc8y0) — Inema Club24, 16/11/2026, 9:16
  - [Flamengo a 2 vitórias do título no Allianz? A semana explicada](https://www.youtube.com/watch?v=aVWqhfVehwA) — Inema Club24, 08/11/2026, 16:9

#### 🧾 contaviral

Resumo do que os 10 maiores canais de contabilidade e tributos disseram: leis e portarias, Reforma Tributária, MEI e Simples, imposto de renda e obrigações fiscais, com carimbos (MUDOU A REGRA, PROPOSTA, PRAZO, ALERTA).

- **Serve para:** Radar diário contábil e tributário.
- **Formato:** 9:16 diário + 16:9 longo no fim de semana
- **Avatar:** Sim — Nei comentando (HeyGen)
- **Como é acionado:** Timer: gera às 10h, publica às 13h
- **Repositório:** [github.com/inematds/contaviral](https://github.com/inematds/contaviral)
- **Exemplos publicados:**
  - [CBS de 11,3%: quem é do Simples escapa? Não é bem assim](https://www.youtube.com/watch?v=3PNcZ7qC_Ug) — INEMA TIA, 10/11/2026, 16:9
  - [Perdão do MEI: quem parcelou pode parar? E o Seletivo só em fevereiro](https://www.youtube.com/watch?v=0EG5d9CgNLo) — INEMA TIA, 09/11/2026, 16:9
  - [CBS a 11,34%? A alíquota que assustou e o que mais mudou na semana](https://www.youtube.com/watch?v=noBpqjKgdNQ) — INEMA TIA, 08/11/2026, 16:9

### Outras linhas e séries

#### 🌪️ eventosextremospub (clima)

Transforma alertas de tempo severo num vídeo de "sala de crise": baixa dados públicos (alertas do INMET por município, satélite GOES-19, previsão do Open-Meteo), anima tudo num mapa 3D do Sul do Brasil e mostra a fonte de cada número.

- **Serve para:** Clima do dia, previsão e alertas da semana.
- **Formato:** 9:16
- **Avatar:** Sim — Nei pelo estúdio HeyGen
- **Como é acionado:** Timers ao longo do dia (Clima 24 h, Previsão do Dia, Clima do DIA, alertas)
- **Repositório:** [github.com/inematds/eventosextremospub](https://github.com/inematds/eventosextremospub)
- **Exemplos publicados:**
  - [Até 84,6 km/h previstos em Florianópolis quarta 25 · Alerta da semana 18/11 #Shorts](https://www.youtube.com/watch?v=5g49B4ELzq0) — Eventos Extremos INEMA, 18/11/2026, 9:16
  - [Clima do dia: chuva forte e risco de granizo no Sul | 18/11 #Shorts](https://www.youtube.com/watch?v=1da8GN7kCf4) — Eventos Extremos INEMA, 18/11/2026, 9:16
  - [Até 300 mm no oeste do Paraná até 26/11 · Previsão do Dia 18/11 #Shorts](https://www.youtube.com/watch?v=6vSXO3AN_X0) — Eventos Extremos INEMA, 18/11/2026, 9:16

#### 👀 Vigia de canal

Todo dia olha um canal de referência; se houver vídeo novo, faz um explicavideo inspirado no conteúdo, na voz do Nei, e publica direto. Sem vídeo novo, não faz nada, e nunca repete um vídeo.

- **Serve para:** Explicativos automáticos, sem ninguém pedir, quando sai conteúdo novo na referência.
- **Formato:** 16:9 + 9:16 (menos de 2 min)
- **Avatar:** Sim — avatar e voz do Nei
- **Como é acionado:** Timer diário às 14h
- **Repositório:** repositório privado
- **Exemplos publicados:**
  - [Se a sua IA parar amanhã, você para junto: o chefe da Nvidia saiu de repente #shorts](https://www.youtube.com/watch?v=y4c55g72Avo) — INEMA LOOPY, 13/11/2026, 9:16
  - [O chefe da Nvidia saiu: se o seu trabalho depende de uma IA só, você corre o mesmo risco](https://www.youtube.com/watch?v=564ooqUFe_k) — INEMA LOOPY, 13/11/2026, 16:9
  - [Sua IA entrega página com cara de coisa barata? Não é dinheiro, é o jeito de pedir](https://www.youtube.com/watch?v=_lB0nRoOCmA) — INEMA LOOPY, 12/11/2026, 16:9

#### 🏙️ historia-timelapse

Timelapse 3D da história de uma cidade: relevo real, prédios do OpenStreetMap nascendo no ano em que o bairro foi ocupado, contador de população do IBGE e cartões com número, explicação e fonte.

- **Serve para:** História de cidades em vídeo; sai em fases (só música, narrada, com avatar).
- **Formato:** 16:9
- **Avatar:** Opcional — fase 3 com avatar do Nei
- **Como é acionado:** Terminal (skill historia-timelapse); fila de publicação
- **Repositório:** [github.com/inematds/historia-timelapse](https://github.com/inematds/historia-timelapse)
- **Exemplos publicados:**
  - [Porto Alegre de 1772 a 2024: 252 anos em um timelapse 3D com luz realista](https://www.youtube.com/watch?v=WzPVdaal1OY) — Aventuras INEMA, 24/10/2026, 16:9
  - [O centro de Itaguaí em 3D: da Matriz de 1729 à cidade do futuro](https://www.youtube.com/watch?v=dalR1xWPFlE) — Aventuras INEMA, 23/10/2026, 16:9
  - [Rio de Janeiro de 1500 a 2024: 524 anos de história em timelapse 3D](https://www.youtube.com/watch?v=Ij4KsTN_SB0) — Aventuras INEMA, 23/10/2026, 16:9

#### 🏔️ aventurasinemavideo (Memórias de Aventura)

Transforma matérias reais do acervo do INEMA Aventura (2001 a 2012), com o relato e as fotos dos próprios aventureiros, em filmes narrados de 1 a 3 minutos: fotos restauradas com movimento e narração na voz do Nei.

- **Serve para:** A série Memórias de Aventura.
- **Formato:** 16:9
- **Avatar:** Não — fotos do acervo + narração
- **Como é acionado:** Terminal / lote, com publicação no canal Aventuras INEMA
- **Repositório:** [github.com/inematds/aventurasinemavideo](https://github.com/inematds/aventurasinemavideo)
- **Exemplos publicados:**
  - [De jipe, ninguém fica para trás | Memórias de Aventura #216](https://www.youtube.com/watch?v=4F3b26cdOoY) — Aventuras INEMA, 18/11/2026, 16:9
  - [8.500 km em família pelos Andes e pelo Dakar 2009 | Memórias de Aventura #215](https://www.youtube.com/watch?v=uEm8cUZ19r0) — Aventuras INEMA, 18/11/2026, 16:9
  - [Rumo ao Atacama: moto sem bomba e amigos na estrada | Memórias de Aventura #214](https://www.youtube.com/watch?v=RPIzyb7dkyw) — Aventuras INEMA, 18/11/2026, 16:9

#### 🔥 gitbombando

Todo dia faz o reel "Bombando no GitHub": os 10 projetos que mais ganharam estrelas, em contagem regressiva, com cartão, foto do dono, o que faz em português simples e o número de estrelas. Também gera dois carrosséis.

- **Serve para:** Novidades do GitHub Trending em 1 minuto.
- **Formato:** 9:16
- **Avatar:** Sim — avatar do Nei (HeyGen)
- **Como é acionado:** Timer: gera às 9h, publica às 11h
- **Repositório:** [github.com/inematds/gitbombando](https://github.com/inematds/gitbombando)
- **Exemplos publicados:**
  - [O Google perdeu o topo do GitHub: Univer dispara com +1.878 estrelas em um dia #Shorts](https://www.youtube.com/watch?v=2sGVu3XLxis) — INEMA Tec, 16/11/2026, 9:16
  - [13.660 estrelas em 7 dias: a Meta abriu o kit de 13 mil apps e lidera o GitHub #Shorts](https://www.youtube.com/watch?v=ppmMYIpofAQ) — INEMA Tec, 15/11/2026, 9:16
  - [Google dispara no GitHub: +1.875 estrelas em um dia e OpenAI no pódio #Shorts](https://www.youtube.com/watch?v=AaNCUHd_jsE) — INEMA Tec, 15/11/2026, 9:16

### Vídeo feito em código (sem câmera)

#### 💻 video-codigo

Skill para o Claude Code e o Codex em que cada quadro é escrito em código (HTML, Canvas ou SVG) e vira MP4. A voz, quando há, é gerada no computador e cada imagem entra no instante da palavra.

- **Serve para:** Lançamento, anúncio, explicativo ou filme de produto sem câmera e sem editor.
- **Formato:** 16:9 e 9:16 do mesmo projeto
- **Avatar:** Não (rosto opcional, até meia tela)
- **Como é acionado:** Terminal (skill no Claude Code ou Codex)
- **Repositório:** [github.com/inematds/video-codigo](https://github.com/inematds/video-codigo)
- **Exemplos publicados:**
  - [Lead que espera esfria: do WhatsApp à venda em 1 minuto, feito com código #Shorts](https://www.youtube.com/watch?v=4ILX66Hddtk) — INEMA FTD, 06/11/2026, 9:16
  - [Do WhatsApp à venda: filme de produto feito 100% com código](https://www.youtube.com/watch?v=tWv1mEIK62c) — INEMA FTD, 06/11/2026, 16:9
- Por enquanto, só 2 exemplos encontrados no histórico.

#### 🪐 reel-ciencia-3d

Kit com skill para o Claude Code que transforma uma pergunta "E se…?" num reel de ciência de cerca de 60 segundos, feito só com código (HyperFrames e Three.js), com a fonte de cada número e voz local.

- **Serve para:** Divulgação científica em vídeo curto, sem errar número.
- **Formato:** 9:16 (~60 s)
- **Avatar:** Não
- **Como é acionado:** Terminal (skill no Claude Code)
- **Repositório:** [github.com/inematds/reel-ciencia-3d](https://github.com/inematds/reel-ciencia-3d)
- **Exemplos publicados:**
  - [E se o Sol sumisse agora? Animação 3D feita só com código](https://www.youtube.com/watch?v=FDtJim4xHjY) — INEMA FTD, 06/11/2026, 9:16
  - [E se a Lua sumisse? Animação 3D feita só com código](https://www.youtube.com/watch?v=nUsGrdZ-8MY) — INEMA FTD, 06/11/2026, 9:16
  - [E se a Terra não tivesse inclinação? Animação 3D feita só com código](https://www.youtube.com/watch?v=BmSeV6r0FdQ) — INEMA FTD, 06/11/2026, 9:16

#### 🧩 como-funciona-3d

Transforma um roteiro em filme 3D de desenho animado que desmonta um objeto e mostra o que tem dentro. As peças são montadas por código e cada uma entra na tela quando a narração diz o nome dela, sem gerador de vídeo com IA.

- **Serve para:** Explicar como uma coisa funciona por dentro: um drone, uma lanterna, o seu produto.
- **Formato:** 9:16
- **Avatar:** Não
- **Como é acionado:** Terminal (pedido pronto para colar no Claude Code ou Codex)
- **Repositório:** [github.com/inematds/como-funciona-3d](https://github.com/inematds/como-funciona-3d)
- Ainda sem vídeo publicado no YouTube por este motor; o filme completo do drone (2 min 3 s) está no guia do projeto.

#### 🧸 turma-3d

Transforma uma frase de história num curta 3D vertical de uns 30 segundos com a mesma turma de bonecos de brinquedo em todo episódio. Os bonecos, os cômodos e os gráficos (selo DIA N, balão de mensagem, legenda) são montados por código, e cada cena entra quando a narração diz a palavra, sem gerador de vídeo com IA.

- **Serve para:** Série de histórias curtas com personagens fixos: um hábito que muda num dia, uma regra da escola, o mascote da sua marca.
- **Formato:** 9:16
- **Avatar:** Não
- **Como é acionado:** Terminal (pedido pronto para colar no Claude Code ou Codex)
- **Repositório:** [github.com/inematds/turma-3d](https://github.com/inematds/turma-3d)
- O episódio de exemplo (O café da manhã, 33 s) está no guia do projeto e sai como Short no lives3.

#### 🎙️ video-sem-rosto

Kit que ensina o Claude Code a fazer explicativos na horizontal sem gravar nada: voz clonada gerada no computador, a página real do site, imagens 3D e legenda sincronizada.

- **Serve para:** Explicar uma ferramenta, um repositório ou uma novidade sem aparecer.
- **Formato:** 16:9
- **Avatar:** Não
- **Como é acionado:** Terminal (skill no Claude Code)
- **Repositório:** [github.com/inematds/video-sem-rosto](https://github.com/inematds/video-sem-rosto)
- Ainda sem vídeo publicado no YouTube por este motor; os vídeos de demonstração estão no guia do projeto.

#### 🎓 videos-cursos-inema

Motor que transforma um curso INEMA (site estático) numa série de vídeos narrados e animados, em três partes selecionáveis: landing, um vídeo por trilha e uma aula completa por módulo.

- **Serve para:** Vídeos de divulgação e aulas de um curso.
- **Formato:** 16:9 (e 9:16 com --vertical)
- **Avatar:** Não — narração com voz clonada local
- **Como é acionado:** Terminal (skill videos-cursos-inema)
- **Repositório:** [github.com/inematds/videos-cursos-inema](https://github.com/inematds/videos-cursos-inema)
- Nenhum vídeo deste motor aparece no histórico de publicações; o guia do projeto mostra o exemplo do curso FEP.

### Apoio

#### 🔊 inemavox

Suíte de voz com IA local que todos os motores usam por baixo: baixa vídeos, transcreve, gera voz (TTS), dubla e corta, com os modelos rodando na placa de vídeo, sem custo de API.

- **Serve para:** Voz, transcrição, download e música/efeitos para os outros motores.
- **Como é acionado:** Terminal (scripts) ou API local
- **Repositório:** [github.com/inematds/inemavox](https://github.com/inematds/inemavox)
- Motor de apoio: não publica vídeo próprio.

## O processo, do início ao fim

🧠 = sessão com o Nei · ⚙️ = script (sem gastar tokens) · 🤖 = `claude -p`

1. 🧠 Motor novo ou mudança de texto: editar `catalogo.json` (texto em PT, regra que identifica os vídeos, `excluir`/`fixar`).
2. ⚙️ `python3 traduzir.py` — traduz para EN/ES só as chaves novas, pelo tradutor central `inema-traduz`, e grava `i18n/en.json` e `i18n/es.json`.
3. ⚙️ `python3 atualizar-exemplos.py` — lê o histórico do yt-pubx (`~/.local/share/yt-pubx/historico.jsonl`) e, se existir, o registro de produções (separa explicavideo de refazvideo); escolhe até 3 vídeos públicos, recentes e variados por motor e grava `motores.json`.
4. ⚙️ O mesmo comando roda `python3 gerar.py`, que regrava `README.md`, `README.en.md`, `README.es.md` e `guia/index.html`, `guia/en/`, `guia/es/` a partir do `motores.json`.
5. 🧠 Conferir a página e o README; `git push`. O GitHub Pages (Actions) publica a partir da branch `main`.

Fora da máquina que publica os vídeos não existe o histórico do yt-pubx: o script avisa, mantém os exemplos que já estão no `motores.json` e só aplica os textos novos. Os exemplos não são reconferidos no YouTube: o script só lê arquivos locais. Vídeo reprovado ou trocado entra em `excluir` no `catalogo.json`.

## Arquivos

| | |
|---|---|
| `catalogo.json` | fonte editada à mão: textos dos motores, canais, regras de identificação |
| `motores.json` | dados do índice gerados pelo script (motores + exemplos) |
| `atualizar-exemplos.py` | relê o histórico e regrava o motores.json |
| `gerar.py` | gera os READMEs e o guia a partir do motores.json |
| `traduzir.py` | traduz os textos novos para EN/ES (inema-traduz) |
| `i18n/` | textos da página e dos motores em PT, EN e ES |

## Licença

MIT. Projeto do [INEMA.CLUB](https://inema.club).

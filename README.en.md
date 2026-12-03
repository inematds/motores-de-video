# motores-de-video

[![motores-de-video](guia/assets/banner-en.jpg)](https://inematds.github.io/motores-de-video/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This repository is an index. It explains, on one page, each engine INEMA uses to make videos: explainers, reels, daily radar updates, and videos made with code. Use it to find the right engine or learn about one. Each engine entry explains what it does, what kind of video it is for, its format, whether it uses an avatar, how it is triggered, links to its code, and up to 3 real videos published on YouTube. You don’t need to install anything to read it.

## 📖 User guide

Full page (engines in cards, with videos): **https://inematds.github.io/motores-de-video/guia/en/**

## The engines

Examples updated on 2026-12-03. Links come from the publication history and open on YouTube.

### Explainers with an avatar

#### 🎬 explicavideos (explicavideo)

The base engine for explainer videos: the script becomes scenes with illustrations, chapters, and captions, while Nei's avatar speaks the text. It has a viral profile, with a strong opening hook and striking images.

- **Best for:** Explain a topic, tool, or INEMA project, from a long video to a short clip.
- **Format:** 16:9 and 9:16
- **Avatar:** Yes — Nei's avatar and voice from the HeyGen studio (there is also a version without an avatar, using a local voice)
- **How it is triggered:** Terminal (agent session) or bot: /explicavideo <assunto> in inemaccbot
- **Repository:** [github.com/inematds/explicavideos](https://github.com/inematds/explicavideos)
- **Published examples:**
  - [Pessoas com QI zero estão viciadas no ChatGPT](https://www.youtube.com/watch?v=813p2HqpMP4) — INEMA FTD, 2026-11-24, 16:9
  - [Promessa de IA pode queimar sua credibilidade: use a escada das quatro assinaturas](https://www.youtube.com/watch?v=6lvVLvCngJg) — INEMA Futuros, 2026-11-23, 16:9
  - [Eu perguntei 'qual a situação' 68 vezes para a IA: o que você repete e não vê #shorts](https://www.youtube.com/watch?v=cEHKKEnX4GU) — INEMA LOOPY, 2026-11-15, 9:16

#### 🔁 refazvideo

A step-by-step process for an AI agent to remake a reference video as its own explainer in Portuguese: it downloads and transcribes the video, writes a new script, shows a preview, and only generates the avatar after you say "go ahead".

- **Best for:** Explain a topic from a good video in Portuguese, without filming yourself.
- **Format:** 16:9 and 9:16
- **Avatar:** Yes — Nei's avatar and voice (HeyGen); rendered with explicavideos
- **How it is triggered:** Terminal (agent session), with a preview and approval before generating the avatar
- **Repository:** [github.com/inematds/refazvideo](https://github.com/inematds/refazvideo)
- **Published examples:**
  - [Criando Jogos com os 4 Modelos do Claude](https://www.youtube.com/watch?v=EiHjb-KYimI) — INEMA TDS, 2026-11-23, 9:16
  - [Você pode recuperar sua empresa no ChatGPT (fiz com a minha)](https://www.youtube.com/watch?v=b76_IUEDREU) — lives12, 2026-11-22, 16:9
  - [A IA travou no limite? Veja quando uma rota reserva resolve](https://www.youtube.com/watch?v=R_Mf8iMYAQk) — INEMA FTD, 2026-11-19, 16:9

#### 🗺️ r7exp

A visual explainer that teaches options: a chart that works like a map, the same person moving through each scenario, panels that appear in time with the spoken words, and, at the end, what you can do.

- **Best for:** Topics with different paths or scenarios ("which future", "which choice"), where each option needs an explanation.
- **Format:** Full 16:9 video + one 9:16 reel per option
- **Avatar:** Yes — Nei's avatar (half-screen at the start, then in the corner)
- **How it is triggered:** Terminal (agent session); engine still in prototype
- **Repository:** [github.com/inematds/r7exp](https://github.com/inematds/r7exp)
- **Published examples:**
  - [A agulha de 1917 que a IA resolveu #shorts](https://www.youtube.com/watch?v=4n5asoQAVfA) — INEMA Futuros, 2026-11-12, 9:16
  - [A IA resolveu 100 anos de ciência? As 3 descobertas explicadas no mapa](https://www.youtube.com/watch?v=PJIsN8MMHVE) — INEMA Futuros, 2026-10-29, 16:9
  - [PHP2Shell: seu site está exposto? Veja como se proteger](https://www.youtube.com/watch?v=YkqpuErgrqE) — INEMA TDS, 2026-10-23, 16:9

#### 🌎 Video translation EN/ES

Adapts a finished video into English and Spanish in the same format as the Portuguese version: the script and cues are translated by the central translator, Nei’s avatar and voice speak the new language, and explicavideos handles the edit. In Spanish, each video joins a queue that publishes gradually on the Inema Espanhol channel.

- **Best for:** EN/ES versions of explainers, reels, and lessons.
- **Format:** 16:9 and 9:16 (same as the original)
- **Avatar:** Yes — Nei’s avatar and voice in the target language
- **How it is triggered:** Terminal (session) + fila-espanhol with a timer (1 video every 2 h, up to 8 per day)
- **Repository:** [github.com/inematds/explicavideos](https://github.com/inematds/explicavideos) · fila-espanhol: private repository
- **Published examples:**
  - [REA: tu agente de IA sin trabas para adaptar programas en tu computadora](https://www.youtube.com/watch?v=S1uTys1xGnc) — Inema Espanhol, 2026-10-17, 16:9
  - [IA Cultivada: por qué tu IA repite errores y cómo hacer que mejore](https://www.youtube.com/watch?v=hzuNcPqHOEI) — Inema Espanhol, 2026-10-14, 16:9
  - [Codex + Claude: uno planifica, el otro critica #Shorts](https://www.youtube.com/watch?v=L3-LqTC_qeI) — Inema Espanhol, 2026-10-14, 9:16

### Viral 9:16 reels

#### ⚡ r7ex

A reel production line with a 7-step hook script, from an opening hook with a number to a request for comments, finished in a TV news style: a designed title at the opening, panels timed to the speech, a counter, and captions that light up with the voice.

- **Best for:** A viral 40 to 50 second reel based on a strong thesis or opinion.
- **Format:** 9:16
- **Avatar:** Yes — Nei on half-screen for the hook, then in the corner (HeyGen)
- **How it is triggered:** Terminal (/r7ex) or bot: /r7ex <tema> in inemaccbot; queued publishing with a timer
- **Repository:** [github.com/inematds/r7ex](https://github.com/inematds/r7ex)
- **Published examples:**
  - [Enxame de agentes pode quebrar sua empresa: a ideia é genial, a conta não #shorts](https://www.youtube.com/watch?v=AR2vGZMOe9k) — INEMA Tec, 2026-11-17, 9:16
  - [Essa placa de R$ 256 vira um robô que conversa (e não paga API) #shorts](https://www.youtube.com/watch?v=ckhcNbClXNs) — INEMA Robot, 2026-11-15, 9:16
  - [Minha IA anotou 199 erros e aprendeu com eles #shorts](https://www.youtube.com/watch?v=Y7VrT6ljwlM) — INEMA FTD, 2026-11-12, 9:16

#### 🧩 rtex

An "N pieces" reel: one topic per video, a strong hook in the opening frame, the method's steps, and, at the end, an opinion question for the audience to answer. A validator, automated critic, and QA check the format before publishing.

- **Best for:** A method or list reel ("the 3 pieces of…") designed to prompt comments.
- **Format:** 9:16 (60–90 s)
- **Avatar:** Yes — Nei's avatar from the HeyGen studio
- **How it is triggered:** Terminal or bot: /rtex <tema> in inemaccbot; queued with a timer
- **Repository:** [github.com/inematds/rtex](https://github.com/inematds/rtex)
- **Published examples:**
  - [VIGIA: seu agente não precisa esperar render (sem créditos) #shorts](https://www.youtube.com/watch?v=fAbHaCgTj74) — INEMA Tec, 2026-11-26, 9:16
  - [VIGIA: sua IA não precisa esperar (rode sem créditos) #shorts](https://www.youtube.com/watch?v=sRoQb5OZWBw) — INEMA FTD, 2026-11-26, 9:16
  - [Pare de escolher IA pelo placar: o GPT-6.2 Astra esconde o erro em dobro #shorts](https://www.youtube.com/watch?v=FuH4TTFisDk) — INEMA TDS, 2026-11-18, 9:16

#### 🖌️ rtexjp

Creates illustrated reels in navy blue from a roteiro.json script: generates the voice on the computer, draws each scene, mixes the soundtrack, and checks the format automatically. No recording and no paid avatar service.

- **Best for:** An rtex-style reel when there is no recorded avatar: everything is illustrated.
- **Format:** 9:16
- **Avatar:** Illustrated character of Nei (no HeyGen), local voice
- **How it is triggered:** Terminal or bot: /rtexjp <tema> in inemaccbot
- **Repository:** [github.com/inematds/rtexjp](https://github.com/inematds/rtexjp)
- **Published examples:**
  - [Você paga 200 dólares. A IA custa até 5 mil. #shorts](https://www.youtube.com/watch?v=UKqxVXTDVfI) — INEMA TDS, 2026-11-05, 9:16
  - [E se a China fechar a torneira da IA grátis? #shorts](https://www.youtube.com/watch?v=78O5l2Coiv4) — INEMA TDS, 2026-11-05, 9:16
- For now, only 2 examples were found in the history.

#### 7️⃣ reel7etapas (predecessor to r7ex)

The first 7-step hook reel model (hook, desire, fear, ease, discovery, benefit, comment), with one image per step and editing in Python. Since 18/10/2026, r7ex has been the standard; the repository keeps the old engine and its history.

- **Best for:** A reference for the 7-step script; new reels are made with r7ex.
- **Format:** 9:16
- **Avatar:** Yes — Nei’s avatar (HeyGen)
- **How it is triggered:** Terminal (/reel7etapas) — replaced by r7ex
- **Repository:** [github.com/inematds/reel7etapas](https://github.com/inematds/reel7etapas)
- **Published examples:**
  - [Vem aí demissão em massa de gerentes? A IA vai cobrar preparo #shorts](https://www.youtube.com/watch?v=xpDV5qQe5oE) — INEMA FTD, 2026-10-18, 9:16
- Older engine: this example shows the previous format, which led to r7ex. To see the current format, check the r7ex examples.

### Automated daily radar reports

#### 💰 finviral

Reviews videos from leading finance influencers using transcripts, separates figures, facts, and controversies, then creates a video with large animated numbers, the source of each figure on screen, and commentary from Nei. No investment recommendations.

- **Best for:** Daily summary of finance discussions; “The week explained” on weekends.
- **Format:** Daily 9:16 + long 16:9 video on weekends
- **Avatar:** Yes — Nei commenting (HeyGen)
- **How it is triggered:** Timer: Monday to Friday at 02:00, weekly recap on Saturday
- **Repository:** [github.com/inematds/finviral](https://github.com/inematds/finviral)
- **Published examples:**
  - [Lucro do BB −66,5% e dólar a R$ 5,60: o que esperar da semana](https://www.youtube.com/watch?v=-Xa6-UV8AiQ) — INEMA TIA, 2026-11-15, 16:9
  - [Lucro do Banco do Brasil cai 66,5%: o que os 10 maiores esperam agora](https://www.youtube.com/watch?v=VxAnd23wsns) — INEMA TIA, 2026-11-15, 16:9
  - [Banco do Brasil perde 2/3 do lucro: o que dizem os 10 maiores](https://www.youtube.com/watch?v=24mXNmadvXk) — INEMA TIA, 2026-11-13, 16:9

#### 🩺 saudeviral

The same radar for doctors, nutritionists, and psychologists with the largest audiences: everything is reported and attributed, and topics without medical consensus are labeled “NO CONSENSUS.” Does not replace a medical consultation.

- **Best for:** Daily summary of what health influencers said.
- **Format:** Daily 9:16 + long 16:9 video on weekends
- **Avatar:** Yes — Nei commenting (HeyGen)
- **How it is triggered:** Timer: Monday to Friday at 05:00, weekly recap on Saturday
- **Repository:** [github.com/inematds/saudeviral](https://github.com/inematds/saudeviral)
- **Published examples:**
  - [Poluição em SP: Drauzio cita índice acima de 6 vezes a referência](https://www.youtube.com/watch?v=F6gl8FmVRcU) — INEMA TIA, 2026-11-17, 16:9
  - [1ª geração com QI menor? Telas, ansiedade, café e autismo explicados](https://www.youtube.com/watch?v=05DFvs06g9A) — INEMA TIA, 2026-11-15, 16:9
  - [76% dos anúncios enganosos e o médico que não existe | Radar Saúde](https://www.youtube.com/watch?v=NojzzNcnjwQ) — INEMA TIA, 2026-11-14, 16:9

#### ⚖️ advviral

Tracks what leading YouTube lawyers say about rights: consumer, social security, employment, debt, property, family, and scams. Nothing is presented as advice for your specific case, and proposed laws are clearly labeled as proposals.

- **Best for:** Daily summary of rights in plain language.
- **Format:** Daily 9:16 + long 16:9 video on weekends
- **Avatar:** Yes — Nei commenting (HeyGen)
- **How it is triggered:** Timer: Monday to Friday at 08:00, weekly recap on Saturday
- **Repository:** [github.com/inematds/advviral](https://github.com/inematds/advviral)
- **Published examples:**
  - [82% com dívidas não significa atraso: o radar dos advogados](https://www.youtube.com/watch?v=RMTTv7vWu3M) — INEMA TIA, 2026-11-17, 16:9
  - [7 sinais de todo golpe, PIX e folga da 6x1 | A semana explicada](https://www.youtube.com/watch?v=4e1HEymk8gI) — INEMA TIA, 2026-11-15, 16:9
  - [Golpista agora espera semanas: os 7 sinais e as regras novas da semana](https://www.youtube.com/watch?v=o-WFTggXQuk) — INEMA TIA, 2026-11-15, 16:9

#### ⚽ futviral

Summarizes what the 10 largest football channels said: Brasileirão, European football, transfers, and business, with labels (RUMOR, IN NEGOTIATIONS, CONFIRMED, CONTROVERSY). Rumors are treated as rumors, and betting is excluded.

- **Best for:** Daily football radar.
- **Format:** Daily 9:16 + long 16:9 video on weekends
- **Avatar:** Yes — Nei commenting (HeyGen)
- **How it is triggered:** Timer: generates at 9 a.m., publishes at noon
- **Repository:** [github.com/inematds/futviral](https://github.com/inematds/futviral)
- **Published examples:**
  - [Corinthians: 50% de risco; Ronaldinho volta e Real reage](https://www.youtube.com/watch?v=tw6__o7UWjI) — Inema Club24, 2026-11-17, 9:16
  - [R$ 131 milhões urgentes no Corinthians: o alerta de Nicola](https://www.youtube.com/watch?v=z7HUrDgc8y0) — Inema Club24, 2026-11-16, 9:16
  - [Flamengo a 2 vitórias do título no Allianz? A semana explicada](https://www.youtube.com/watch?v=aVWqhfVehwA) — Inema Club24, 2026-11-08, 16:9

#### 🧾 contaviral

Summarizes what the 10 largest accounting and tax channels said: laws and regulations, Tax Reform, MEI and Simples, income tax, and tax obligations, with labels (RULE CHANGED, PROPOSAL, DEADLINE, ALERT).

- **Best for:** Daily accounting and tax radar.
- **Format:** Daily 9:16 + long 16:9 video on weekends
- **Avatar:** Yes — Nei commenting (HeyGen)
- **How it is triggered:** Timer: generates at 10 a.m., publishes at 1 p.m.
- **Repository:** [github.com/inematds/contaviral](https://github.com/inematds/contaviral)
- **Published examples:**
  - [CBS de 11,3%: quem é do Simples escapa? Não é bem assim](https://www.youtube.com/watch?v=3PNcZ7qC_Ug) — INEMA TIA, 2026-11-10, 16:9
  - [Perdão do MEI: quem parcelou pode parar? E o Seletivo só em fevereiro](https://www.youtube.com/watch?v=0EG5d9CgNLo) — INEMA TIA, 2026-11-09, 16:9
  - [CBS a 11,34%? A alíquota que assustou e o que mais mudou na semana](https://www.youtube.com/watch?v=noBpqjKgdNQ) — INEMA TIA, 2026-11-08, 16:9

### Other lines and series

#### 🌪️ eventosextremospub (weather)

Turns severe weather alerts into a “crisis room” video: downloads public data (INMET alerts by municipality, GOES-19 satellite data, Open-Meteo forecasts), animates it all on a 3D map of southern Brazil, and shows the source of every figure.

- **Best for:** Daily weather, forecasts, and weekly alerts.
- **Format:** 9:16
- **Avatar:** Yes — Nei through the HeyGen studio
- **How it is triggered:** Timers throughout the day (Weather 24 h, Daily Forecast, Weather of the DAY, alerts)
- **Repository:** [github.com/inematds/eventosextremospub](https://github.com/inematds/eventosextremospub)
- **Published examples:**
  - [Até 84,6 km/h previstos em Florianópolis quarta 25 · Alerta da semana 18/11 #Shorts](https://www.youtube.com/watch?v=5g49B4ELzq0) — Eventos Extremos INEMA, 2026-11-18, 9:16
  - [Clima do dia: chuva forte e risco de granizo no Sul | 18/11 #Shorts](https://www.youtube.com/watch?v=1da8GN7kCf4) — Eventos Extremos INEMA, 2026-11-18, 9:16
  - [Até 300 mm no oeste do Paraná até 26/11 · Previsão do Dia 18/11 #Shorts](https://www.youtube.com/watch?v=6vSXO3AN_X0) — Eventos Extremos INEMA, 2026-11-18, 9:16

#### 👀 Channel Watcher

Checks a reference channel every day. If there is a new video, it creates an explainer video inspired by the content, in Nei’s voice, and publishes it directly. If there is no new video, it does nothing and never repeats a video.

- **Best for:** Automatic explainers whenever new content appears in the reference, without anyone asking.
- **Format:** 16:9 + 9:16 (under 2 min)
- **Avatar:** Yes — Nei’s avatar and voice
- **How it is triggered:** Daily timer at 14:00
- **Repository:** private repository
- **Published examples:**
  - [Se a sua IA parar amanhã, você para junto: o chefe da Nvidia saiu de repente #shorts](https://www.youtube.com/watch?v=y4c55g72Avo) — INEMA LOOPY, 2026-11-13, 9:16
  - [O chefe da Nvidia saiu: se o seu trabalho depende de uma IA só, você corre o mesmo risco](https://www.youtube.com/watch?v=564ooqUFe_k) — INEMA LOOPY, 2026-11-13, 16:9
  - [Sua IA entrega página com cara de coisa barata? Não é dinheiro, é o jeito de pedir](https://www.youtube.com/watch?v=_lB0nRoOCmA) — INEMA LOOPY, 2026-11-12, 16:9

#### 🏙️ historia-timelapse

A 3D timelapse of a city’s history: real terrain, OpenStreetMap buildings appearing in the year the neighborhood was first occupied, an IBGE population counter, and cards with figures, explanations, and sources.

- **Best for:** City history in video, released in phases (music only, narrated, with avatar).
- **Format:** 16:9
- **Avatar:** Optional — phase 3 with Nei’s avatar
- **How it is triggered:** Terminal (skill historia-timelapse); publishing queue
- **Repository:** [github.com/inematds/historia-timelapse](https://github.com/inematds/historia-timelapse)
- **Published examples:**
  - [Porto Alegre de 1772 a 2024: 252 anos em um timelapse 3D com luz realista](https://www.youtube.com/watch?v=WzPVdaal1OY) — Aventuras INEMA, 2026-10-24, 16:9
  - [O centro de Itaguaí em 3D: da Matriz de 1729 à cidade do futuro](https://www.youtube.com/watch?v=dalR1xWPFlE) — Aventuras INEMA, 2026-10-23, 16:9
  - [Rio de Janeiro de 1500 a 2024: 524 anos de história em timelapse 3D](https://www.youtube.com/watch?v=Ij4KsTN_SB0) — Aventuras INEMA, 2026-10-23, 16:9

#### 🏔️ aventurasinemavideo (Adventure Memories)

Turns real stories from the INEMA Aventura archive (2001 to 2012), using adventurers’ own accounts and photos, into narrated films lasting 1 to 3 minutes: restored photos with motion and narration in Nei’s voice.

- **Best for:** The Adventure Memories series.
- **Format:** 16:9
- **Avatar:** No — archive photos + narration
- **How it is triggered:** Terminal / batch, with publishing to the Aventuras INEMA channel
- **Repository:** [github.com/inematds/aventurasinemavideo](https://github.com/inematds/aventurasinemavideo)
- **Published examples:**
  - [De jipe, ninguém fica para trás | Memórias de Aventura #216](https://www.youtube.com/watch?v=4F3b26cdOoY) — Aventuras INEMA, 2026-11-18, 16:9
  - [8.500 km em família pelos Andes e pelo Dakar 2009 | Memórias de Aventura #215](https://www.youtube.com/watch?v=uEm8cUZ19r0) — Aventuras INEMA, 2026-11-18, 16:9
  - [Rumo ao Atacama: moto sem bomba e amigos na estrada | Memórias de Aventura #214](https://www.youtube.com/watch?v=RPIzyb7dkyw) — Aventuras INEMA, 2026-11-18, 16:9

#### 🔥 gitbombando

Every day, it makes the “Trending on GitHub” reel: the 10 projects that gained the most stars, in countdown order, with a card, the owner’s photo, a plain-English explanation, and the star count. It also creates two carousels.

- **Best for:** GitHub Trending updates in 1 minute.
- **Format:** 9:16
- **Avatar:** Yes — Nei’s avatar (HeyGen)
- **How it is triggered:** Timer: generates at 9:00, publishes at 11:00
- **Repository:** [github.com/inematds/gitbombando](https://github.com/inematds/gitbombando)
- **Published examples:**
  - [O Google perdeu o topo do GitHub: Univer dispara com +1.878 estrelas em um dia #Shorts](https://www.youtube.com/watch?v=2sGVu3XLxis) — INEMA Tec, 2026-11-16, 9:16
  - [13.660 estrelas em 7 dias: a Meta abriu o kit de 13 mil apps e lidera o GitHub #Shorts](https://www.youtube.com/watch?v=ppmMYIpofAQ) — INEMA Tec, 2026-11-15, 9:16
  - [Google dispara no GitHub: +1.875 estrelas em um dia e OpenAI no pódio #Shorts](https://www.youtube.com/watch?v=AaNCUHd_jsE) — INEMA Tec, 2026-11-15, 9:16

### Videos made with code (no camera)

#### 💻 video-codigo

A skill for Claude Code and Codex where every frame is written in code (HTML, Canvas, or SVG) and turned into an MP4. When there is a voiceover, it is generated on the computer, and each image appears at the exact moment the word is spoken.

- **Best for:** A launch, announcement, explainer, or product film without a camera or editor.
- **Format:** 16:9 and 9:16 from the same project
- **Avatar:** No (a face is optional, up to half the screen)
- **How it is triggered:** Terminal (skill in Claude Code or Codex)
- **Repository:** [github.com/inematds/video-codigo](https://github.com/inematds/video-codigo)
- **Published examples:**
  - [Lead que espera esfria: do WhatsApp à venda em 1 minuto, feito com código #Shorts](https://www.youtube.com/watch?v=4ILX66Hddtk) — INEMA FTD, 2026-11-06, 9:16
  - [Do WhatsApp à venda: filme de produto feito 100% com código](https://www.youtube.com/watch?v=tWv1mEIK62c) — INEMA FTD, 2026-11-06, 16:9
- For now, only 2 examples were found in the history.

#### 🪐 reel-ciencia-3d

A kit with a skill for Claude Code that turns an “What if…?” question into a science reel of about 60 seconds, made entirely with code (HyperFrames and Three.js), with a source for every figure and a locally generated voice.

- **Best for:** Short science videos, with accurate figures.
- **Format:** 9:16 (~60 s)
- **Avatar:** No
- **How it is triggered:** Terminal (skill in Claude Code)
- **Repository:** [github.com/inematds/reel-ciencia-3d](https://github.com/inematds/reel-ciencia-3d)
- **Published examples:**
  - [E se o Sol sumisse agora? Animação 3D feita só com código](https://www.youtube.com/watch?v=FDtJim4xHjY) — INEMA FTD, 2026-11-06, 9:16
  - [E se a Lua sumisse? Animação 3D feita só com código](https://www.youtube.com/watch?v=nUsGrdZ-8MY) — INEMA FTD, 2026-11-06, 9:16
  - [E se a Terra não tivesse inclinação? Animação 3D feita só com código](https://www.youtube.com/watch?v=BmSeV6r0FdQ) — INEMA FTD, 2026-11-06, 9:16

#### 🧩 como-funciona-3d

Turns a script into a 3D cartoon film that takes an object apart and shows what is inside. The parts are built with code, and each one appears on screen when the narration says its name. No AI video generator is used.

- **Best for:** Explain how something works on the inside: a drone, a flashlight, your product.
- **Format:** 9:16
- **Avatar:** No
- **How it is triggered:** Terminal (ready-made request to paste into Claude Code or Codex)
- **Repository:** [github.com/inematds/como-funciona-3d](https://github.com/inematds/como-funciona-3d)
- No video published on YouTube by this engine yet. The full drone film (2 min 3 s) is in the project guide.

#### 🧸 turma-3d

Turns a one-line story idea into a vertical 3D short of about 30 seconds, with the same cast of toy characters in every episode. The characters, the rooms and the graphics (DAY N badge, message bubble, caption) are built by code. Each scene appears right when the narration says the word. No AI video generator is used.

- **Best for:** A series of short stories with fixed characters: a habit that changes in one day, a school rule, your brand's mascot.
- **Format:** 9:16
- **Avatar:** No
- **How it is triggered:** Terminal (ready-made request to paste into Claude Code or Codex)
- **Repository:** [github.com/inematds/turma-3d](https://github.com/inematds/turma-3d)
- The example episode (O café da manhã, 33 s) is in the project guide and is published as a Short on lives3.

#### 🎙️ video-sem-rosto

A kit that teaches Claude Code to make landscape explainers without filming: cloned voice generated on your computer, the real website page, 3D images, and synced captions.

- **Best for:** Explain a tool, a repository, or a new release without appearing on camera.
- **Format:** 16:9
- **Avatar:** No
- **How it is triggered:** Terminal (skill in Claude Code)
- **Repository:** [github.com/inematds/video-sem-rosto](https://github.com/inematds/video-sem-rosto)
- No videos from this engine have been published on YouTube yet; demo videos are in the project guide.

#### 🎓 videos-cursos-inema

An engine that turns an INEMA course (static website) into a narrated, animated video series in three selectable parts: landing page, one video per learning path, and a complete lesson for each module.

- **Best for:** Promotional videos and lessons for a course.
- **Format:** 16:9 (and 9:16 with --vertical)
- **Avatar:** No — narration with a locally cloned voice
- **How it is triggered:** Terminal (videos-cursos-inema skill)
- **Repository:** [github.com/inematds/videos-cursos-inema](https://github.com/inematds/videos-cursos-inema)
- No videos from this engine appear in the publication history; the project guide shows the FEP course example.

### Support

#### 🔊 inemavox

A local AI voice suite used behind the scenes by all the engines: downloads videos, transcribes, generates speech (TTS), dubs, and trims, with models running on your graphics card and no API costs.

- **Best for:** Voice, transcription, downloads, and music/sound effects for the other engines.
- **How it is triggered:** Terminal (scripts) or local API
- **Repository:** [github.com/inematds/inemavox](https://github.com/inematds/inemavox)
- Support engine: it does not publish its own videos.

## The process, start to finish

🧠 = session with Nei · ⚙️ = script (no tokens used) · 🤖 = `claude -p`

1. 🧠 New engine or text change: edit `catalogo.json` (text in PT, video identification rule, `excluir`/`fixar`).
2. ⚙️ `python3 traduzir.py` — translates only new keys into EN/ES using the central `inema-traduz` translator, then writes `i18n/en.json` and `i18n/es.json`.
3. ⚙️ `python3 atualizar-exemplos.py` — reads the yt-pubx history (`~/.local/share/yt-pubx/historico.jsonl`) and, if available, the production log (separating explicavideo from refazvideo); selects up to 3 recent, varied public videos per engine and writes `motores.json`.
4. ⚙️ The same command runs `python3 gerar.py`, which regenerates `README.md`, `README.en.md`, `README.es.md`, `guia/index.html`, `guia/en/`, and `guia/es/` from `motores.json`.
5. 🧠 Check the page and README; `git push`. GitHub Pages (Actions) publishes from the `main` branch.

Outside the machine that publishes the videos, there is no yt-pubx history: the script gives a warning, keeps the examples already in `motores.json`, and applies only the new text. The examples are not checked again on YouTube: the script only reads local files. A rejected or replaced video goes in `excluir` in `catalogo.json`.

## Files

| | |
|---|---|
| `catalogo.json` | manually edited source: engine text, channels, identification rules |
| `motores.json` | index data generated by the script (engines + examples) |
| `atualizar-exemplos.py` | rereads the history and rewrites motores.json |
| `gerar.py` | generates the READMEs and guide from motores.json |
| `traduzir.py` | translates new text into EN/ES (inema-traduz) |
| `i18n/` | page and engine text in PT, EN, and ES |

## License

MIT. A project by [INEMA.CLUB](https://inema.club).

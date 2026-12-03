# motores-de-video

[![motores-de-video](guia/assets/banner-es.jpg)](https://inematds.github.io/motores-de-video/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Este repositorio es un índice: explica, en una página, cada motor que INEMA usa para producir videos: explicativos, reels, radares diarios y videos hechos con código. Sirve para quienes quieren saber qué motor usar o estudiar uno de ellos. Cada motor incluye qué hace, para qué tipo de video sirve, el formato, si usa avatar, cómo se activa, el enlace al código y hasta 3 videos reales publicados en YouTube. No hace falta instalar nada para leerlo.

## 📖 Guía de uso

Página completa (motores en tarjetas, con videos): **https://inematds.github.io/motores-de-video/guia/es/**

## Los motores

Ejemplos actualizados el 03/12/2026. Los enlaces vienen del historial de publicaciones y abren en YouTube.

### Explicativos con avatar

#### 🎬 explicavideos (explicavideo)

Motor base de los videos explicativos: el guion se convierte en escenas con ilustraciones, capítulos y subtítulos, y el avatar de Nei habla el texto. Tiene un perfil viral, con un gancho al inicio e imágenes impactantes.

- **Sirve para:** Explicar un tema, una herramienta o un proyecto del INEMA, desde un video largo hasta un clip corto.
- **Formato:** 16:9 y 9:16
- **Avatar:** Sí — avatar y voz de Nei a través del estudio HeyGen (hay una versión sin avatar, con voz local)
- **Cómo se activa:** Terminal (sesión con el agente) o bot: /explicavideo <assunto> en inemaccbot
- **Repositorio:** [github.com/inematds/explicavideos](https://github.com/inematds/explicavideos)
- **Ejemplos publicados:**
  - [Pessoas com QI zero estão viciadas no ChatGPT](https://www.youtube.com/watch?v=813p2HqpMP4) — INEMA FTD, 24/11/2026, 16:9
  - [Promessa de IA pode queimar sua credibilidade: use a escada das quatro assinaturas](https://www.youtube.com/watch?v=6lvVLvCngJg) — INEMA Futuros, 23/11/2026, 16:9
  - [Eu perguntei 'qual a situação' 68 vezes para a IA: o que você repete e não vê #shorts](https://www.youtube.com/watch?v=cEHKKEnX4GU) — INEMA LOOPY, 15/11/2026, 9:16

#### 🔁 refazvideo

Guía paso a paso para que un agente de IA rehaga un video de referencia como un explicativo propio, en portugués: lo descarga, lo transcribe, escribe un guion nuevo, muestra una vista previa y solo genera el avatar después del "puedes hacerlo".

- **Sirve para:** Explicar en portugués un tema que apareció en un buen video, sin grabarse.
- **Formato:** 16:9 y 9:16
- **Avatar:** Sí — avatar y voz de Nei (HeyGen); renderiza en explicavideos
- **Cómo se activa:** Terminal (sesión con el agente), con vista previa y aprobación antes del avatar
- **Repositorio:** [github.com/inematds/refazvideo](https://github.com/inematds/refazvideo)
- **Ejemplos publicados:**
  - [Criando Jogos com os 4 Modelos do Claude](https://www.youtube.com/watch?v=EiHjb-KYimI) — INEMA TDS, 23/11/2026, 9:16
  - [Você pode recuperar sua empresa no ChatGPT (fiz com a minha)](https://www.youtube.com/watch?v=b76_IUEDREU) — lives12, 22/11/2026, 16:9
  - [A IA travou no limite? Veja quando uma rota reserva resolve](https://www.youtube.com/watch?v=R_Mf8iMYAQk) — INEMA FTD, 19/11/2026, 16:9

#### 🗺️ r7exp

Explicativo visual que enseña opciones: un gráfico que funciona como mapa, la misma persona recorriendo cada escenario, paneles que aparecen en el momento de la palabra hablada y, al final, lo que puedes hacer.

- **Sirve para:** Temas con caminos o escenarios ("qué futuro", "qué elección"), donde hay que explicar cada opción.
- **Formato:** 16:9 completo + un reel 9:16 por opción
- **Avatar:** Sí — avatar de Nei (media pantalla al principio, después en una esquina)
- **Cómo se activa:** Terminal (sesión con el agente); motor aún en prototipo
- **Repositorio:** [github.com/inematds/r7exp](https://github.com/inematds/r7exp)
- **Ejemplos publicados:**
  - [A agulha de 1917 que a IA resolveu #shorts](https://www.youtube.com/watch?v=4n5asoQAVfA) — INEMA Futuros, 12/11/2026, 9:16
  - [A IA resolveu 100 anos de ciência? As 3 descobertas explicadas no mapa](https://www.youtube.com/watch?v=PJIsN8MMHVE) — INEMA Futuros, 29/10/2026, 16:9
  - [PHP2Shell: seu site está exposto? Veja como se proteger](https://www.youtube.com/watch?v=YkqpuErgrqE) — INEMA TDS, 23/10/2026, 16:9

#### 🌎 Traducción de video EN/ES

Adapta un video listo al inglés y al español con el mismo formato que el portugués: guion e indicaciones traducidos por el traductor central, avatar y voz de Nei en el nuevo idioma, montaje en explicavideos. En español, cada video entra en una fila que publica poco a poco en el canal Inema Espanhol.

- **Sirve para:** Versiones EN/ES de explicativos, reels y clases.
- **Formato:** 16:9 y 9:16 (igual al original)
- **Avatar:** Sí — avatar y voz de Nei en el idioma
- **Cómo se activa:** Terminal (sesión) + fila-espanhol con temporizador (1 video cada 2 h, hasta 8 por día)
- **Repositorio:** [github.com/inematds/explicavideos](https://github.com/inematds/explicavideos) · fila-espanhol: repositorio privado
- **Ejemplos publicados:**
  - [REA: tu agente de IA sin trabas para adaptar programas en tu computadora](https://www.youtube.com/watch?v=S1uTys1xGnc) — Inema Espanhol, 17/10/2026, 16:9
  - [IA Cultivada: por qué tu IA repite errores y cómo hacer que mejore](https://www.youtube.com/watch?v=hzuNcPqHOEI) — Inema Espanhol, 14/10/2026, 16:9
  - [Codex + Claude: uno planifica, el otro critica #Shorts](https://www.youtube.com/watch?v=L3-LqTC_qeI) — Inema Espanhol, 14/10/2026, 9:16

### Reels virales 9:16

#### ⚡ r7ex

Línea de producción de reels con un guion de 7 etapas que activan al público, desde el gancho con un número hasta la invitación a comentar, y acabado de noticiero: título animado al inicio, paneles al ritmo de la voz, contador y subtítulos que se iluminan con la voz.

- **Sirve para:** Reel viral de 40 a 50 segundos a partir de una tesis o una opinión contundente.
- **Formato:** 9:16
- **Avatar:** Sí — Nei en media pantalla durante el gancho, después en una esquina (HeyGen)
- **Cómo se activa:** Terminal (/r7ex) o bot: /r7ex <tema> en inemaccbot; publicación por cola con temporizador
- **Repositorio:** [github.com/inematds/r7ex](https://github.com/inematds/r7ex)
- **Ejemplos publicados:**
  - [Enxame de agentes pode quebrar sua empresa: a ideia é genial, a conta não #shorts](https://www.youtube.com/watch?v=AR2vGZMOe9k) — INEMA Tec, 17/11/2026, 9:16
  - [Essa placa de R$ 256 vira um robô que conversa (e não paga API) #shorts](https://www.youtube.com/watch?v=ckhcNbClXNs) — INEMA Robot, 15/11/2026, 9:16
  - [Minha IA anotou 199 erros e aprendeu com eles #shorts](https://www.youtube.com/watch?v=Y7VrT6ljwlM) — INEMA FTD, 12/11/2026, 9:16

#### 🧩 rtex

Reel de "N piezas": un tema por video, gancho fuerte en la escena inicial, los pasos del método y, al final, una pregunta de opinión para que el público responda. Un validador, un crítico automático y el control de calidad revisan el formato antes de publicar.

- **Sirve para:** Reel de método o lista ("las 3 piezas de…") que invita a comentar.
- **Formato:** 9:16 (60–90 s)
- **Avatar:** Sí — avatar de Nei a través del estudio HeyGen
- **Cómo se activa:** Terminal o bot: /rtex <tema> en inemaccbot; cola con temporizador
- **Repositorio:** [github.com/inematds/rtex](https://github.com/inematds/rtex)
- **Ejemplos publicados:**
  - [VIGIA: seu agente não precisa esperar render (sem créditos) #shorts](https://www.youtube.com/watch?v=fAbHaCgTj74) — INEMA Tec, 26/11/2026, 9:16
  - [VIGIA: sua IA não precisa esperar (rode sem créditos) #shorts](https://www.youtube.com/watch?v=sRoQb5OZWBw) — INEMA FTD, 26/11/2026, 9:16
  - [Pare de escolher IA pelo placar: o GPT-6.2 Astra esconde o erro em dobro #shorts](https://www.youtube.com/watch?v=FuH4TTFisDk) — INEMA TDS, 18/11/2026, 9:16

#### 🖌️ rtexjp

Crea reels ilustrados en azul marino a partir de un roteiro.json: genera la voz en la propia computadora, dibuja cada escena, mezcla la música y revisa el formato automáticamente. Sin grabar y sin un servicio de avatar pago.

- **Sirve para:** Reel con el formato rtex cuando no hay un avatar grabado: todo ilustrado.
- **Formato:** 9:16
- **Avatar:** Personaje ilustrado de Nei (sin HeyGen), voz local
- **Cómo se activa:** Terminal o bot: /rtexjp <tema> en inemaccbot
- **Repositorio:** [github.com/inematds/rtexjp](https://github.com/inematds/rtexjp)
- **Ejemplos publicados:**
  - [Você paga 200 dólares. A IA custa até 5 mil. #shorts](https://www.youtube.com/watch?v=UKqxVXTDVfI) — INEMA TDS, 05/11/2026, 9:16
  - [E se a China fechar a torneira da IA grátis? #shorts](https://www.youtube.com/watch?v=78O5l2Coiv4) — INEMA TDS, 05/11/2026, 9:16
- Por ahora, solo se encontraron 2 ejemplos en el historial.

#### 7️⃣ reel7etapas (antecesor de r7ex)

El primer modelo de reel en 7 etapas para activar al público (gancho, deseo, miedo, facilidad, descubrimiento, beneficio, comentario), con una imagen por etapa y montaje en Python. Desde el 18/10/2026, el formato estándar es r7ex; el repositorio conserva el motor antiguo y el historial.

- **Sirve para:** Referencia del guion de 7 etapas; los reels nuevos se hacen con r7ex.
- **Formato:** 9:16
- **Avatar:** Sí — avatar de Nei (HeyGen)
- **Cómo se activa:** Terminal (/reel7etapas) — reemplazado por r7ex
- **Repositorio:** [github.com/inematds/reel7etapas](https://github.com/inematds/reel7etapas)
- **Ejemplos publicados:**
  - [Vem aí demissão em massa de gerentes? A IA vai cobrar preparo #shorts](https://www.youtube.com/watch?v=xpDV5qQe5oE) — INEMA FTD, 18/10/2026, 9:16
- Motor antiguo: el ejemplo muestra el patrón anterior, que llevó al r7ex. Para ver el formato actual, consulta los ejemplos de r7ex.

### Radares diarios automáticos

#### 💰 finviral

Analiza las transcripciones de los videos de los mayores influencers de finanzas, separa cifras, hechos y polémicas, y arma un video con cifras grandes animadas, la fuente de cada dato en pantalla y Nei comentando. Sin recomendaciones de inversión.

- **Sirve para:** Resumen diario de lo que se habló de finanzas; los fines de semana, "La semana explicada".
- **Formato:** 9:16 diario + 16:9 largo los fines de semana
- **Avatar:** Sí — Nei comentando (HeyGen)
- **Cómo se activa:** Temporizador: de lunes a viernes a las 02:00, balance el sábado
- **Repositorio:** [github.com/inematds/finviral](https://github.com/inematds/finviral)
- **Ejemplos publicados:**
  - [Lucro do BB −66,5% e dólar a R$ 5,60: o que esperar da semana](https://www.youtube.com/watch?v=-Xa6-UV8AiQ) — INEMA TIA, 15/11/2026, 16:9
  - [Lucro do Banco do Brasil cai 66,5%: o que os 10 maiores esperam agora](https://www.youtube.com/watch?v=VxAnd23wsns) — INEMA TIA, 15/11/2026, 16:9
  - [Banco do Brasil perde 2/3 do lucro: o que dizem os 10 maiores](https://www.youtube.com/watch?v=24mXNmadvXk) — INEMA TIA, 13/11/2026, 16:9

#### 🩺 saudeviral

El mismo radar para médicos, nutricionistas y psicólogos con mayor audiencia: todo se reporta y se atribuye, y lo que no tiene consenso en medicina lleva el sello "SIN CONSENSO". No reemplaza una consulta médica.

- **Sirve para:** Resumen diario de lo que dijeron los influencers de salud.
- **Formato:** 9:16 diario + 16:9 largo los fines de semana
- **Avatar:** Sí — Nei comentando (HeyGen)
- **Cómo se activa:** Temporizador: de lunes a viernes a las 05:00, balance el sábado
- **Repositorio:** [github.com/inematds/saudeviral](https://github.com/inematds/saudeviral)
- **Ejemplos publicados:**
  - [Poluição em SP: Drauzio cita índice acima de 6 vezes a referência](https://www.youtube.com/watch?v=F6gl8FmVRcU) — INEMA TIA, 17/11/2026, 16:9
  - [1ª geração com QI menor? Telas, ansiedade, café e autismo explicados](https://www.youtube.com/watch?v=05DFvs06g9A) — INEMA TIA, 15/11/2026, 16:9
  - [76% dos anúncios enganosos e o médico que não existe | Radar Saúde](https://www.youtube.com/watch?v=NojzzNcnjwQ) — INEMA TIA, 14/11/2026, 16:9

#### ⚖️ advviral

Radar de lo que dijeron los mayores abogados de YouTube sobre derechos: consumidores, pensiones, trabajo, deudas, vivienda, familia y estafas. Nada se convierte en consejo para tu caso, y las propuestas de ley se identifican como propuestas.

- **Sirve para:** Resumen diario de derechos, en lenguaje sencillo.
- **Formato:** 9:16 diario + 16:9 largo los fines de semana
- **Avatar:** Sí — Nei comentando (HeyGen)
- **Cómo se activa:** Temporizador: de lunes a viernes a las 08:00, balance el sábado
- **Repositorio:** [github.com/inematds/advviral](https://github.com/inematds/advviral)
- **Ejemplos publicados:**
  - [82% com dívidas não significa atraso: o radar dos advogados](https://www.youtube.com/watch?v=RMTTv7vWu3M) — INEMA TIA, 17/11/2026, 16:9
  - [7 sinais de todo golpe, PIX e folga da 6x1 | A semana explicada](https://www.youtube.com/watch?v=4e1HEymk8gI) — INEMA TIA, 15/11/2026, 16:9
  - [Golpista agora espera semanas: os 7 sinais e as regras novas da semana](https://www.youtube.com/watch?v=o-WFTggXQuk) — INEMA TIA, 15/11/2026, 16:9

#### ⚽ futviral

Resumen de lo que dijeron los 10 mayores canales de fútbol: Brasileirão, fútbol europeo, mercado de fichajes y negocios, con sellos (RUMOR, EN NEGOCIACIÓN, CERRADO, POLÉMICA). Los rumores se tratan como rumores y no se incluyen apuestas.

- **Sirve para:** Radar diario de fútbol.
- **Formato:** 9:16 diario + 16:9 largo los fines de semana
- **Avatar:** Sí — Nei comentando (HeyGen)
- **Cómo se activa:** Temporizador: se genera a las 9 h, se publica al mediodía
- **Repositorio:** [github.com/inematds/futviral](https://github.com/inematds/futviral)
- **Ejemplos publicados:**
  - [Corinthians: 50% de risco; Ronaldinho volta e Real reage](https://www.youtube.com/watch?v=tw6__o7UWjI) — Inema Club24, 17/11/2026, 9:16
  - [R$ 131 milhões urgentes no Corinthians: o alerta de Nicola](https://www.youtube.com/watch?v=z7HUrDgc8y0) — Inema Club24, 16/11/2026, 9:16
  - [Flamengo a 2 vitórias do título no Allianz? A semana explicada](https://www.youtube.com/watch?v=aVWqhfVehwA) — Inema Club24, 08/11/2026, 16:9

#### 🧾 contaviral

Resumen de lo que dijeron los 10 mayores canales de contabilidad e impuestos: leyes y resoluciones, Reforma Tributaria, MEI y Simples, impuesto sobre la renta y obligaciones fiscales, con sellos (CAMBIÓ LA REGLA, PROPUESTA, PLAZO, ALERTA).

- **Sirve para:** Radar diario contable y tributario.
- **Formato:** 9:16 diario + 16:9 largo los fines de semana
- **Avatar:** Sí — Nei comentando (HeyGen)
- **Cómo se activa:** Temporizador: se genera a las 10 h, se publica a las 13 h
- **Repositorio:** [github.com/inematds/contaviral](https://github.com/inematds/contaviral)
- **Ejemplos publicados:**
  - [CBS de 11,3%: quem é do Simples escapa? Não é bem assim](https://www.youtube.com/watch?v=3PNcZ7qC_Ug) — INEMA TIA, 10/11/2026, 16:9
  - [Perdão do MEI: quem parcelou pode parar? E o Seletivo só em fevereiro](https://www.youtube.com/watch?v=0EG5d9CgNLo) — INEMA TIA, 09/11/2026, 16:9
  - [CBS a 11,34%? A alíquota que assustou e o que mais mudou na semana](https://www.youtube.com/watch?v=noBpqjKgdNQ) — INEMA TIA, 08/11/2026, 16:9

### Otras líneas y series

#### 🌪️ eventosextremospub (clima)

Convierte alertas de tiempo severo en un video de "sala de crisis": descarga datos públicos (alertas del INMET por municipio, satélite GOES-19, pronóstico de Open-Meteo), lo anima todo en un mapa 3D del sur de Brasil y muestra la fuente de cada cifra.

- **Sirve para:** Clima del día, pronóstico y alertas de la semana.
- **Formato:** 9:16
- **Avatar:** Sí — Nei desde el estudio HeyGen
- **Cómo se activa:** Temporizadores a lo largo del día (Clima 24 h, Pronóstico del Día, Clima del DÍA, alertas)
- **Repositorio:** [github.com/inematds/eventosextremospub](https://github.com/inematds/eventosextremospub)
- **Ejemplos publicados:**
  - [Até 84,6 km/h previstos em Florianópolis quarta 25 · Alerta da semana 18/11 #Shorts](https://www.youtube.com/watch?v=5g49B4ELzq0) — Eventos Extremos INEMA, 18/11/2026, 9:16
  - [Clima do dia: chuva forte e risco de granizo no Sul | 18/11 #Shorts](https://www.youtube.com/watch?v=1da8GN7kCf4) — Eventos Extremos INEMA, 18/11/2026, 9:16
  - [Até 300 mm no oeste do Paraná até 26/11 · Previsão do Dia 18/11 #Shorts](https://www.youtube.com/watch?v=6vSXO3AN_X0) — Eventos Extremos INEMA, 18/11/2026, 9:16

#### 👀 Vigia de canal

Cada día revisa un canal de referencia; si hay un video nuevo, crea un video explicativo inspirado en el contenido, con la voz de Nei, y lo publica directamente. Si no hay video nuevo, no hace nada y nunca repite un video.

- **Sirve para:** Videos explicativos automáticos, sin que nadie los pida, cuando se publica contenido nuevo en la fuente.
- **Formato:** 16:9 + 9:16 (menos de 2 min)
- **Avatar:** Sí — avatar y voz de Nei
- **Cómo se activa:** Temporizador diario a las 14h
- **Repositorio:** repositorio privado
- **Ejemplos publicados:**
  - [Se a sua IA parar amanhã, você para junto: o chefe da Nvidia saiu de repente #shorts](https://www.youtube.com/watch?v=y4c55g72Avo) — INEMA LOOPY, 13/11/2026, 9:16
  - [O chefe da Nvidia saiu: se o seu trabalho depende de uma IA só, você corre o mesmo risco](https://www.youtube.com/watch?v=564ooqUFe_k) — INEMA LOOPY, 13/11/2026, 16:9
  - [Sua IA entrega página com cara de coisa barata? Não é dinheiro, é o jeito de pedir](https://www.youtube.com/watch?v=_lB0nRoOCmA) — INEMA LOOPY, 12/11/2026, 16:9

#### 🏙️ historia-timelapse

Timelapse 3D de la historia de una ciudad: relieve real, edificios de OpenStreetMap que aparecen en el año en que se ocupó el barrio, contador de población del IBGE y tarjetas con el número, la explicación y la fuente.

- **Sirve para:** Historia de ciudades en video; se publica por fases (solo música, narrado, con avatar).
- **Formato:** 16:9
- **Avatar:** Opcional — fase 3 con avatar de Nei
- **Cómo se activa:** Terminal (skill historia-timelapse); cola de publicación
- **Repositorio:** [github.com/inematds/historia-timelapse](https://github.com/inematds/historia-timelapse)
- **Ejemplos publicados:**
  - [Porto Alegre de 1772 a 2024: 252 anos em um timelapse 3D com luz realista](https://www.youtube.com/watch?v=WzPVdaal1OY) — Aventuras INEMA, 24/10/2026, 16:9
  - [O centro de Itaguaí em 3D: da Matriz de 1729 à cidade do futuro](https://www.youtube.com/watch?v=dalR1xWPFlE) — Aventuras INEMA, 23/10/2026, 16:9
  - [Rio de Janeiro de 1500 a 2024: 524 anos de história em timelapse 3D](https://www.youtube.com/watch?v=Ij4KsTN_SB0) — Aventuras INEMA, 23/10/2026, 16:9

#### 🏔️ aventurasinemavideo (Memórias de Aventura)

Transforma artículos reales del archivo de INEMA Aventura (2001 a 2012), con los relatos y las fotos de los propios aventureros, en películas narradas de 1 a 3 minutos: fotos restauradas con movimiento y narración con la voz de Nei.

- **Sirve para:** La serie Memórias de Aventura.
- **Formato:** 16:9
- **Avatar:** No — fotos del archivo + narración
- **Cómo se activa:** Terminal / lote, con publicación en el canal Aventuras INEMA
- **Repositorio:** [github.com/inematds/aventurasinemavideo](https://github.com/inematds/aventurasinemavideo)
- **Ejemplos publicados:**
  - [De jipe, ninguém fica para trás | Memórias de Aventura #216](https://www.youtube.com/watch?v=4F3b26cdOoY) — Aventuras INEMA, 18/11/2026, 16:9
  - [8.500 km em família pelos Andes e pelo Dakar 2009 | Memórias de Aventura #215](https://www.youtube.com/watch?v=uEm8cUZ19r0) — Aventuras INEMA, 18/11/2026, 16:9
  - [Rumo ao Atacama: moto sem bomba e amigos na estrada | Memórias de Aventura #214](https://www.youtube.com/watch?v=RPIzyb7dkyw) — Aventuras INEMA, 18/11/2026, 16:9

#### 🔥 gitbombando

Cada día crea el reel "Bombando no GitHub": los 10 proyectos que más ganaron estrellas, en cuenta regresiva, con tarjeta, foto del propietario, una explicación sencilla en portugués y el número de estrellas. También genera dos carruseles.

- **Sirve para:** Novedades de GitHub Trending en 1 minuto.
- **Formato:** 9:16
- **Avatar:** Sí — avatar de Nei (HeyGen)
- **Cómo se activa:** Temporizador: genera a las 9h y publica a las 11h
- **Repositorio:** [github.com/inematds/gitbombando](https://github.com/inematds/gitbombando)
- **Ejemplos publicados:**
  - [O Google perdeu o topo do GitHub: Univer dispara com +1.878 estrelas em um dia #Shorts](https://www.youtube.com/watch?v=2sGVu3XLxis) — INEMA Tec, 16/11/2026, 9:16
  - [13.660 estrelas em 7 dias: a Meta abriu o kit de 13 mil apps e lidera o GitHub #Shorts](https://www.youtube.com/watch?v=ppmMYIpofAQ) — INEMA Tec, 15/11/2026, 9:16
  - [Google dispara no GitHub: +1.875 estrelas em um dia e OpenAI no pódio #Shorts](https://www.youtube.com/watch?v=AaNCUHd_jsE) — INEMA Tec, 15/11/2026, 9:16

### Video hecho con código (sin cámara)

#### 💻 video-codigo

Skill para Claude Code y Codex en la que cada cuadro se escribe con código (HTML, Canvas o SVG) y se convierte en MP4. La voz, si la hay, se genera en la computadora y cada imagen aparece en el momento de la palabra.

- **Sirve para:** Lanzamiento, anuncio, video explicativo o película de producto sin cámara ni editor.
- **Formato:** 16:9 y 9:16 del mismo proyecto
- **Avatar:** No (rostro opcional, hasta media pantalla)
- **Cómo se activa:** Terminal (skill en Claude Code o Codex)
- **Repositorio:** [github.com/inematds/video-codigo](https://github.com/inematds/video-codigo)
- **Ejemplos publicados:**
  - [Lead que espera esfria: do WhatsApp à venda em 1 minuto, feito com código #Shorts](https://www.youtube.com/watch?v=4ILX66Hddtk) — INEMA FTD, 06/11/2026, 9:16
  - [Do WhatsApp à venda: filme de produto feito 100% com código](https://www.youtube.com/watch?v=tWv1mEIK62c) — INEMA FTD, 06/11/2026, 16:9
- Por ahora, solo se encontraron 2 ejemplos en el historial.

#### 🪐 reel-ciencia-3d

Kit con una skill para Claude Code que transforma una pregunta "¿Y si…?" en un reel de ciencia de unos 60 segundos, hecho solo con código (HyperFrames y Three.js), con la fuente de cada número y voz local.

- **Sirve para:** Divulgación científica en videos cortos, sin errores en los números.
- **Formato:** 9:16 (~60 s)
- **Avatar:** No
- **Cómo se activa:** Terminal (skill en Claude Code)
- **Repositorio:** [github.com/inematds/reel-ciencia-3d](https://github.com/inematds/reel-ciencia-3d)
- **Ejemplos publicados:**
  - [E se o Sol sumisse agora? Animação 3D feita só com código](https://www.youtube.com/watch?v=FDtJim4xHjY) — INEMA FTD, 06/11/2026, 9:16
  - [E se a Lua sumisse? Animação 3D feita só com código](https://www.youtube.com/watch?v=nUsGrdZ-8MY) — INEMA FTD, 06/11/2026, 9:16
  - [E se a Terra não tivesse inclinação? Animação 3D feita só com código](https://www.youtube.com/watch?v=BmSeV6r0FdQ) — INEMA FTD, 06/11/2026, 9:16

#### 🧩 como-funciona-3d

Convierte un guion en una película 3D de dibujos animados que desarma un objeto y muestra lo que hay dentro. Las piezas se arman con código y cada una entra en la pantalla cuando la narración dice su nombre, sin generador de video con IA.

- **Sirve para:** Explicar cómo funciona algo por dentro: un dron, una linterna, tu producto.
- **Formato:** 9:16
- **Avatar:** No
- **Cómo se activa:** Terminal (pedido listo para pegar en Claude Code o Codex)
- **Repositorio:** [github.com/inematds/como-funciona-3d](https://github.com/inematds/como-funciona-3d)
- Aún sin video publicado en YouTube por este motor; la película completa del dron (2 min 3 s) está en la guía del proyecto.

#### 🧸 turma-3d

Transforma una frase de historia en un corto 3D vertical de unos 30 segundos, con el mismo grupo de muñecos de juguete en todos los episodios. Los muñecos, los cuartos y los gráficos (sello DIA N, globo de mensaje, subtítulo) se arman por código, y cada escena entra cuando la narración dice la palabra, sin generador de video con IA.

- **Sirve para:** Serie de historias cortas con personajes fijos: un hábito que cambia en un día, una regla de la escuela, la mascota de tu marca.
- **Formato:** 9:16
- **Avatar:** No
- **Cómo se activa:** Terminal (pedido listo para pegar en Claude Code o Codex)
- **Repositorio:** [github.com/inematds/turma-3d](https://github.com/inematds/turma-3d)
- El episodio de ejemplo (O café da manhã, 33 s) está en la guía del proyecto y sale como Short en lives3.

#### 🎙️ video-sem-rosto

Kit que enseña a Claude Code a crear explicativos horizontales sin grabar nada: voz clonada generada en el computador, la página real del sitio, imágenes 3D y subtítulos sincronizados.

- **Sirve para:** Explicar una herramienta, un repositorio o una novedad sin aparecer en cámara.
- **Formato:** 16:9
- **Avatar:** No
- **Cómo se activa:** Terminal (skill en Claude Code)
- **Repositorio:** [github.com/inematds/video-sem-rosto](https://github.com/inematds/video-sem-rosto)
- Todavía no hay videos publicados en YouTube con este motor; los videos de demostración están en la guía del proyecto.

#### 🎓 videos-cursos-inema

Motor que convierte un curso INEMA (sitio estático) en una serie de videos narrados y animados, con tres partes seleccionables: landing, un video por ruta de aprendizaje y una clase completa por módulo.

- **Sirve para:** Videos promocionales y clases de un curso.
- **Formato:** 16:9 (y 9:16 con --vertical)
- **Avatar:** No — narración con voz clonada local
- **Cómo se activa:** Terminal (skill videos-cursos-inema)
- **Repositorio:** [github.com/inematds/videos-cursos-inema](https://github.com/inematds/videos-cursos-inema)
- No aparece ningún video de este motor en el historial de publicaciones; la guía del proyecto muestra el ejemplo del curso FEP.

### Apoyo

#### 🔊 inemavox

Suite de voz con IA local que todos los motores usan por debajo: descarga videos, transcribe, genera voz (TTS), dobla y corta, con los modelos ejecutándose en la tarjeta gráfica, sin costo de API.

- **Sirve para:** Voz, transcripción, descarga y música/efectos para los otros motores.
- **Cómo se activa:** Terminal (scripts) o API local
- **Repositorio:** [github.com/inematds/inemavox](https://github.com/inematds/inemavox)
- Motor de apoyo: no publica videos propios.

## El proceso, de principio a fin

🧠 = sesión con Nei · ⚙️ = script (sin gastar tokens) · 🤖 = `claude -p`

1. 🧠 Motor nuevo o cambio de texto: edita `catalogo.json` (texto en PT, regla que identifica los videos, `excluir`/`fixar`).
2. ⚙️ `python3 traduzir.py` — traduce a EN/ES solo las claves nuevas, mediante el traductor central `inema-traduz`, y guarda `i18n/en.json` y `i18n/es.json`.
3. ⚙️ `python3 atualizar-exemplos.py` — lee el historial de yt-pubx (`~/.local/share/yt-pubx/historico.jsonl`) y, si existe, el registro de producciones (separa explicavideo de refazvideo); elige hasta 3 videos públicos, recientes y variados por motor y guarda `motores.json`.
4. ⚙️ El mismo comando ejecuta `python3 gerar.py`, que vuelve a generar `README.md`, `README.en.md`, `README.es.md` y `guia/index.html`, `guia/en/`, `guia/es/` a partir de `motores.json`.
5. 🧠 Revisa la página y el README; `git push`. GitHub Pages (Actions) publica desde la rama `main`.

Fuera de la máquina que publica los videos no existe el historial de yt-pubx: el script avisa, mantiene los ejemplos que ya están en `motores.json` y solo aplica los textos nuevos. Los ejemplos no se vuelven a verificar en YouTube: el script solo lee archivos locales. Un video rechazado o reemplazado se agrega a `excluir` en `catalogo.json`.

## Archivos

| | |
|---|---|
| `catalogo.json` | fuente editada a mano: textos de los motores, canales, reglas de identificación |
| `motores.json` | datos del índice generados por el script (motores + ejemplos) |
| `atualizar-exemplos.py` | vuelve a leer el historial y genera motores.json |
| `gerar.py` | genera los READMEs y la guía a partir de motores.json |
| `traduzir.py` | traduce los textos nuevos a EN/ES (inema-traduz) |
| `i18n/` | textos de la página y de los motores en PT, EN y ES |

## Licencia

MIT. Proyecto de [INEMA.CLUB](https://inema.club).

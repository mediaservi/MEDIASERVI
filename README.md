# MEDIASERVI

**Versión actual: v1.1** · historial en [`CHANGELOG.md`](CHANGELOG.md)

## Cambios de la versión actual (v1.1 · 06-12-2026)
- **Catalán en toda la web** (decisión de Josep del 06-12-2026: todas las webs y apps en ES/EN/CA): portada, museo, terminal, pantalla holográfica, favoritos, cómo llegar, pestañas, KLUB, aviso legal (`assets/aviso.js`) y accesos directos (`assets/accesos.js`). El selector de idioma tiene ya Español, English y Català.
- **El idioma viaja entre las webs:** se lee `?lang=es|en|ca` al cargar, por encima de lo guardado (`ms-lang`) y de la zona horaria; sin `?lang` ni elección guardada, un navegador en catalán (Cataluña, Baleares, Valencia o Andorra) abre en catalán. Los enlaces a AVHUB y a las apps (`avhub.`, `screens.`, `systems.`, `adposter.`, `vjshow.`, `msgame.mediaservi.com`) llevan `?lang=<idioma actual>`, también los de la pantalla holográfica del museo y los de ACCESOS DIRECTOS (la dirección que se lee y se copia sigue limpia). El KLUB abre en el idioma de la web.
- **Cuenta atrás de AVHUB con hora fija de Madrid** (07-05-2027 00:00 CEST): la misma en cualquier huso horario.
- **`sitemap.xml`** con las dos páginas de prensa (`premsa/wonderwalk/` y `premsa/meviland/`).
- Pie con «MEDIASERVI v1.1»; scripts comunes con `?v=1.1`.

**[mediaservi.com](https://mediaservi.com)** — web de MEDIASERVI (Barcelona): proyectos audiovisuales, pantallas LED, gaming y experiencias.

Una web de una sola pantalla, en español, inglés y catalán, con portada, museo digital en 3D, parques temáticos y experiencias favoritas, redes de contacto y cómo llegar (solo con cita previa).

## Accesos directos (27-11-2026)
En el pie, junto a «Aviso legal», el enlace **ACCESOS DIRECTOS** abre una ventana con la dirección de esta web (resaltada, «Estás aquí»), la de la portada AVHUB y la de cada app: SCREENS, SYSTEMS, ADPOSTER, VJSHOW y MSGAME. Cada línea lleva el nombre (abre la web), la dirección entera para leerla o dictarla y un botón COPIAR. Va en el idioma de la web (en catalán si el navegador lo está); `mediaservi.com/#accesos` la abre directamente. Código en `assets/accesos.js`. Probada en TV, ordenador, tablet y móvil vertical y horizontal; en móviles estrechos el pie aprieta la interletra para que quepa entero.

## Enlace directo al cine del KLUB (03-12-2026)
`mediaservi.com/klub/#vip` abre la página del KLUB con el pase VIP dorado ya en pantalla, con su polvo de estrellas y el texto «TOCA PARA ENTRAR» («TAP TO ENTER» en inglés). Al tocarlo suena el premio, cae el telón y empieza el vídeo. El toque hace falta porque, sin él, el navegador no deja que el vídeo suene. Sin `#vip`, la página funciona como siempre: el cine secreto se abre manteniendo pulsado el logo 4 segundos.

## Móvil (03-12-2026)
- Los números de las pestañas de abajo (01–05) van en letra monoespaciada nítida en el móvil; la de puntos se emborronaba a ese tamaño. La web ya no deja que el móvil agrande la letra por su cuenta, y el pie se ajusta para no cortarse.
- Mevi vuelve a pasear en el móvil aunque no haya hueco junto a la cuenta atrás (ver «Mevi 3D»).

## Sala de premsa (03-12-2026)
Dos páginas de prensa en catalán, una por juego, con su dossier en PDF (A4) para descargar:
- `premsa/wonderwalk/`: WONDERWALK, el paseo mágico por el castillo de Cardona y la leyenda de Adalés.
- `premsa/meviland/`: MEVILAND, el parque mágico de Mevi inspirado en el castillo de Montsoriu.

Cada página lleva la nota de prensa, la ficha del juego, la inspiración, los personajes con retrato, las capturas en alta resolución (se abren a tamaño completo), el contacto de prensa y el botón «Juga-hi ara», que abre el juego en catalán (`?lang=ca`). Estilo común en `premsa/premsa.css`; las imágenes van en `img/` (`.webp` para la web, `.jpg` en 2560 px para descargar, `-p.jpg` para el PDF). Probadas en ordenador, tablet y móvil vertical y horizontal, sin nada que se desborde. Nuevo tipo de letra: Dancing Script (OFL, ver `assets/fonts/LICENCIAS.md`).

## Aviso legal

Web personal, gratuita y sin publicidad ni ingresos. Aviso legal en [`LEGAL.md`](LEGAL.md), garantías y responsabilidad en [`DISCLAIMER.md`](DISCLAIMER.md), privacidad en [`PRIVACY.md`](PRIVACY.md) y cookies en [`COOKIES.md`](COOKIES.md). Los tipos de letra y three.js se sirven desde este repositorio (`assets/fonts`, `assets/lib`). El enlace «Aviso legal» está en el pie de todas las páginas (portada y `klub/`) y abre un resumen en una ventana de la propia web (`assets/aviso.js`), con enlaces a los cuatro documentos.

## Icono

Icono de pestaña y de app: el isotipo original de la app, con su color. El icono en estilo de placa de noviembre de 2026 se retiró el 29-11-2026 por decisión de Josep.

## Mevi 3D

**Noviembre 2026 · Mevi nueva:** regenerada en alta calidad (Meshy 7.1 desde su imagen oficial, rig de Mixamo, pelo azul marino) con la cara lisa. Los ojos y la boca los pone la web desde una hoja de expresiones (`assets/3d/caras.png`, con `assets/mevicara.js`, el mismo sistema que MSGAME): parpadea cada pocos segundos y, cuando está contenta, pone ojos felices.

**05-12-2026 · Mevi con personalidad:** el modelo lleva ya los mismos 23 movimientos que en MSGAME (los siete de siempre más asentir, tímida, aburrida, aplaudir, emoción, contenta, reír, mirar alrededor, triste, negar, dudar, bailar, sorpresa, hablar dos veces y cambiar el peso de pierna), copiados sobre el modelo pulido de la web (1,2 MB). Ya no repite siempre lo mismo:
- Saca los gestos de una «bolsa» por escena, sin repetir hasta agotarla y nunca dos iguales seguidos.
- Cada gesto pone su cara: ojos felices al reír, bailar o aplaudir; ojos y boca de sorpresa al sorprenderse; mueve la boca cuando habla.
- Mientras espera no se queda congelada: a veces cambia el peso de pierna, asiente o mira alrededor. Cada paseo va a un ritmo algo distinto, con los pasos acompasados.
- Si nadie toca nada en 25 segundos, se aburre (aburrida, mira, duda, tímida). Cuando el visitante vuelve a mover el ratón o el dedo, se sorprende y le saluda.
- Reacciona al momento al pasar el ratón: en CONECTA señala la red por la que pasas (y se pone tímida si pasas por ella); en el MUSEO se emociona o se sorprende.
- En CONECTA «te cuenta» las redes hablando, señala, invita, asiente y saluda de frente.

La mascota Mevi está en 3D y animada (`assets/mevi3d.js` y `assets/3d/mevi.glb`). Antes eran siete animaciones: reposo, andar, señalar, invitar, saludar, contenta («happy») y saltar. Antes de publicarla se pule:
- La textura queda en pocos colores lisos (traje, guantes, pelo y cinturón), sin manchitas sueltas, y la piel va suavizada.
- Las normales de la malla van suavizadas, para que la luz no marque los pliegues y bultos que deja la generación 3D. Sale en tres sitios:
- **INICIO, en ordenador y tablet**: camina sobre la línea que separa las pestañas, de punta a punta. A la ida (de izquierda a derecha) pasa por delante de la cuenta atrás y de la etiqueta de WhatsApp. A la vuelta salta por encima de la etiqueta de WhatsApp: se agacha para coger impulso, sale estirada y amortigua al caer. Después pasa por detrás de la cuenta atrás. En cada pasada se para dos veces a medio camino, y otra al final, a saludar, señalar, invitar o bailar contenta.
- **INICIO, en móvil**: en vertical pasea junto a la cuenta atrás o justo debajo. Si ahí no cabe (móviles bajos, barra del navegador, letra grande del sistema), pasea sobre la línea de las pestañas, como en el ordenador. En horizontal no hay hueco y no sale.
- **CONECTA**: ocupa el lugar de la imagen fija. Mira hacia las redes, las señala y saluda de vez en cuando.
- **MUSEO DIGITAL**: en la esquina inferior izquierda, baila contenta («happy») para llamar la atención y a veces saluda. Al tocarla se abre el terminal.

Cada escena solo se dibuja mientras su sección está en pantalla. Si el navegador no tiene WebGL, se queda la imagen fija (`assets/img/mevi.webp`). Las animaciones son de Mixamo (Adobe), sobre el modelo propio de Mevi. La textura se carga sin mipmaps para que no salgan rayitas entre los trozos.

## Museo digital

El tótem del museo abre un terminal con estas opciones, por este orden: HISTORIA DEL VIDEOJUEGO (LÍNEA DE TIEMPO) (lámina propia), MDV APP (en pantalla, «APP DEL MUSEO DEL VIDEOJUEGO»: la app MDV Hardware, se abre en Google Play), POSTERS CINE y POSTERS KLUB (cartelerías, solo para verlas dentro de la pantalla del museo, sin enlace de salida; se sirven desde Netlify, `msp-theater.netlify.app` y `msp-klub.netlify.app`; su copia privada está en GitHub), MSGAME, VJSHOW, SCREENS, SYSTEMS, ADPOSTER, AVHUB, GAME HISTORY (biblioteca digital externa; su botón lleva el logo de la Video Game History Foundation, que es suyo y aquí solo identifica el enlace) y WhatsApp. Cada botón lleva su miniatura (`assets/img/mini/`) o una pantalla dibujada.

## Lámina «Historia del videojuego»

La lámina del museo (`assets/img/historia-videojuego-es.webp` y `-en.webp`) y su paso por la pantalla central (`assets/video/museo.*`) son un dibujo propio: iconos originales, sin fotografías ni logotipos de terceros. Los nombres citados pertenecen a sus titulares y se mencionan solo como referencia histórica.

## Sin caché
Desde el 18-11-2026, las páginas llevan las etiquetas equivalentes a `Cache-Control: no-cache, no-store, must-revalidate`. La web no tiene service worker; GitHub Pages no admite cabeceras propias.

## Visibilidad (SEO) y contador anónimo

**24-11-2026 · rama `mk-web`:** descripción con llamada a la acción, `og:locale`, `og:image:alt`, `twitter:site` y `twitter:image:alt`; datos estructurados schema.org (JSON-LD: Organization, Person y WebSite, con las redes y las apps de la familia); `robots.txt` deja fuera `klub/` (privada) y `sitemap.xml` con fecha al día; retrato de la portada con texto alternativo y prioridad de carga. Sin cambios de diseño.

**Contador de visitas anónimo y sin cookies.** Al final de `index.html` hay un script mínimo que, al abrir la página, manda al panel AVHUB ADMIN (Google Apps Script) solo el sitio, la página, `utm_source`/`utm_campaign`/`utm_content` y el dominio de procedencia. Sin cookies (la petición sale con `credentials: 'omit'`), sin identificadores y sin guardar nada en el navegador; respeta «Do Not Track» y «Global Privacy Control». **Activo desde el 24-11-2026:** el panel solo guarda recuentos por día (24 meses) y los muestra en su pestaña ANALÍTICA. Detalle en [`PRIVACY.md`](PRIVACY.md).

Enlaces de campaña: las etiquetas UTM van solo en los enlaces publicados fuera (LinkedIn, correo, QR impresos), nunca en los enlaces entre mediaservi.com, AVHUB y las apps. Ejemplo: `https://avhub.mediaservi.com/?utm_source=linkedin&utm_campaign=lanzamiento&utm_content=post1`.

# Ensamble

Un reproductor de música para Windows, hecho en Rust nativo: sin navegador por dentro, sin HTML y sin JavaScript.

![La letra se enciende en neón, palabra por palabra, mientras suena la canción](docs/letra.gif)

**Versión 0.9.5, en desarrollo.** Se usa a diario, pero todavía cambia y hay cosas sin probar. Aquí solo está la presentación: el código y el instalador todavía no están publicados.

> Todo lo que se ve es la aplicación real. Las canciones, los versos y las portadas son inventados, menos «nuts», de Lil Peep, que aparece sonando en Inicio. Los GIF no llevan sonido.

## Así se ve

### Inicio

Lo que suena, con ondas que se mueven, y mezclas hechas con tu propia música.

![Inicio con una canción sonando](docs/inicio.gif)

### La letra, palabra por palabra

Se ilumina mientras suena la canción. Puedes tocar un verso para saltar a él, ver la pronunciación o la traducción y elegir entre 12 animaciones. La de arriba es Neón, con un color para cada palabra; esta es Suave:

![Reproductor con la letra al lado](docs/letra.png)

### Karaoke

Un verso a la vez, en grande, con un botón para bajar la voz.

![Karaoke con un verso en grande que se enciende](docs/karaoke.gif)

### Audio 3D para audífonos

Arrastras la música alrededor de tu cabeza y eliges el lugar: estudio, sala, concierto o aire libre.

![Audio 3D con las bocinas virtuales](docs/audio-3d.png)

### Ecualizador

Diez bandas, ajustes ya preparados y un modo inteligente que corrige un poco cada canción.

![Ecualizador de 10 bandas](docs/sonido.png)

### Tu música, clara u oscura

| Inicio en claro | Canciones |
|---|---|
| ![Inicio en modo claro](docs/claro.png) | ![Lista de canciones](docs/canciones.png) |

| Apariencia | Tema Minimalista |
|---|---|
| ![Ajustes de apariencia](docs/apariencia.png) | ![Un álbum en el tema Minimalista](docs/minimalista.png) |

### Mini reproductor

Flota sobre las demás ventanas. Hay seis estilos:

![Los seis estilos del mini reproductor](docs/mini.png)

### Tarjetas de letra

Eliges hasta seis versos y sale una imagen para guardar o copiar.

![Crear una tarjeta con un trozo de la letra](docs/tarjeta.png)

## Lo que hace

| | |
|---|---|
| **Tu música** | Carpetas del PC, álbumes, artistas, favoritas, listas, cola y búsqueda sin acentos |
| **Formatos** | MP3, FLAC, M4A, OGG, WAV, AIFF y ALAC. Opus, WMA, WebM y MKV, si tu Windows sabe abrirlos |
| **Letra** | Sincronizada por palabra, pronunciación, traducción, 12 animaciones, karaoke y letra flotante |
| **Sonido** | Ecualizador de 10 bandas, audio 3D para audífonos, volumen parejo, fundido entre canciones, velocidad y tono |
| **Aspecto** | Claro y oscuro, tres temas (Ensamble, Minimalista y Miku) y mini reproductor con seis estilos |
| **Windows** | Teclas multimedia, barra de tareas, atajos globales y modo juego |
| **Conexiones** | Navidrome y otros Subsonic, Jellyfin, listas M3U, GitHub, Spotify (tus listas), ListenBrainz y Discord |
| **Extras** | Resumen de lo que escuchas, tarjetas de letra, Estudio para creadores y enlace con el teléfono |
| **Idiomas** | Español, inglés y portugués |

La lista detallada, etapa por etapa, está en [FUNCIONES.md](FUNCIONES.md). Son notas de trabajo: nombran archivos que no están publicados.

## Lo que conviene saber

**YouTube Music.** Si no tienes una canción, Ensamble puede buscarla y reproducirla desde ahí. **Las condiciones de YouTube no lo permiten.** Para lograrlo, Ensamble se presenta como otras aplicaciones; si una recibe un rechazo, prueba con otra, y si todas lo reciben, descansa de 1 a 15 minutos. No entra con ninguna cuenta, no está pensada para abrir lo que es solo para Premium y no muestra los anuncios de YouTube. Puede dejar de funcionar cualquier día.

**Si no quieres usar YouTube,** apaga en Ajustes «Canciones completas en Explorar» y «Reproducción automática», y no busques canciones en internet. Tu propia música sigue igual.

**Privacidad.** No lleva telemetría ni anuncios. Como el código aún no está publicado, de momento no puedes comprobarlo por tu cuenta. Sí habla con internet para buscar letras, portadas y canciones: mira [Qué sale de tu PC](#qué-sale-de-tu-pc).

**Instalador sin firmar.** Cuando se publique, Windows avisará de «editor desconocido» mientras no haya un certificado.

## Rendimiento

Medido el 24 de diciembre de 2026 en un equipo modesto: Intel i3-N305, gráfica integrada y 8 GB de RAM.

| Situación | Procesador | RAM en uso |
|---|---|---|
| Abierta, sin música | 0,1 a 0,4 % | unos 230 MB |
| Minimizada, sin música | 0,1 a 0,2 % | unos 225 MB |
| Sonando, con el reproductor abierto | 0,9 a 1,2 % | 225 a 240 MB |
| Sonando, con el mini reproductor | 1,3 % | unos 230 MB |
| **Sonando, en modo juego** | **0,7 %** | **unos 20 MB** |

- **Modo juego:** se activa solo cuando otro programa ocupa toda la pantalla. Ensamble deja de animar y devuelve la memoria que no usa. Windows le sigue reservando unos 165 MB, que puede pasar al disco. Con el modo apagado, en la misma situación, usaba un 1,05 % de procesador y 225 MB.
- **Arranque:** la ventana se dibuja entre 0,7 y 1,2 segundos después de abrirla.
- **Biblioteca grande:** leyó 3000 canciones por primera vez en unos 5 segundos. Después, en reposo, ocupaba lo mismo que con 16.
- **Ocho minutos sonando:** la memoria reservada subió 16 MB en el primer minuto y luego se mantuvo estable.
- **Tamaño:** la aplicación pesa unos 43 MB y el instalador, 34 MB.

**Lo que se puede mejorar**

- Con el reproductor abierto y sonando, la gráfica integrada trabajó alrededor de un 20 %. En reposo baja a 0 %.
- Minimizar apenas libera RAM.

**Hasta dónde valen estas cifras**

Son medidas cortas, de unos 12 segundos, en un solo equipo y con otros programas abiertos. Las 3000 canciones eran archivos de prueba muy pequeños, así que una biblioteca real tardará más en leerse. El modo juego se probó con una ventana a pantalla completa, no con un juego: no se sabe cuántos FPS se ganan. Tampoco se han medido la batería ni varias horas seguidas. Una corrección: antes aquí ponía «con la letra a la vista», pero la canción de prueba pudo no tener letra; esa medida está pendiente de repetir.

## Lo último que se arregló

Del 24 y 25 de diciembre de 2026, lo que más se nota:

- **Bluetooth en modo llamada:** ya no sale ruido con los realces de agudos.
- **En pausa:** una canción sin portada hacía que la ventana se redibujara sin parar. Ya no.
- **La cola:** aguanta canciones repetidas, y no se borra si al abrir falta el disco de la música.
- **Cambios de canción:** si eliges otra mientras una se está abriendo, la primera ya no entra encima.
- **Letras `.lrc`:** los acentos salen bien aunque el archivo sea antiguo, y el ajuste de tiempo mueve también las palabras.
- **Servidor de Ensamble:** una canción que no se puede descargar se salta, en vez de detener la cola. Cerrar sesión es inmediato.
- **Sin internet al abrir:** el catálogo, las favoritas y la sesión se vuelven a pedir solos.

**Fallos que se conocen y siguen ahí:**

- Al abrir Ensamble, el fondo con los colores de la portada a veces se queda negro hasta que cambia la canción.
- A veces NetEase da la letra de otra canción con el mismo título.
- Los enlaces cortos de Deezer y Spotify no se reconocen.

## Lo que no hace

- No funciona en Mac ni en Linux. Solo se ha probado en Windows 11.
- No reproduce Spotify: solo trae los nombres de tus listas y busca esas canciones en otro lado.
- No manda música a AirPlay ni a Chromecast.
- No tiene salas para escuchar en grupo, Last.fm ni podcasts.
- No reconoce canciones por el micrófono.
- No se actualiza sola.
- No quita la voz a la perfección en el karaoke: la baja, y el resultado depende de la grabación.

## Confirmado en uso real

Ya se usaron de verdad, fuera de las pruebas automáticas:

- El enlace con un teléfono real.
- La canción que suena, a la vista en Discord.
- El audio 3D con audífonos.

## Hecho, pero sin confirmar

Está programado, pero falta probarlo de verdad:

- Entrar con una cuenta real de Spotify y de ListenBrainz.
- Publicar desde el Estudio con una cuenta real.
- Enviar un comentario desde la aplicación.
- El ecualizador inteligente se revisó con mediciones; falta la opinión de más oídos.

**La cuenta de Google** necesita una llave propia de la aplicación. En una versión hecha sin ella, ese botón avisa de que no puede conectarse.

## Qué sale de tu PC

| Cuándo | Qué se envía | A quién |
|---|---|---|
| Al buscar una letra | Título, artista, álbum y duración | Ensamble, Better Lyrics, KuGou, LRCLIB y NetEase |
| Al traducir o pronunciar una letra | El texto de la letra | Google |
| Al buscar portadas y vídeos cortos | Título, artista y álbum | Apple |
| Al explorar o pedir canciones parecidas | Lo que buscas y los artistas | Deezer, Apple, NetEase y YouTube Music |
| Si usas una cuenta de Ensamble | Tus datos de acceso y lo que publiques | `ensamble.kazvio.com` |
| Si conectas otro servicio | Lo que ese servicio necesita | Spotify, Google, ListenBrainz o tu propio servidor |
| Con Discord abierto | La canción que suena | Discord |

Como en cualquier conexión, cada servicio ve también tu dirección IP. Las fuentes de letras, las portadas de Apple y Discord se apagan en Ajustes.

Tu historial y tu resumen se guardan en tu PC. La sesión y los accesos a otros servidores se guardan cifrados con tu usuario de Windows.

## Pruebas

El 24 de diciembre de 2026 pasaron 189 pruebas automáticas y ninguna falló. Otras 34 se omiten porque piden internet, archivos reales o que alguien mire el resultado.

## Dibujos y créditos

El tema Miku usa dibujos de otras personas, publicados en piapro:

| Dibujo | Autor |
|---|---|
| [下ケ戸式初音ミクV6 立ち絵](https://piapro.jp/t/sJGg) | 下ケ戸 |
| [Sky！](https://piapro.jp/t/lh9G) y [snow time](https://piapro.jp/t/QmlK) | mikan |
| [希望が溢れる](https://piapro.jp/t/wjeu) | しゅいそ |
| [初音ミクV6](https://piapro.jp/t/MFtv) | もにた |
| [初音ミクV6かわいい](https://piapro.jp/t/B3eJ) | ミナ兎 |

Hatsune Miku (初音ミク) es un personaje de Crypton Future Media, INC., usado según la [Piapro Character License](https://piapro.jp/license/pcl/summary), sin fines de lucro. **Estos dibujos no son de Ensamble.** No están en este repositorio: los enlaces llevan a la página de cada autor.

Ensamble no es un producto oficial de Crypton, YouTube, Google, Apple, Spotify, Deezer, Discord ni de ningún otro servicio mencionado.

## Licencia

Todavía no se ha elegido una. Mientras tanto, no hay permiso general para copiar, modificar o redistribuir lo que hay aquí.

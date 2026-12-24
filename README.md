# Ensamble

Un reproductor de música para Windows, hecho en Rust nativo: sin navegador por dentro, sin HTML y sin JavaScript.

**Versión 0.9.5, en desarrollo.** Se usa a diario, pero todavía cambia y hay cosas sin probar. Aquí abajo está lo que hace, lo que no hace y lo que conviene saber antes de usarlo.

![Pantalla de inicio](docs/inicio.png)

> Las capturas usan canciones, artistas y portadas inventados.

## La charla

*Una conversación inventada entre Nico, que pregunta, y Lilia, la mascota de Ensamble, que contesta. No son opiniones de usuarios reales.*

**Nico:** A ver, ¿otro reproductor de música? ¿Qué tiene este?

**Lilia:** Toca la música que ya tienes en tu PC, con letra que se ilumina palabra por palabra, karaoke, ecualizador, audio 3D para audífonos y un mini reproductor. Y es nativo: no lleva un navegador escondido.

**Nico:** ¿Con qué archivos puede?

**Lilia:** MP3, FLAC, M4A, OGG, WAV, AIFF y ALAC los lee por su cuenta. Opus, WMA, WebM y MKV los lee con ayuda de Windows, así que dependen de lo que tu Windows sepa abrir.

**Nico:** ¿Y si no tengo la canción?

**Lilia:** Puede buscarla en YouTube Music y reproducirla. Pero eso te lo cuento sin adornos: **las condiciones de YouTube no lo permiten**, y para lograrlo Ensamble se presenta ante YouTube como si fuera otra aplicación. Puede dejar de funcionar cualquier día.

**Nico:** Uf. ¿Y si no quiero eso?

**Lilia:** En Ajustes puedes apagar «Canciones completas en Explorar» y «Reproducción automática». Si además no buscas canciones en internet, te quedas con tu propia música.

**Nico:** ¿Se salta los pagos de YouTube?

**Lilia:** No entra con ninguna cuenta ni está pensada para abrir lo que es solo para Premium. Pero insiste: si YouTube no le da la canción, se vuelve a presentar como otras aplicaciones distintas, una tras otra. Si todas reciben un rechazo, descansa de 1 a 15 minutos. Tampoco ves los anuncios de YouTube, y eso también va contra sus condiciones.

**Nico:** ¿Me espía?

**Lilia:** No encontrarás telemetría ni anuncios en el código. Pero sí habla con internet para buscar letras, portadas y canciones. La lista completa está en [Qué sale de tu PC](#qué-sale-de-tu-pc).

**Nico:** ¿Funciona en Mac o Linux?

**Lilia:** No. Usa muchas piezas propias de Windows, y solo se ha probado en Windows 11.

**Nico:** Al instalarlo, Windows me va a decir «editor desconocido», ¿verdad?

**Lilia:** Sí. El instalador todavía no está firmado, porque eso requiere un certificado. Si no te da confianza, el código está aquí: léelo y compílalo tú.

**Nico:** ¿Y está terminado?

**Lilia:** No. Hay funciones hechas que nadie ha probado aún con una cuenta o un aparato real. Están en [Hecho, pero sin confirmar](#hecho-pero-sin-confirmar).

**Nico:** Gracias por no venderme humo.

**Lilia:** Mejor que lo sepas por mí que por un error.

## Lo que hace

| | |
|---|---|
| **Tu música** | Carpetas del PC, álbumes, artistas, favoritas, listas, cola y búsqueda sin acentos |
| **Letra** | Sincronizada por palabra, pronunciación, traducción, 12 animaciones, karaoke y letra flotante |
| **Sonido** | Ecualizador de 10 bandas, audio 3D para audífonos, volumen parejo, fundido entre canciones, velocidad y tono |
| **Aspecto** | Claro y oscuro, tres temas (Ensamble, Minimalista y Miku) y mini reproductor con seis estilos |
| **Windows** | Teclas multimedia, barra de tareas, atajos globales y modo juego |
| **Conexiones** | Navidrome y otros Subsonic, Jellyfin, listas M3U, GitHub, Spotify (tus listas), ListenBrainz y Discord |
| **Extras** | Resumen de lo que escuchas, tarjetas de letra, Estudio para creadores y enlace con el teléfono |
| **Idiomas** | Español, inglés y portugués |

![Reproductor con letra](docs/letra.png)

![Ecualizador de 10 bandas](docs/sonido.png)

La lista detallada, etapa por etapa, está en [FUNCIONES.md](FUNCIONES.md).

## Lo que no hace

- No funciona en Mac ni en Linux.
- No reproduce Spotify: solo trae los nombres de tus listas y busca esas canciones en otro lado.
- No manda música a AirPlay ni a Chromecast.
- No tiene salas para escuchar en grupo, Last.fm ni podcasts.
- No reconoce canciones por el micrófono.
- No se actualiza sola.
- No quita la voz a la perfección en el karaoke: la baja, y el resultado depende de la grabación.

## Hecho, pero sin confirmar

Está programado, pero falta probarlo de verdad:

- El enlace con un teléfono real.
- Entrar con una cuenta real de Spotify y de ListenBrainz.
- Verlo dentro de Discord.
- Publicar desde el Estudio con una cuenta real.
- Enviar un comentario desde la aplicación.
- El audio 3D y el ecualizador inteligente se revisaron con mediciones; falta la opinión de más oídos.

**La cuenta de Google** necesita una llave que no está en este repositorio. Si compilas el código tal cual, ese botón te avisará de que no puede conectarse.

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

El servidor de Ensamble no forma parte de este repositorio.

## Compilarlo

Necesitas Windows y [Rust](https://rustup.rs) con las herramientas de C++ de Visual Studio.

```powershell
cargo build --release
```

La aplicación queda en `target\release\ensamble.exe`. Para las pruebas:

```powershell
cargo test
```

El 24 de diciembre de 2026 pasaron 189 y ninguna falló. Otras 34 se omiten porque piden internet, archivos reales o que alguien mire el resultado.

## Dibujos y créditos

El tema Miku usa dibujos de otras personas, publicados en piapro:

| Dibujo | Autor |
|---|---|
| [下ケ戸式初音ミクV6 立ち絵](https://piapro.jp/t/sJGg) | 下ケ戸 |
| [Sky！](https://piapro.jp/t/lh9G) y [snow time](https://piapro.jp/t/QmlK) | mikan |
| [希望が溢れる](https://piapro.jp/t/wjeu) | しゅいそ |
| [初音ミクV6](https://piapro.jp/t/MFtv) | もにた |
| [初音ミクV6かわいい](https://piapro.jp/t/B3eJ) | ミナ兎 |

Hatsune Miku (初音ミク) es un personaje de Crypton Future Media, INC., usado según la [Piapro Character License](https://piapro.jp/license/pcl/summary), sin fines de lucro. **Estos dibujos no son de Ensamble y no puedes reutilizarlos solo porque estén aquí:** consulta las condiciones de cada autor.

Ensamble no es un producto oficial de Crypton, YouTube, Google, Apple, Spotify, Deezer, Discord ni de ningún otro servicio mencionado.

## Licencia

Todavía no se ha elegido una. Mientras tanto puedes leer el código, pero no hay permiso general para copiarlo, modificarlo o redistribuirlo.

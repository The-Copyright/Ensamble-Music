# Ensamble Rust: todo lo que debe traer

Sacado de `capturas/`, de la interfaz 0.9.3 recuperada y del código 0.9.0.
`[x]` hecho · `[ ]` falta

## Etapa 1: base
- [x] Ventana propia sin marco, botones de color, cambiar tamaño, adaptarse a ventana chica
- [x] Barra lateral y barra de reproducción flotantes
- [x] Escuchar: destacado, sigue escuchando, álbumes, agregadas hace poco
- [x] Canciones, Álbumes, Artistas, Me encanta, búsqueda sin acentos
- [x] Carpetas de música: agregar, quitar, volver a leer
- [x] Reproducir, pausar, saltar, anterior/siguiente, aleatorio, repetir, volumen, silencio
- [x] Canciones seguidas sin hueco; una canción dañada se salta con aviso
- [x] Cola: ver, quitar, poner a continuación; se recupera al abrir
- [x] Sonido Ensamble con intensidad
- [x] Fondo con los colores de la portada
- [x] Atajos con la ventana al frente

## Etapa 2: reproductor y sonido
- [x] Letra sincronizada al lado de la portada, palabra por palabra
- [x] Original / pronunciación / traducción: elegir cuáles, su orden y "solo en el verso que suena"
- [x] Idioma de la traducción, ajuste de tiempo por canción
- [x] Elegir la animación de la letra: las 12 de la 0.9.3
- [x] Fuentes: archivo .lrc, etiquetas, Better Lyrics, KuGou, LRCLIB, NetEase; hereda las letras de la 0.9.3
- [x] Letras de la comunidad Ensamble
- [x] Letra en grande (F)
- [x] Karaoke (K): un verso a la vez, cuenta 3-2-1 y quitar la voz (V)
- [x] Letra flotante sobre otras ventanas (Ctrl + L): se mueve y recuerda su lugar
- [x] High-Res: ecualización fina de base, siempre activa salvo que se apague; se adapta a audífonos o bocinas
- [x] Ecualizador de 10 bandas con curva; Plano, Graves, Urbano, Voz, Rock, Electrónica, Acústico, Noche,
      Claridad y propios; graves, agudos, preamplificación y limitador
- [x] Barra de avance ondulada, calidad del archivo, botón de Sonido Ensamble en el reproductor
- [x] Temporizador para dormir (o al terminar la canción), velocidad sin cambiar el tono
- [x] Fundido entre canciones y AutoMix (respetando los álbumes)
- [x] Portada en movimiento de fondo, portada grande (G), portada y controles lado a lado
- [x] Ajustes por secciones; panel de sonido (E) desde cualquier pantalla
- [x] Listas propias y Recientes en la barra lateral
- [x] Cambiar el orden de las canciones dentro de una lista (arrastrando)

## Etapa 3: Windows, cuenta y servidor
- [x] Teclas multimedia y panel de Windows; atajos desde cualquier programa (Ctrl + Alt)
- [x] Controles y avance en la barra de tareas; seguir sonando en la bandeja al cerrar
- [x] Mini reproductor (Ctrl + M): Isla Apple, Cristal líquido, HyperOS, Barra, Letra, Tarjeta; barras al ritmo
- [x] Modo juego automático, Discord (falta verlo en un Discord real), color del fondo de Windows
- [x] Iniciar sesión / crear cuenta (API propia de Ensamble, sesión por token)
- [x] Canciones de Ensamble: escuchar en Original o Ligera, descargar, descargar favoritas solas
- [x] Portadas vivas y letras de Ensamble, también para la música del PC (vídeo, GIF, 8 efectos, figura encima, color y estilo de letra)
- [x] Enlace con el teléfono: emparejar con código, pasar canciones en los dos sentidos, seguir escuchando de un equipo a otro (falta probarlo con un teléfono real)
- [x] Copia de seguridad y restaurar favoritas y listas (mismo archivo que el teléfono)
- [x] Traer favoritas, listas e historial de la 0.9.3 (las de Ensamble ya suenan; las de YouTube se guardan)
- [x] Comentarios y ayuda con capturas (falta mandar uno de verdad); términos y privacidad

## Etapa 4: servicios y creadores
- [x] Explorar: novedades (Apple Music), éxitos, listas, ánimo y géneros (Deezer), buscar por un pedazo de letra (guardadas y NetEase); lo que no se tiene suena como muestra de 30 s
- [x] Música de YouTube: buscar y reproducir (InnerTube visionOS, AAC en caché local); sin inicio de sesión, sin yt-dlp
- [x] Vídeo en el cuadro de la portada: el tuyo (mismo nombre, a la par de la canción) o 30 segundos del oficial; botón para volver a la normal; los controles se apartan con la portada en grande
- [x] Portadas animadas de Apple Music
- [x] Servidores: Navidrome y demás Subsonic, Jellyfin, otro Ensamble, GitHub, lista M3U/JSON/página y API con buscador;
      reconoce solo qué es, se eligen carpetas, suenan, se descargan, traen su letra y salen en Explorar, listas y radio
- [x] Spotify: tus listas y Me gusta con tu cuenta (falta probarlo con una real), y listas o álbumes públicos de Spotify y Deezer por enlace;
      al traerla otra vez se completa la misma lista. Las de YouTube, pendientes
- [x] ListenBrainz: envía lo que escuchas, guarda lo pendiente sin internet (falta probarlo con una cuenta real)
- [x] Reproducción automática con canciones parecidas, radio de una canción; listas sin fin
- [x] Temas Ensamble, Minimalista y Miku (con notas y saludo de sus audífonos)
- [x] Modo creador y Estudio: subir canciones, letra (marcar por verso o palabra, línea de tiempo, código LRC, otras versiones), color y efectos por palabra, portadas animadas con capa (falta probar la publicación con una cuenta real)
- [x] Animaciones, movimientos y acciones en toda la app, con diseño propio: páginas y tarjetas que llegan en orden, reproductor que sube, diálogos y avisos que entran y se van, botones que responden, rueda suave, barritas al ritmo; arrastrar la canción para cambiarla o abrir/cerrar el reproductor, doble clic en la portada = me encanta, rueda en el volumen, botón "atrás" del ratón (se apagan en Ajustes > Apariencia)

## Etapa 6: apariencia y detalles
- [x] Claro, oscuro o como Windows; color propio o el de la portada; fondo de portada, aurora o liso; transparencia e intensidad
- [x] Cuatro letras, tamaño de todo (85 a 125 %), densidad, esquinas; botones de la ventana a la izquierda o a la derecha
- [x] Barra lateral compacta (Ctrl + B), sola en ventanas angostas; nombre de cada botón al acercarse
- [x] Ajustes con menú lateral por grupos y color
- [x] Ctrl + K: canciones, discos, artistas, listas, páginas y acciones desde el teclado
- [x] Reproductor: el fondo late con los graves, barras de sonido (B), tamaño, centrado y enfoque de la letra
- [x] Repetir un tramo (A), tono de -6 a +6 medios tonos sin cambiar la velocidad, acortar silencios
- [x] Mezcla para ti: al azar, con más peso a lo que te encanta y escuchas
- [x] Del teléfono llega todo lo que suena aquí, también vídeos (MP4, MOV, WebM, MKV): suenan y se ven en la portada; Opus, WebM, MKV y WMA los lee Windows
- [x] Un envío cortado que se reintenta no se daña ni se duplica; si algo no se guarda, se dice por qué (registro en enlace.log)

## Etapa 12: caza de errores
- [x] La ventana se puede mover siempre (winit dejaba de atender tras un clic en la barra sin arrastrar; lo arregla `sistema::que_se_deje_mover`)
- [x] Un solo icono para guardar de YouTube Music; se elige música, música con portada animada (`Nombre.portada.mp4`) o música con vídeo (`Nombre.mp4`) (`guardar.rs`)
- [x] Un archivo dañado no cierra la app; los datos dañados se conservan como `*.dañado.json`

## Etapa 13: animaciones
- [x] La portada es una sola en toda la app: vuela de la lista a la barra, de la barra al reproductor y de vuelta (`vuelo` y `despega` en `movimiento.rs`)
- [x] Al cambiar de canción, sus colores se derraman desde la portada; los botones cambian de color a la vez (`Fundido`, `poner_acento`)
- [x] La portada grande y el botón de reproducir respiran con los graves (`respira`); se apaga con "Late con la música"
- [x] Los fondos de los botones se encienden y se apagan poco a poco, los deslizadores crecen, lo elegido se estira como una gota y el interruptor tiene su propio movimiento
- [x] El fondo vivo se funde entre canciones y el karaoke entra con su animación
- [x] Lo que se elige mientras Explorar abre otra canción ya no se interrumpe
- [x] Desconectar Spotify no congela la ventana; guardar un servidor se puede reintentar; una lista traída no se mezcla con otra nueva
- [x] En el Estudio, lo que se cambia mientras se publica la letra no se pierde

## Etapa 14: audio 3D, idiomas y radio
- [x] Audio 3D para audífonos: dos bocinas virtuales que se arrastran alrededor de la cabeza, escenas y vuelta automática (`espacio.rs`, `consola.rs`)
- [x] Ecualizador inteligente: escucha cada canción y la corrige poco; mismo volumen al comparar; uno para audífonos y otro para bocinas
- [x] El ecualizador muestra la música: barras con picos y notas que suben (`consola.rs`)
- [x] Elegir por dónde suena; si se desconecta, sigue por la de Windows y vuelve sola (`audio.rs`)
- [x] A continuación por parecido de verdad: artistas emparentados y sonido de la canción (`radio.rs`, `parecido.rs`)
- [x] Escuchar con mezclas, novedades y más secciones; Explorar con tarjetas vivas (`inicio.rs`, `explorar.rs`)
- [x] Tocar el nombre del artista abre su página; lo que ya está en la PC sale con su icono (`artista.rs`)
- [x] Español, inglés y portugués, o el de Windows; cambia al momento (`idioma.rs`, `idiomas.txt`)

Un texto nuevo de la interfaz se escribe en español en el código y se agrega a `idiomas.txt` (español, inglés y portugués separados por tabulador; lo que cambia va como `{}` o `{n}` si es número).
## Etapa 15: volumen parejo, resumen y tarjetas
- [x] Volumen parejo entre canciones (-14 LUFS): mide el archivo entero antes, lo de internet mientras suena, y un disco seguido se respeta (`parejo.rs`)
- [x] "No me pongas esto": una canción o un artista, un mes o para siempre; lo respetan la radio, las mezclas y el azar (`vetar.rs`)
- [x] Tu resumen por semana, mes, año y desde siempre, con siete tarjetas animadas; todo se queda en el PC (`resumen.rs`)
- [x] Tarjetas de letra: hasta seis versos, cuatro colores y tres formas, para guardar o copiar (`tarjeta.rs`)
## Versión 0.9.5: cuenta de Google, bienvenida e instalador
- [x] Si YouTube rechaza una descarga (403), se respeta un descanso que crece (1, 3, 7 y 15 minutos) y la cola pasa directo a lo que ya está en el PC, sin saltar una por una (`musica_yt.rs`, `la_que_sigue`)
- [x] Sin muestras de 30 segundos en Explorar
- [x] Iniciar sesión con Google por su entrada oficial, solo lectura: listas de YouTube y Me gusta (`google.rs`). En pantalla es **un botón y nada más**: quien usa Ensamble no crea proyectos en Google Cloud ni elige archivos. La llave de la app se pone al compilar, en `ENSAMBLE_GOOGLE_ID` y `ENSAMBLE_GOOGLE_SECRET`; sin ellas el bloque dice que esta versión no puede conectarse. Para probar sin recompilar, el `client_secret….json` de Google Cloud se recoge solo si se deja como `google-app.json` junto al .exe o en la carpeta de datos
- [x] Bienvenida animada la primera vez; se repite desde Ajustes › Ayuda (`bienvenida.rs`, `escena.rs`)
- [x] Instalador y desinstalador propios, sin permisos de administrador (`src/bin/instalador.rs`)

## Que no se corte el sonido
- [x] El adelanto decodificado pasa de ~1 s a ~5 s (`audio.rs`, `CAP`): abrir una canción de la red, un disco lento o un rato en que Windows atiende a otro programa ya no se oyen. Cuesta 2 MB y saltar sigue siendo al instante
- [x] Los dos hilos del sonido y el del vídeo van apuntados en MMCSS, la lista de Windows para tareas multimedia (`juego::hilo_puntual`): no se quedan sin turno aunque la ventana esté dibujando o haya un juego delante
- [x] Si aun así el anillo se queda seco, lo último se apaga y vuelve en 8 ms en vez de cortarse en seco: se acabó el "clic"

Para sacar el instalador: `cargo build --release --bins` y luego `empacar.ps1`. Con `-Certificado <huella>` firma la app y el instalador; sin eso Windows avisa "editor desconocido". `ENSAMBLE_INSTALAR_EN=<carpeta>` lo prueba sin tocar nada.
## Fallos de la 0.9.3 que no se repiten
- "Ensam…" e "Iniciar s…" cortados en la barra lateral
- Los atajos de Ayuda y Apariencia salen como barras a todo lo ancho, con el texto partido
- El menú de Ajustes se pega al contenido y a su propio título
- Tarjetas y tendencias cortadas a la derecha en Explorar
- El reproductor dice "8 kbps" en un archivo que casi seguro no lo es: comprobar cómo se calcula
- Barras de los deslizadores en blanco, como si estuvieran al máximo

## Etapa 11: temas inmersivos

- [x] Iconos vivos en los tres temas y en el mini: cada uno con su gesto al acercarse o tocarlo (`vivos.rs`)
- [x] Miku V6 en la ventana: baila, canta, parpadea, saluda con el ratón, brinca si la tocas, se agacha al deslizar y se duerme en pausa (`miku.rs`)
- [x] Fondos de Miku (Cielo, Nieve, Escenario, Dúo), luces de concierto, brillitos del ratón, corazón en la onda y bienvenida nueva
- [x] Créditos de cada creador al final de Apariencia, y sus nombres al final de Inicio
- [x] Minimalista sin cajas ni sombras, con letra delgada, y la Calma: sin tocar nada solo queda la canción (`calma.rs`)

Los dibujos están en `arte/miku` y vienen de piapro. Se usan sin fines de lucro y con el nombre de cada creador: si Ensamble algún día se vende, hay que quitarlos o pedir permiso.

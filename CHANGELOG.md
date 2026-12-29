# Changelog

Todos los cambios importantes de OfflineTune.

## [4.5.12] - 2026-12-29

### Mejorado
- 🎚️ **Fundido también al cambiar de canción y al pausar.** Con «Fundido entre canciones» activado (Ajustes › Reproducción), el volumen baja y sube un instante (hasta 1,2 segundos, nunca más que el fundido que elegiste) cuando tocas Siguiente o Anterior y cuando pausas o reanudas, para que no haya cortes bruscos. Con el fundido en Desactivado todo cambia directo, como antes.
- 🆕 **Cuatro opciones nuevas, todas apagadas de fábrica (Ajustes):** *Escuchar juntos* (misma música a la vez en la misma red Wi-Fi), *Contar mis escuchas*, *Historial de YouTube* y *Pantalla de YouTube* (un YouTube dentro de OfflineTune con búsqueda, descarga como música o como video y ventanita flotante; con tu sesión de Cuenta muestra recomendados, suscripciones e historial, solo lectura). Las de YouTube son **experimentales**: usan la vía interna y no oficial de YouTube y, si cambia, pueden dejar de funcionar (la app lo avisa).
- 💜 **Más para quien apoya el proyecto.** Quien apoya tiene extras de diseño y de calidad; todo lo demás sigue gratis y sin anuncios para todos.
- La app pesa unos 8.9 MB: unos 831 KB más que la 4.5.11 (1 KB = 1024 bytes); las cuatro opciones nuevas suman unos 133 KB, el resto son imágenes de diseño, código y textos.

### English
- Smoother fade when changing song and pausing; four new options, all off by default (Listen together, Count my listens, YouTube history, YouTube screen — the YouTube ones are experimental and use YouTube's unofficial route); more for supporters. About 8.9 MB (about 831 KB more than 4.5.11).

## [4.5.11] - 2026-12-25

### Añadido
- 🗑️ **Borrar varias listas de una vez.** En Listas › Mis listas, mantén pulsada una lista para marcar varias (hay «Todas»). De fábrica solo se elimina la lista y tus canciones se quedan en el teléfono; si eliges borrar también las canciones, un aviso te dice cuántos archivos y cuánto espacio se liberan.
- 🙈 **Oculta lo que no es música.** Menú ⋮ de una canción › «Ocultar esta canción» (se puede volver a mostrar; el archivo queda intacto). Las notas de voz y grabaciones se ocultan de fábrica y puedes ignorar los audios cortos (Apagado / 10 s / 30 s / 1 min). Nunca se borra un archivo.

### Mejorado
- 🔎 **El escáner reconoce mejor los FLAC:** los que tienen otra extensión se reconocen por dentro y, si alguno parece venir de una fuente de menor calidad, te avisa con una advertencia (es un indicio, no una prueba; no se cambia nada).
- 📍 **Cada canción empieza de cero al volver a ella.** Solo la que sonaba al cerrar la app retoma su minuto; lo muy largo (más de 30 minutos: mezclas, podcasts) sigue recordando dónde ibas.
- 🛡️ **Más cuidado al borrar canciones repetidas.** Si dos canciones de la lista usan el mismo archivo, ese archivo ya no se borra; si el archivo que se conserva ya no existe, no se toca ese grupo; y un borrado grande (1 GB o más, o 50 archivos o más) pide una segunda confirmación aparte.
- ⚡ **Canciones en línea que arrancan más rápido:** mientras suena una, la app prepara el enlace de la siguiente, y si YouTube rechaza un enlace prueba hasta 3 nuevos antes de sonar.
- 🎚️ **Fundido solo entre canciones:** el volumen ya no sube poco a poco cuando eliges tú la canción, solo cuando una termina y pasa a la siguiente.
- 🔋 **Menos gasto al transmitir:** la app mantiene la red despierta solo mientras baja música y guarda menos por adelantado.
- ⏱️ **La música sigue donde iba** si Android cierra la app: al abrirla y darle play, la canción sigue en el mismo minuto.

### Corregido
- 🎞️ **La Galería ya no ve tu música como video.** El audio Opus se guardaba como «.webm» y Android lo toma por video; ahora se guarda como «.mka». Para lo que ya tienes, la app te ofrece una vez cambiar la extensión (es el mismo audio, con «Deshacer»).
- La app pesa unos 8.0 MB: unos 53 KB (53.4 KB; 1 KB = 1024 bytes) más que la 4.5.10, solo código y textos.

### English
- Added: delete several lists at once; hide what is not music (voice notes, recordings, short audios) without deleting any file.
- Improved: FLAC recognition and a lower-quality warning; each song starts from zero when you return to it; online songs start faster and fail less at the start; the fade only happens between songs; less drain when streaming.
- Fixed: the Gallery no longer sees your Opus music as video (saved as “.mka”).
- Safer: deleting repeated songs no longer deletes a file that another song also uses, and big deletions (1 GB or more, or 50 files or more) ask for a second confirmation.
- About 53 KB more than 4.5.10.

## [4.5.10] - 2026-12-22

### Añadido
- **Audios muy cortos: tú decides.** Si al escanear o importar una carpeta hay audios de menos de 10 segundos (notas de voz, audios de WhatsApp…), la app los deja fuera y te pregunta una sola vez si quieres que aparezcan en tu biblioteca. Tu respuesta se recuerda y no se borra ningún archivo.
- La app pesa unos 8.0 MB: menos de 1 KB (780 bytes; 1 KB = 1024 bytes) más que la 4.5.9, solo código y textos.

### Corregido
- Ya se ven las últimas carpetas y listas: en Biblioteca › Carpetas, Artistas, Géneros, Álbumes, Historial y Listas, la última fila quedaba tapada por la barra de abajo y no se podía subir más.

### English
- Added: very short audios (under 10 seconds, such as voice notes or WhatsApp audios) are left out and the app asks you once whether you want them in your library. Less than 1 KB more than 4.5.9.
- Fixed: the last folders and lists are no longer hidden behind the bottom bar.

## [4.5.9] - 2026-12-22

### Añadido
- **Tus fuentes también descargan en MP3 o M4A:** si agregaste una fuente por enlace y activaste «Permitir guardar lo que ofrezca», con la calidad «Alta (tu fuente)» el archivo se guarda en su formato (por ejemplo MP3 o M4A a 256 kbps), no solo en FLAC. Eres responsable de tener derecho a usar lo que tu fuente ofrezca; OfflineTune no incluye ninguna.
- **Agregar a la cola sin cortar la música:** «Reproducir siguiente» y «Añadir al final de la cola» desde Buscar, la Biblioteca y tus listas.
- **Copia de seguridad más completa:** guarda y restaura portada, última reproducción y cuándo agregaste cada canción; si falta una canción, solo se salta esa fila.
- **Álbumes más limpios:** una sola fila «Sencillos» con buscador; se quita el número de pista pegado al nombre del artista.
- **Archivos sueltos con su video:** buscan su video por título y artista, lo verifican y lo recuerdan.
- **Búsqueda de letras más tolerante.**
- **«Tu año con OfflineTune»** en tarjetas que se deslizan y se comparten.
- **Más para quien apoya**, solo si quiere.
- La app pesa unos 8.0 MB: unos 170 KB (1 KB = 1024 bytes) más que la 4.5.8, casi todo código nuevo, con el manual y las Novedades en español e inglés.

### Corregido
- Tus listas ya no se vacían al volver a guardar una canción (por ejemplo al volver a descargarla): se actualiza en su sitio y conserva favorito, tiempo escuchado y ajuste de letra.

### English
- Added: your sources can also download as MP3 or M4A (if you turned on “Allow saving what it offers”); add to the queue without stopping the music; a more complete backup; cleaner albums; loose files with their video; a more tolerant lyrics search; “Your year with OfflineTune” cards; more for those who support, only if they want to. About 170 KB more than 4.5.8 (1 KB = 1024 bytes).
- Fixed: your lists no longer empty when a song is saved again.

## [4.5.8] - 2026-12-19

### Añadido
- **Etiquetas correctas con internet:** busca el título, artista y álbum correctos de tus canciones, los muestra y solo cambia lo que confirmas. Escribe dentro de tus MP3, FLAC y M4A sin tocar el audio, con respaldo para restaurar el último cambio.
- **Canciones repetidas:** junta las que tienes dos veces, compara su calidad y propone conservar la mejor; tus listas y favoritos pasan a la que se queda.
- **microSD y varias carpetas:** eliges si las descargas nuevas van a la memoria o a la tarjeta (Android 11 o superior) y qué carpetas lee la biblioteca.
- **Aleatorio** en las playlists de Buscar.
- **Calidad de descarga:** Baja (~48 kbps), Normal (128 kbps) o Alta (Opus de hasta ~160 kbps; no guarda la portada dentro del archivo).
- **Fundido entre canciones** hecho por el servicio de música: funciona con la pantalla apagada, en el coche y por Bluetooth.
- **Apoyo recomendado mejorado.**
- **Actualizador que continúa la descarga** si se corta el internet (reintenta solo hasta 3 veces; sigue comprobando tamaño, SHA-256, firma y versión).
- Manual y pantalla de Novedades al día. La app pesa unos 7.8 MB: unos 57 KB (1 KB = 1024 bytes) más que la 4.5.6, de los cuales unos 20 KB son la calidad de descarga, el fundido y los arreglos, y unos 53 KB las etiquetas, las repetidas, la microSD y el actualizador.

### Corregido
- El aviso «Sin conexión, reintentando…» ya no sale falso. Si YouTube rechaza el primer enlace de una canción, la app pide otro antes de que suene.
- Los errores de reproducción quedan en Ajustes › Acerca de y ayuda.

### English
- Added: right tags from the internet (you confirm, with a restore backup); duplicate songs (keeps the best quality); saving to the microSD and reading several folders (Android 11 or later); Shuffle in Search playlists; download quality (Low, Normal, High in Opus); crossfade done by the music service; improved recommended support; an updater that resumes the download. About 57 KB more than 4.5.6 (1 KB = 1024 bytes).
- Fixed: the “No connection, retrying…” notice is no longer false; playback errors are logged in Settings › About & help.

## [4.5.6] - 2026-12-18

### Añadido
- **Inicio renovado:** el banner va debajo de «Seguir escuchando», con mosaicos de color para Gym, Fiesta, Cardio, Entrenamiento, Radio y Podcasts, y botones grandes de Aleatorio y Mix del día.
- **Interfaz a tu gusto:** en Ajustes › Apariencia › Interfaz eliges qué se ve en Inicio, Buscar, Biblioteca y Listas, la portada del reproductor y qué carpetas aparecen. Modo minimalista solo en instalaciones nuevas.
- **Listas** con tres pestañas (Mis listas, De YouTube e Inteligentes) y tarjeta de importar más chica. **Buscar álbum** en Biblioteca › Álbumes.
- **Calidad del audio de 0 a 100** en la Ruta del audio, con la línea «Camino» y una insignia bajo el título (también en canciones descargadas). La fuente pone el techo y lo que altera el sonido después (Bluetooth, ecualizador, normalización) resta. Es una guía de la app, no una medición.
- **Fuente propia por enlace** para quien ya tiene un servidor compatible (solo https, sin DRM). La app no incluye, no recomienda y no da direcciones de servidores ni de música.
- **Guía de inicio actualizada** con el paso «Calidad del audio».
- Manual y pantalla de Novedades al día. La app pesa unos 7.8 MB: unos 46 KB (1 KB = 1024 bytes) más que la 4.5.5, de los cuales unos 28 KB son el Inicio, la interfaz configurable, los álbumes y el buscador, y unos 18 KB la calidad de 0 a 100 con su insignia, la fuente por enlace y la guía.

### Cambiado
- **Descargar álbum** deja todas las canciones en el álbum elegido, aunque la etiqueta diga otro. Los álbumes con el mismo nombre y año ya no salen repetidos.
- En Buscar los títulos van quietos, en dos líneas; en listas y reproductor se ocultan coletillas como «(Official Video)» (solo en pantalla).
- La ventana «¿Qué portada dejo?» y los botones de «Del álbum» tienen un botón principal claro.

### Corregido
- La app ya no se cierra al responder «¿Qué portada dejo?».
- El aviso de las descargas ya no se confunde con el del reproductor.
- Con audio por Bluetooth ya no se añade la letra junto al artista en la pantalla de bloqueo (en algunos estéreos dejaba «Sin título»), y al cambiar de canción se vuelven a enviar los datos.

### English
- Added: new Home with colored tiles and big Shuffle and Daily mix buttons; configurable interface (Settings › Appearance › Interface) with a minimalist mode for new installs only; Playlists with three tabs and Search albums; 0-to-100 audio quality in the Audio path with the “Path” line and a badge under the title (also on downloaded songs); your own source by link for people who already have a compatible server (https only, no DRM; the app does not include, recommend or provide addresses); updated start guide. The app is about 7.8 MB, about 46 KB (1 KB = 1024 bytes) more than 4.5.5: about 28 KB for the Home, the interface, the albums and the search, and about 18 KB for the quality score with its badge, the source by link and the guide.
- Changed: Download album keeps every song in the album you picked and repeated albums no longer show; Search titles stay still on two lines and tags like “(Official Video)” are hidden on screen; the cover window and “From the album” buttons have one clear main button.
- Fixed: the app no longer closes on “Which cover should I keep?”; the download notice no longer mixes with the player one; Bluetooth no longer adds the lyrics line on the lock screen.

## [4.5.5] - 2026-12-16

### Añadido
- **Reproductor nuevo:** la barra de avanzar es una onda con el color de la portada, que se dibuja con el sonido real mientras suena. Modo minimalista opcional.
- **Descargar álbum:** marcas las canciones que quieres y bajan con álbum, año y número de pista.
- **Radio del mundo, podcasts por RSS y videos en vivo.**
- **Inicio con sugerencias, mixes por ánimo, artistas que sigues** y una mezcla de parecidas mucho mejor.
- **Suscripciones de YouTube** (solo lectura, con la sesión que ya iniciaste).
- **Ruta del audio** y fuentes con licencia abierta (apagadas de fábrica), con descarga en FLAC cuando la licencia lo permite.
- **Extensiones de fuentes:** agregas las tuyas; la app no trae ni recomienda ninguna.
- Aviso de FLAC dudoso, carpeta de videos, portada a elegir al descargar, listas M3U y más botones en la pantalla de bloqueo.
- Manual y pantalla de Novedades al día. La app pesa unos 7.8 MB: unos 242 KB (1 KB = 1024 bytes) más que la 4.5.4, por todo lo de arriba.

### Cambiado
- La onda ya no se calcula al descargar: empieza vacía y se dibuja al sonar. Se quitaron los botones de generar y regenerar ondas.
- Tus archivos con álbum o portada puestos por otra app se respetan.

### English
- Added: new player with a waveform drawn as the song plays and an optional minimal mode; Download album; world radio, RSS podcasts and live videos; Home suggestions, mood mixes, followed artists and a better similar-songs mix; YouTube subscriptions (read-only); audio path and open-license sources with FLAC when the license allows it; source extensions (none included); doubtful-FLAC notice, videos folder, cover choice on download, M3U lists and more lock-screen buttons. The app is about 7.8 MB, about 242 KB more than 4.5.4.
- Changed: the waveform is no longer computed on download and the generate/regenerate buttons are gone; albums and covers set by other apps are respected.

## [4.5.4] - 2026-12-14

### Añadido
- **Chromecast y ahora DLNA:** «Transmitir» reúne en una sola lista tu Chromecast, las TV con DLNA (nuevo, por ejemplo LG SmartShare) y OfflineTune TV.
- **Cola de la TV:** con DLNA y Chromecast la ordenas arrastrando las tres barritas; con OfflineTune TV, con las flechas. Eliges la resolución de cada video.
- **Barra de la TV minimizada:** cierra el control y queda una barra; su X la reduce a un botón y la TV sigue sonando.
- **1440p y 4K (experimental)** por DLNA y Chromecast. Si la TV no puede, baja a 1080p y avisa.
- **Búsquedas que cargan más** al bajar, en canciones, listas y videos.
- **Títulos que corren:** el que no cabe se desliza despacio; el que cabe se queda quieto. Los títulos de video van en una línea.
- Manual y pantalla de Novedades al día, con la explicación de cuánto pesa la app (unos 7.5 MB; 2.2 MB más que la 4.5.0 por las funciones sumadas desde entonces).

### Corregido
- Al enviar a la TV ya no hereda el minuto del video anterior.
- Aviso cuando una canción está dañada o incompleta, con «Bajar otra vez».
- Si se corta la red, la app reintenta sola y retoma en el mismo punto.

### English
- Added: DLNA TVs in “Cast”, next to Chromecast; reorder the TV queue and pick each video's resolution; minimized TV bar; experimental 1440p/4K over DLNA and Chromecast; searches load more; scrolling titles; the manual and What's New explain the app size (about 7.5 MB, 2.2 MB more than 4.5.0).
- Fixed: the TV no longer inherits the previous video's minute; notice for damaged songs; automatic retry when the network drops.

## [TV 1.0.1] - 2026-12-14

- **Letra estilo karaoke también en video**, en una franja debajo, sin usar el celular.
- **El menú del video se oculta solo** a los 4 segundos, aunque esté en pausa.
- **La búsqueda carga más resultados** al llegar al final.
- **Resolución desde el celular:** en la cola eliges la calidad de cada video (hace falta OfflineTune 4.5.4).
- Corregido: al mandar un video desde el celular ya no empieza en el minuto del anterior.
- Menú «Letra: Sí/No» y selección de botones más estables.

### English
- Karaoke-style lyrics on videos; the video menu hides itself; search loads more; resolution from the phone (needs OfflineTune 4.5.4); fixed the inherited minute; steadier lyrics menu and button focus.

## [4.5.3] - 2026-12-11

Un solo APK para el celular. **OfflineTune Car ya no existe.** Quítala e instala OfflineTune 4.5.3: tus canciones quedan en tu carpeta, no se borran. Por seguridad, haz una copia de seguridad antes, por si acaso.

### Añadido
- **Transmitir por Chromecast:** si hay una TV con Chromecast en tu WiFi, manda una canción o video a la TV desde el menú ⋯. El celular queda como control.
- **En el coche con Velora Drive:** viene dentro de OfflineTune, apagada de fábrica. Se activa en Ajustes › Reproducción › Conexión con el coche y se queda activada. Solo funciona con Velora Drive 1.0.3. Si en 5 minutos no se conecta ningún coche, se apaga sola.
- **Ver en la TV:** emparejas el celular con OfflineTune TV una vez (código de 6 dígitos o QR) y mandas música o video a la tele por tu WiFi, sin internet, sin cuentas y sin Cast. Apagado de fábrica.
- **Idioma preferido de audio** (Ajustes › Descargas), al descargar y al escuchar en línea.
- **Vinilo mejorado** (el mismo tocadisco), **letra con salto por línea** (toca una línea y la canción salta a ese momento, y la que suena se resalta), botón **Traducir** (se guarda para usarla sin internet) e interruptor **«Mostrar letra debajo del vinilo»**, apagado de fábrica.
- **Favoritos «En línea»** sin descargar (Biblioteca › En línea).
- **Widget con barra para saltar**, con -10/+10 segundos y tamaños chico, mediano y grande.
- **Inicio con carrusel de mixes, Biblioteca en tarjetas**, calidad real de cada canción e icono cambiable.
- **Manual con índice y buscador**, con las secciones nuevas «Transmitir a TV» e «Idioma de audio».
- **Aviso de versión nueva al abrir la app**, sin descargar nada sin preguntar.
- **Botón de Facebook** en Inicio y en Ajustes › Acerca de y ayuda.

### Corregido
- **Importar Spotify en español:** los ZIP o CSV de Exportify con columnas en español ya se importan con el artista correcto; si un archivo no se puede leer, la app dice por qué.

### Quitado
- **Tidal y Qobuz** (y la opción de poner la dirección de un servidor). Queda JioSaavn como alta calidad, cuando esté disponible.

## [TV 1.0.0] - 2026-12-11

Primera versión de **OfflineTune TV** (Android TV, Google TV y Fire TV), app aparte con su propio release (`tv-v1.0.0`).

### Añadido
- Inicio, menú lateral adaptable (720p, 1080p y 4K), Buscar con control, voz o escribiendo desde el celular con un QR.
- Reproductor de música con disco, cola y karaoke; video hasta 4K; Biblioteca, Listas, Descargas e Historial; TV en vivo; cuenta de YouTube con código o QR (nunca escribes tu contraseña en la tele).
- Recibe música y video desde OfflineTune 4.5.3 o una versión más nueva del celular, por WiFi, sin internet, sin cuentas y sin Cast.
- Salvapantallas, color de acento, español / English y actualizador propio con verificación de HTTPS, tamaño, SHA-256, paquete y firma.

## [4.5.0] - 2026-12-05

Reúne todo lo probado desde la 2.4.10 hasta esta versión, en **OfflineTune** y en **OfflineTune Car**. Velora Drive no cambia (sigue en la 1.0.3).

### Añadido
- **Español e inglés en toda la app:** sigue el idioma del teléfono o el que elijas en Ajustes › Apariencia › Idioma, sin textos mezclados (pantallas, avisos, notificaciones, errores y manual).
- **Manual de usuario completo** en español e inglés, con botón de librito en Inicio, junto a Ko-fi y Ajustes. Empieza por cómo importar listas de Spotify y Deezer y explica los formatos: se importan **FLAC, WAV y ALAC (.m4a)**, además de MP3, M4A AAC, OPUS, OGG, AAC y WEBM; **DSD, APE y WMA no se importan**.
- **Pantalla de Novedades:** al actualizar, la app detecta el cambio de versión y la muestra una sola vez; se puede volver a abrir desde el manual.
- **Perfil:** foto (del teléfono o la de tu cuenta de Google), nombre y estado de YouTube Music en un solo lugar. Un solo botón: «Iniciar sesión con Google» o «Cerrar sesión». La foto y el nombre se quedan solo en el teléfono.
- **Mi Wrapped:** resumen anual de tus escuchas (canciones y artistas más escuchados, minutos, días activos), calculado en el teléfono. El del año en curso se crea desde el 8 de diciembre.
- **Importar listas de Spotify y Deezer:** enlace de Deezer (lista o perfil con sus playlists públicas), CSV o ZIP de Spotify (Exportify), playlists y favoritas de YouTube Music, o texto «Artista - Título». «Crear la lista y descargar todo» convierte cada playlist en su propia lista; la búsqueda va 3 a la vez, muestra el tiempo estimado y no vuelve a bajar lo que ya tienes. Sigue en segundo plano con notificación, se guarda sola y se reanuda.
- **«Descargar todas» de una playlist crea su lista:** pregunta si crear una lista nueva (con el nombre de la playlist) o añadir a una existente. En el modo Videos de Buscar hay también una pestaña **Playlists**, donde «Descargar todas» baja los **videos completos** (imagen y audio en un solo archivo): primero eliges cuáles videos, luego la resolución (360p, 480p, 720p o 1080p) y, si un video no la tiene, baja la más alta que no la pase. En Biblioteca › Videos, cada playlist queda en su carpeta con «Reproducir todo» y «Aleatorio».
- **Más formatos y calidad real:** se importan FLAC, WAV y ALAC; cada canción muestra su calidad real. La importación entra a subcarpetas y a la tarjeta SD y avisa qué formatos no acepta.
- **Portadas:** las canciones sin portada tienen un botón para agregarla (de tu teléfono o buscada por internet) que la guarda dentro del archivo (MP3, FLAC y M4A).
- **Video:** descargar el video desde el reproductor, ver los descargados en Biblioteca y botón **Llenar / Ajustar** en pantalla completa que se recuerda.
- **Descargas en bloque y atajos por actividad:** selecciona varias canciones y bájalas a una playlist; en Inicio hay atajos Gym, Fiesta, Cardio y Entrenamiento.
- **Botón de Ko-fi** en Inicio y **mini reproductor sin abrir la pantalla completa** al tocar una canción en Biblioteca.
- **Cambiar de canción deslizando** sobre la portada del tocadisco.
- **Actualizador con barra de progreso y aviso para instalar:** descarga en segundo plano con barra en la notificación y avisa cuando está lista. Antes de instalar comprueba que venga por HTTPS desde GitHub, que su tamaño y su huella SHA-256 coincidan con los de GitHub, y que sea el mismo paquete, con la misma firma y un versionCode mayor.
- **OfflineTune Car:** recibe todo lo anterior sin tocar la conexión con el coche. El manual incluye la parte de Velora Drive y el icono es el del volante neón.

### Cambiado
- **Icono nuevo** en OfflineTune.
- **Inicio más limpio:** ya no hay una tarjeta fija arriba; la de Importar se cierra con la X.
- **Diseño responsivo:** Perfil, Importar, Reproductor y Novedades se adaptan a celulares de 5", a la pantalla horizontal y a tablets, sin cortarse.

### Corregido
- Las notificaciones de descargas y los mensajes de error aparecían a veces en español con el teléfono en inglés (y al revés); ahora siguen el idioma elegido.

## [2.4.10] - 2026-11-28

### Corregido
- **Pantalla de Video:** el título del video, los títulos de los relacionados, «A continuación», «Videos relacionados» y los botones de agregar a la cola, subir, bajar y quitar ya se leen bien. Antes salían oscuros sobre el fondo negro.

## [2.4.9] - 2026-11-28

### Añadido
- **En Video, los mismos controles que en Canción:** velocidad, temporizador, repetir A-B, tono, ecualizador, bajos, virtualizador y reverberación. **Omitir silencios** tiene en Video su propio botón, apagado de fábrica.
- **Manual en español e inglés** dentro de la app: cambia con el idioma que elijas.
- **Portadas privadas:** las nuevas se guardan en la carpeta privada de la app. Si le das acceso a tus archivos, deja además una copia en Música para recuperarlas al reinstalar.
- **Actualizador con verificación:** antes de instalar comprueba que la descarga venga por HTTPS desde GitHub, que su tamaño y su huella SHA-256 coincidan, y que sea la misma app, con la misma firma y una versión más nueva.
- **Artista y título:** si un archivo no trae etiquetas, la app los separa del nombre (`Artista - Título`).
- **OfflineTune Car, aviso de la red automática:** la red la crea el teléfono, así que con ella no funciona Android Auto inalámbrico; su nombre y contraseña cambian cada vez y el teléfono puede salir de su WiFi.

### Corregido
- **El ecualizador guardado se aplica al arrancar**, desde la primera canción.
- **Cambiar de carpeta ya no deja la música dentro de la app:** al mover, las canciones quedan en la carpeta que elegiste, sin sobrescribir ninguna, y siguen ahí aunque desinstales la app.
- **Pantallas chicas y letra grande:** los botones ya no se aplastan ni parten las palabras, y en la barra de abajo «Biblioteca» se ve completa.
- **OfflineTune Car:** la conexión con el coche se apaga sola si en 5 minutos no se conecta ningún coche, y la red automática se apaga con ella.
- **OfflineTune Car:** el aviso dice «activa» solo con un coche conectado; si no, «Esperando al coche».
- **Seguir sonando al encender** reanuda solo con el coche: encender el teléfono no hace sonar nada y los audífonos no cuentan.
- **OfflineTune Car:** la música se pausa sola al desconectarte del coche, cuando el enlace se cae y no vuelve o cuando se desconecta el Bluetooth del coche.

## [2.4.8] - 2026-11-20

### Corregido
- **El mini reproductor no se cerraba:** al tocar la **X** (con música sonando, en pausa o con un video en el coche) el mini volvía a aparecer a los pocos instantes. Ahora la X cierra la reproducción de verdad, también «Cerrar en el coche».
- **Singular y plural:** «1 canción», «1 artista», «1 álbum» (antes decía «1 canciones»), en español e inglés y en las listas de Android Auto.
- **Búsqueda sin internet:** ahora dice «Sin conexión. Revisa tu internet e inténtalo de nuevo.» en lugar del error técnico en inglés.
- **Letra grande del sistema:** las etiquetas de la barra de abajo ya no se recortan.

## [2.4.7] - 2026-11-20

### Corregido
- **Buscar un artista:** su tarjeta «Artista / Canal» ahora sale **primero** también mientras escribes (panel en vivo) y en la pestaña **Videos**, además de la lista completa. Al tocarla se abre su página con **Principal**, **Videos** y **Playlists**.
- Se elige el canal que realmente sube los videos de la búsqueda («xenon» → OficialXenon), sin confundirlo con canales automáticos «- Topic» ni con otros que se llaman igual.

## [2.4.6] - 2026-11-20

### Corregido
- **Buscar un artista:** su tarjeta «Artista / Canal» ya sale **primero** cuando coincide con lo que escribiste (por ejemplo «xenon» → OficialXenon), como en YouTube, y dice «Toca para ver videos y playlists». Antes quedaba mezclada entre los resultados y parecía que no existía.

## [2.4.5] - 2026-11-20

### Añadido
- **Velora Drive 1.0.3 en inglés** con selector de idioma en Ajustes › Pantalla (Automático, Español, English). La tarjeta «Conexión con el coche» de OfflineTune Car se traduce al inglés.
- **Cola automática con mix:** al empezar la última canción de la cola, la app agrega canciones parecidas (el mix de YouTube de esa canción; sin internet, descargadas del mismo género o artista) para que la música no se detenga. Quita repetidas y videos larguísimos, y limita cada artista. No se activa con la repetición encendida. Usa el interruptor ya existente «Cola automática» en Ajustes (activado por defecto). Funciona también en Android Auto.
- **Página del artista:** al tocar la tarjeta «Artista / Canal» en Buscar se abre su canal con las pestañas **Principal**, **Videos** (lo más reciente primero, con más al bajar) y **Playlists**, con Reproducir todo y Aleatorio.
- **Preset de audio por género** (Ajustes, apagado por defecto): cambia el ecualizador según el género de cada canción descargada; si no tiene género conocido se deja el preset actual.
- **Velora Drive:** al tener un video en pantalla completa o en ventana mini, la burbuja de música se oculta (antes tapaba el video) y la ventana mini muestra anterior, pausa y siguiente.

### Corregido
- **OfflineTune Car + Velora Drive:** si el coche se desconecta con un video en marcha, el celular ya no se queda creyendo que está "en el coche": a los 10 s vuelve a reproducir canciones y el mini deja de decir "En el coche". Antes una canción en línea podía quedar pausada en 0:00.
- Con un video en el coche, los botones de medios de **Android Auto, el volante, los auriculares, la notificación y los botones de Velora** (anterior, siguiente, pausa) mandan al video y siguen la lista de resultados. Antes movían la música y mandaban al coche el video de otra canción.
- La tarjeta de Android Auto ya no muestra los botones de **±10 s** por la sesión de video: con un video en el coche esa sesión no se crea, y con Android Auto muestra anterior y siguiente.
- Una canción que no se puede reproducir ya no borra la lista de resultados: solo sale el aviso de arriba.
- El **volumen del video** ahora se iguala con el de la música (antes sonaba mucho más fuerte), y la música normalizada sube a un objetivo más alto (-11 LUFS) para no quedar baja.
- Si mandas dos videos seguidos al coche, al cerrarlos la música se reanuda como corresponde.
- Si el reproductor no está listo al activar la conexión, el enlace con el coche reintenta solo.

### Seguridad
- **Código de enlace:** después de 5 intentos equivocados desde un mismo dispositivo, el celular lo bloquea 1 minuto, y el bloqueo se duplica en cada reincidencia (hasta 1 hora). Los códigos nuevos son de **6 dígitos**; los de 4 ya emparejados siguen funcionando. Cambia en OfflineTune Car y Velora Drive a la vez.
- El código de enlace ya no viaja en las copias de seguridad de Android.

### Cambiado
- Extractor de YouTube **NewPipeExtractor 0.27.1** (antes 0.26.5) y Java 17. Ahora los videos no disponibles muestran el motivo real de YouTube y se marcan "No disponible en YouTube".

## [2.4.4] - 2026-11-18

### Añadido
- **Mini reproductor nuevo** con tres estilos a elegir en Ajustes › Apariencia: **A** tarjeta flotante, **B** barra plana y **C** color de la portada (degradado, resplandor, progreso y play con el color del disco, y un ecualizador). El C es el predeterminado y luce muchísimo en negro AMOLED. Ahora solo se ve un mini reproductor a la vez.
- **OfflineTune Car + Velora Drive:** el siguiente y el anterior del estéreo siguen la cola del celular, al terminar un video pasa solo al siguiente, y si cambias de canción en el celular el video nuevo llega al coche sin volver a pulsar "Ver en el coche".
- En **Buscar › Videos**: botones **Reproducir todo** y **Aleatorio**. Al mandar un resultado al coche, el siguiente, el anterior y el fin del video siguen la lista de la búsqueda (antes saltaba a otro video).
- El mini reproductor del coche abre una hoja con el video que está en el coche (antes abría la última canción del celular).
- La **X** del mini reproductor del celular también cierra el video en Velora, y desde el celular puedes pausar o reanudar el video del coche.
- Al activar la conexión en Xiaomi, Samsung y otras marcas, un aviso explica cómo permitir la ejecución en segundo plano para que no se corte con el celular bloqueado.

### Corregido
- La posición del video en el coche se refleja en el celular cada segundo (antes cada 5), también en modo Canción.
- La notificación "Seguir viendo en el celular" ya no se queda pegada: se quita al reconectar el coche, al abrir la app o a los 10 minutos.
- En pantallas muy angostas el mini reproductor deja más espacio al título.

✅ **Probado en un celular y un estéreo Android reales.** Si encuentras algo raro, cuéntame en un [Issue](https://github.com/aceIHeiI/OfflineTune/issues).

## [2.4.3] - 2026-11-17

### Corregido
- **Video en canciones importadas:** las canciones agregadas desde un archivo (sin descargarlas desde YouTube) ya no muestran la opción **Video** con el error "Revisa la conexión". Ahora esa opción se oculta y aparece el aviso "Esta canción no tiene video de YouTube". Las canciones descargadas desde Buscar siguen mostrando su video.

## [2.4.2] - 2026-11-15

### Añadido
- **OfflineTune Car** se publica junto a la app normal: edición para conectar el celular con el estéreo del coche (Velora Drive).

### Cambiado
- Pequeños ajustes internos en la biblioteca.

## [2.4.1] - 2026-11-15

### Corregido
- Las portadas de las canciones descargadas ya no aparecen en la Galería ni en Fotos: ahora se guardan en una carpeta oculta (`.covers`) dentro de la carpeta de música. Las que ya tenías se mueven solas al abrir la app.

## [2.4.0] - 2026-11-11

### Añadido
- **Video:** modo Canción | Video en Buscar, pantalla de video propia (vertical, pantalla completa al girar y subtítulos), mini reproductor con su propia cola, imagen en imagen (PiP) y audio en segundo plano con su notificación.
- **SponsorBlock** opcional para saltar los patrocinios dentro del video, también intros y outros.
- Ajustes › Video: calidad máxima con datos móviles y permiso para seguir funcionando con el celular bloqueado.

## [2.3.0] - 2026-11-04

### Añadido
- **App mucho más ligera:** el instalador pasa de 18 MB a unos 4 MB, con las mismas funciones.
- **Widget renovado:** botones anterior, reproducir, siguiente y favorito que funcionan sin abrir la app; barra de progreso y tiempos; siguiente canción; fondo con el color de la portada y tres tamaños que se adaptan solos.
- El botón de reproducir del widget retoma lo último que sonaba, aunque la app esté cerrada.
- Botón para agregar el widget desde Ajustes › Apariencia, en los equipos que lo permiten.
- **Pantalla de Inicio:** seguir escuchando, accesos rápidos, tus listas y lo último que descargaste. Ajustes se abre con el engrane.
- **Favoritos:** tu propio orden arrastrando la agarradera, buscador, selección de varias canciones, agregar a listas y deshacer.
- **Listas:** Reproducir y Aleatorio, agregar canciones desde dentro, cambiar nombre, fijar, portada de mosaico, número de canciones y duración total; deshacer al quitar una canción y aviso de canciones repetidas.
- Nuevas listas automáticas: Mix del día y Hace tiempo que no las escuchas.
- Agarradera a la derecha en listas, Favoritos y cola, y nombre que se desplaza en la canción que está sonando.
- **Tutorial** al abrir la app, que se puede repetir desde Ajustes.
- **Accesos directos** al mantener presionado el icono de la app.
- **Enlaces de YouTube en el buscador:** pega el enlace de una canción, una lista o un mix y se abre para reproducirlo o descargarlo (hasta 100 canciones por lista).
- **Tablets y otras medidas:** el reproductor siempre deja ver sus controles, las listas no se estiran en pantallas anchas, la Biblioteca en horizontal muestra portadas y más columnas en tablet, y las pantallas chicas muestran más del título. Si la pantalla tiene la medida de un autoestéreo, la app pregunta una vez cómo mostrarse.
- **Karaoke para leer de lejos:** muestra toda la letra en grande y se puede deslizar, con o sin sincronización; si está sincronizada, sigue la canción.
- **Coche:** Modo Coche más grande con letra y diseño apaisado, letras más grandes en pantallas de radio y opción Seguir sonando al encender.

### Corregido
- Los botones del widget abrían el reproductor en lugar de solo obedecer.
- El widget se quedaba desactualizado si la música seguía con la app cerrada.
- Karaoke: el gesto de regresar no funcionaba, y la flecha y la X quedaban encimadas con la barra de estado.
- Listas: al arrastrar una canción podía moverse otra, el corazón no respondía y las canciones nuevas no siempre quedaban al final.
- Favoritos: la flecha de regresar no hacía nada, y eliminar borraba el archivo sin pedir confirmación.
- Portadas: ya no aparece un error si la revisión empieza con la app en segundo plano.

## [2.2.9] - 2026-11-04

### Corregido
- **Android 12 y anteriores:** la búsqueda daba error y la app se cerraba al descargar. Ya funcionan también en autoestéreos y equipos con esas versiones.
- Si falta una función en el sistema, la app muestra un aviso en lugar de cerrarse.
- Recuperar respaldo: el botón para descargar las canciones podía no aparecer con respaldos pequeños.

## [2.2.8] - 2026-11-04

### Corregido
- La revisión de portadas sigue en segundo plano y con el teléfono bloqueado, con una notificación que muestra el avance y permite detenerla. Si se corta el Wi-Fi, continúa sola al volver.

## [2.2.7] - 2026-11-04

### Añadido
- **Revisar portadas:** en Ajustes › Mantenimiento de biblioteca se ve el avance y si está en pausa, con un botón para iniciar la revisión.

### Corregido
- La revisión de portadas reintenta si falla la conexión o el catálogo, y continúa sola al volver el Wi-Fi.

## [2.2.6] - 2026-11-04

### Añadido
- **Portadas de mayor calidad:** se usa la portada oficial del álbum o sencillo cuando coinciden artista, título y duración; si no, la imagen de YouTube más grande disponible, sin franjas negras.
- Las canciones ya descargadas se revisan solas en segundo plano, solo con Wi-Fi. Las portadas elegidas a mano no se reemplazan.
- Las canciones sin álbum lo reciben si la búsqueda encuentra uno con certeza.
- Al importar se reconocen las portadas que están junto al audio y las que van dentro del archivo.

### Cambiado
- **Portadas con nombre legible:** cada imagen se llama igual que su canción, también las que ya tenías.

### Corregido
- Portadas vacías o dañadas: se vuelven a descargar.

## [2.2.5] - 2026-11-04

### Cambiado
- **Calidad de descarga simplificada:** quedan Baja y Normal. «Alta» se quitó porque YouTube entregaba lo mismo que Normal; quien la tenía elegida pasa a Normal.

### Corregido
- Cierre inesperado que podía ocurrir al abrir la app.

## [2.2.4] - 2026-11-03

### Añadido
- **Normalización de volumen real** (sonoridad por canción, ITU-R BS.1770): baja las canciones fuertes y sube las bajas con limitador. Las canciones existentes se miden en segundo plano.
- **Recuperar respaldo:** botón «Descargar N canciones» para bajar los audios de las canciones importadas desde una copia de seguridad.
- **Idioma inglés** con selector Español / English en Ajustes › Apariencia.
- **Acerca de** con búsqueda de actualizaciones en GitHub, descarga e instalación del APK desde la app, y aviso automático de nueva versión (máx. 1 vez al día).

### Cambiado
- Descargas limitadas a **3 simultáneas**; el resto espera en cola.
- Notificaciones de descarga agrupadas: aviso con sonido al iniciar (con «Cancelar»), progreso silencioso «X de N» y aviso final con resumen y «Reintentar fallidas».
- Pantalla de Ajustes organizada en **secciones** desplegables.

### Corregido
- Los clips de menos de 1 minuto ya no se marcan por error como descarga incompleta.
- La normalización anterior solo subía +3 dB a todo por igual y a veces no se activaba.

## [2.2.3] - 2026-11-03

### Corregido
- **Fix:** Corrección de visibilidad del botón "Reproducir todo" y pestañas de categorías al ejecutar búsquedas desde el historial reciente.

### UI/UX
- Homologación del flujo de resultados de búsqueda entre entrada manual y recientes.

## [2.2.2] - 2026-10-23

### Añadido
- Botón **Compartir la app** en Ajustes.

## [2.2.1] - 2026-10-23

### Añadido
- Opción **Apoya OfflineTune** en Ajustes (Ko-fi).

### Cambiado
- Ajustes en el pie de la pantalla de Ajustes.

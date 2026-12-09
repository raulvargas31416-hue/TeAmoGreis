# Para Greis — V8 Mobile

Versión de una sola canción, optimizada para móviles. Incluye la primera canción completa, su portada, el mensaje de voz, las cuatro fotografías personales y las secciones y animaciones románticas de V7.

## Publicar la nueva versión (importante)

1. Descomprime el ZIP. Sube el contenido de la carpeta `Para_Greis_Web_V8` al alojamiento, con `index.html`, `v8.html`, `assets/`, `css/` y `js/` al mismo nivel. Reemplaza la publicación anterior por esta carpeta limpia; no subas solamente el ZIP ni el HTML. Guarda tus versiones anteriores como respaldo. No es necesario instalar npm.
2. Desde el celular abre la dirección de tu sitio terminada en `/v8.html`, por ejemplo `https://tu-sitio.example/v8.html`. Este archivo alternativo es idéntico a `index.html` y tiene una ruta nueva, para evitar una copia antigua del HTML en caché. El código, el CSS y los audios también tienen nombres nuevos. En el reproductor debe aparecer **V8 · MÓVIL**. Si no lo ves, el navegador o el alojamiento sigue sirviendo otra publicación.
3. Abre el enlace en Safari o Chrome, no en un visor de ZIP, vista previa de mensajería ni editor de archivos. Toca el regalo. La página no espera a que se descargue la música. Si la reproducción automática está restringida, toca el control ▶ en «Nuestra canción».
4. Si la conexión es lenta, el audio sigue cargando: no se reinicia ni se cancela automáticamente. Después de unos diez segundos de espera aparecerán opciones adicionales. Pulsa **Cargar audio completo** si tu alojamiento falla al servir fragmentos; se descarga el mismo MP3 y luego puedes pulsar ▶. Puedes cancelar esta descarga manual. El enlace **Abrir audio directamente** permite probar el archivo por separado.
5. Al reproducir el mensaje de voz se pausa la canción, y viceversa. La canción se repite. Ambos usan los controles nativos del navegador; no existe navegación entre pistas.

## Archivos y personalización

- `assets/musica-v8.mp3`: única canción, Die for you my Greis — The Weeknd.
- `assets/portada.jpg`: única portada de la canción. Puedes reemplazar esta imagen.
- `assets/voz-v8.mp3`: mensaje de voz completo.
- `assets/fotos/`: las cuatro fotos.
- `js/config-v8.js`: textos, fechas, nombre y datos de la canción (objeto individual `cancion`).
- `js/app-v8.js`: interacciones y reproducción. `css/style-v8.css`: diseño.
- `assets/lirios/`, `assets/jardin/`, `assets/cierre/`: las ilustraciones utilizadas.
- `servidor_local.py`: utilidad para probar el proyecto en una red local de confianza.

## Si no suena en el sitio publicado

Abre en una pestaña independiente la URL de `assets/musica-v8.mp3` de tu sitio. Debe reproducirse o descargarse como MP3, no devolver un error 404 ni una página HTML. El alojamiento debe servir `Content-Type: audio/mpeg` y admitir solicitudes HTTP Range con respuesta 206 y Content-Range coherente. Esto es importante en Safari. Si falla, revisa el alojamiento o utiliza el modo de descarga completa incluido. No se puede confirmar la causa del fallo de tu publicación sin conocer su dirección y las respuestas del servidor.

## Prueba local en un celular

Desde la carpeta que contiene el HTML, ejecuta `python servidor_local.py 8000` (o `py servidor_local.py 8000` en Windows). En la misma red Wi-Fi de confianza, abre `http://IP-DE-TU-PC:8000/v8.html` desde el celular; obtén la IP de tu PC con `ipconfig` en Windows. Permite la conexión local en el firewall si es necesario. Cierra el servidor con Ctrl+C al terminar. Este servidor solo es para pruebas y expone los archivos del proyecto a los dispositivos de la red.

## Optimización

- MP3 musical recodificado desde el original V5 a 64 kbps CBR, 32 kHz, estéreo conjunto; voz a 48 kbps CBR, 24 kHz, mono. Ambos completos. La compresión es con pérdida para priorizar la carga móvil.
- Únicamente dos archivos de audio y una portada musical. Eliminados recursos florales antiguos sin referencias y código obsoleto del reproductor.
- Audio con `preload="none"` y reproducción progresiva gestionada por el navegador. Sin precarga de las pistas ni temporizador de cancelación. Modo manual de descarga completa y diagnóstico de errores.
- Tipografías externas opcionales sin bloquear el renderizado. Menos partículas, menor uso de filtros en móvil, transición del regalo de 1.25 segundos; se conservan las principales animaciones y los textos.
- CSS, JavaScript y audios versionados; archivo alternativo `v8.html` para evitar archivos antiguos en caché.

## Verificación

Se comprobó el código JavaScript con Node, la duración de ambos MP3 con FFprobe, y las respuestas 206 del servidor de prueba para ambos archivos. Las interacciones, reproducción de música y voz, pausa mutua, apertura de cartas y ausencia de desbordamiento horizontal se probaron en Chromium con perfiles iPhone 13, Pixel 7 y escritorio, usando los mismos recursos incrustados en una vista de prueba. La navegación directa a localhost está bloqueada por la política del navegador de este entorno, por lo que no se probó la descarga HTTP real en ese navegador, ni en un iPhone físico ni en el alojamiento del usuario.

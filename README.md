# Agenda de El Viso · Ayuntamiento de El Viso

Aplicación web progresiva (PWA) estática en HTML, CSS y JavaScript puro, pensada para alojarse en **GitHub Pages** y mostrar en tiempo real los eventos que se apuntan en la hoja de cálculo **Agenda de Eventos - El Viso** (Google Drive).

## Archivos del repositorio

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa: diseño, lectura del Excel, avisos, calendario y compartir. |
| `sw.js` | Service Worker (caché `agenda-el-viso-v11`). Red primero para la página, caché si no hay conexión. |
| `manifest.json` | Permite instalar la agenda como app en el móvil. |
| `icon-192.png`, `icon-512.png` | Iconos redondos con fondo transparente (uso normal: ordenador, accesos directos). |
| `icon-maskable-192.png`, `icon-maskable-512.png` | Iconos cuadrados a sangre con fondo blanco y el escudo centrado (zona segura del 80 %). Android los recorta en círculo; son los que se ven en el móvil. **No deben tener fondo transparente.** |
| `apple-touch-icon.png` | Icono para «Añadir a pantalla de inicio» en iPhone (fondo opaco). |
| `cabecera.jpg` | Foto de cabecera. |
| `escudo.png` | Escudo de la cabecera, ya centrado y con el tamaño correcto dentro del círculo. |
| `logo.jpg` | Escudo original (ya no lo usa la web; se conserva como archivo de origen). |
| `fonts/` | Tipografía Plus Jakarta Sans (licencia SIL OFL) alojada en el propio repositorio: sin depender de Google y con la agenda funcionando sin conexión. |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual, sin Jekyll. |

> Cuando cambies `index.html` u otros archivos, sube también `sw.js` con el número de versión de la caché aumentado (`v11` → `v12`) para que los móviles reciban el cambio al instante.

## Funciones

- Barra de búsqueda sobre la cabecera: busca por título, fecha ("viernes", "4 dic", "diciembre", "4/12"), descripción, lugar, hora y programa, sin distinguir mayúsculas ni tildes. Con varias palabras, deben aparecer todas.
- Cabecera parcialmente fija: al bajar, la foto sube como un bloque entero junto con el escudo, el título y el subtítulo, hasta quedar fija su mitad inferior con la barra de búsqueda, y justo debajo el mes en curso.
- Una tarjeta por evento: fecha, hora, lugar, inscripción, descripción y programa desplegable.
- Avisos: **Hoy**, **Mañana**, **Esta semana** (próximos 7 días) y **En curso** (eventos de varios días ya iniciados).
- Franja «La agenda de hoy» bajo la cabecera: fila deslizable hacia los lados (si hay más de tres, la cuarta asoma a medias para indicar que hay más) con bolas con el emoji de los eventos que llevan hoy la etiqueta «Hoy». Al tocar una, la página baja hasta ese evento y lo resalta un momento. Se oculta si hoy no hay ninguno y mientras se usa el buscador.
- La ubicación de cada evento es un enlace que abre el mapa del móvil.
- Si la agenda se queda abierta, al volver a ella se actualiza sola: recalcula las etiquetas al cambiar el día y vuelve a leer el Excel si han pasado más de 30 minutos.
- **Página de revisión** (solo para quien mantiene la hoja): añade `#revisar` al final de la dirección (`…/agenda/#revisar`). Muestra qué filas ignora la app y por qué, cabeceras mal escritas, fechas o programaciones que no cuadran, horas sin formato, carteles no válidos, duplicados y otras notas. Incluye un botón «Copiar informe» para pasárselo a Gemini.
- **Agenda de la semana** (para publicaciones en redes): añade `#semana` al final de la dirección (`…/agenda/#semana`). Genera imágenes de 1080×1350 con las actividades de la semana natural (de lunes a domingo), con selector «Esta semana / Próxima semana». Es una **plantilla fija**: todas las medidas (tamaños de letra, filas, márgenes, alturas) están como constantes al principio del bloque «AGENDA DE LA SEMANA» de `index.html` y no cambian según el contenido.
  - Cabecera: foto con un velo suave, escudo, título **AGENDA SEMANAL** y el rango de fechas.
  - Los eventos activos **4 días o más** dentro de esa semana (un belén «todos los días», un taller «del lunes al viernes») van primero, sin cuadro de día, alineados a la izquierda con los cuadros de día, con su etiqueta («Todos los días», «Del lunes al viernes»…) bajo el título. El umbral se cambia con `FEATURED_MIN_DAYS`.
  - El resto, por días, con cuadro de día a la izquierda. En todas las filas el cuadro del día, la bola del emoji y la primera línea del título se alinean por arriba; la hora va siempre alineada a la derecha, a la altura de la primera línea, y el título ocupa como máximo dos líneas (si no cabe, se acorta con «…»).
  - Bajo el título, en pequeño, aparece el lugar del evento (columna `Lugar`). Se desactiva con `SHOW_LOCATION = false` en `index.html`.
  - Si hay muchas actividades, hace un carrusel de varias imágenes sin partir un día entre dos imágenes (salvo que no quepa en una sola). El contador (1/3, 2/3…) está en la barra inferior, junto a la dirección de la agenda, que va bajo la frase «La agenda de El Viso siempre al día:».
  - Botones: **Compartir imágenes** (menú del móvil, si el dispositivo lo permite), **Descargar** cada imagen y **Copiar texto** (pie de foto con las actividades y el enlace). Los eventos de 2 o 3 días cuya programación no se reconoce aparecen únicamente en su primer día.
- En eventos de varios días, si la programación incluye fechas del tipo «Jueves 3, a las 17:30h» o «viernes 25 de diciembre» y todas coinciden con el calendario, los avisos Hoy/Mañana/Esta semana se calculan con esas fechas reales. Si no se reconocen, se mantiene «En curso».
- Enlaces pulsables en la descripción, el programa y la inscripción: direcciones web (con o sin `https://`), correos, teléfonos españoles de 9 dígitos (`tel:`) y números precedidos de la palabra «WhatsApp» (abren un chat de WhatsApp).
- La bola del emoji puede tomar un tono suave según el color del emoji: se controla con `TINT_EMOJI_BALLS` al principio del script de `index.html` (activado; pon `false` para volver al gris).
- Botón **Ver cartel** (si el evento tiene cartel) que lo abre a pantalla completa.
- Botón **Guardar**: en Android abre directamente Google Calendar; en iPhone/iPad descarga el evento para el Calendario de Apple y avisa; en ordenador muestra un menú con las dos opciones.
- Botón **Compartir**: abre el menú del móvil (WhatsApp, Telegram, SMS…) con un mensaje de texto con emojis y toda la información del evento. Termina con un único enlace a la agenda. Si el dispositivo no lo permite, copia el texto.
- Se guarda el último listado en el móvil: si no hay cobertura, se muestra con el aviso "Sin conexión".
- Los títulos escritos todo en mayúsculas se muestran con mayúscula inicial por palabra. Se puede desactivar con `NORMALIZE_UPPERCASE_TITLES = false` en `index.html`.

## Estructura de la hoja de cálculo (`Eventos`)

La web lee la pestaña `Eventos` (la hoja debe estar compartida como «cualquiera con el enlace puede ver»). Columnas:

| Columna | Descripción | Ejemplo |
|---|---|---|
| `Emoji` | Icono representativo del acto | `🎄` |
| `Titulo` | Nombre del evento | `Inauguración del alumbrado navideño y el Belén` |
| `Fecha_Inicio` | Fecha de inicio (`AAAA-MM-DD`) | `2026-12-04` |
| `Fecha_Fin` | Fecha de fin (`AAAA-MM-DD`); si se deja vacía, es el mismo día | `2026-12-04` |
| `Hora` | Hora de inicio o tramo (`18:00 a 20:00 h`) | `18:00 h` |
| `Lugar` | Ubicación (opcional) | `Plaza de la Constitución` |
| `Programa` | Una actividad por línea (`Alt+Enter` dentro de la celda), o separadas por `\|` (opcional). Se muestran como lista con puntos | `18:00 h · El Belén` ↵ `18:30 h · Alumbrado` |
| `Inscripcion` | Instrucciones o enlace (opcional) | `En el Ayuntamiento hasta el 2 de diciembre` |
| `Descripcion` | Resumen breve. Se muestra dividido en párrafos: uno por frase y uno por cada salto de línea | `Inauguración del Belén y encendido oficial.` |
| `Cartel` | Enlace al cartel del evento (opcional). Aparece el botón «Ver cartel» | `https://drive.google.com/file/d/…/view` |

### Carteles

1. Sube el cartel (mejor JPG o PNG) a una carpeta de Google Drive compartida como **«Cualquier persona con el enlace: Lector»**.
2. Copia el enlace del archivo y pégalo en la columna `Cartel` de esa fila **como texto** (que se vea `https://drive.google.com/...`, no como «chip» de archivo).
3. También valen un enlace `https://` a una imagen o el nombre de un archivo subido al repositorio (por ejemplo `carteles/belen.jpg`).

Si la columna `Cartel` no existe o está vacía en una fila, el botón no aparece.

La columna `Tipo` ya no se usa: puede quedarse en la hoja sin problema.

Las filas sin título o con la fecha de inicio ilegible se ignoran; en ese caso aparece un aviso en la consola del navegador con el número de fila.

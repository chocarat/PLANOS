# PLANOS

App de la suite JPARQ+ para croquizar plantas en campo con el móvil o la tablet. Versión 1.13.

**App:** https://chocarat.github.io/PLANOS/index.html

## Estructura
Inicio (expedientes) > Expediente (Datos generales, Plantas) > Planta (habitaciones) > Croquizador. Ajustes: estudio, técnico, carpeta de guardado, intercambio, copia de seguridad y valores por defecto (espesor de muros y tabiques, ancho y alto de puerta, tamaño de pilar, tolerancia).

## Novedades de la 1.13 (17/12/2026)
- Mano alzada con Apple Pencil: el lienzo se reajusta cuando cambia de tamaño (por ejemplo, al aparecer la barra de notas), de modo que el trazo coincide con la punta del lápiz, también con zoom. Mientras se usa el lápiz se ignoran los toques con la palma o el dedo.
- Altura de techo por habitación, junto al nombre. Las habitaciones nuevas heredan la última introducida (editable) y se muestra en el título de la hoja del PDF.
- Ventanas con alto, antepecho y persiana (también en ventanas de esquina). Cada ventana nueva sale con el ancho, alto, antepecho y persiana de la última editada.
- Puertas con alto, 2,03 m por defecto (configurable en Ajustes).
- Referencias de huecos con variantes: la referencia base se asigna por ancho (V1, V2, P1...). Si en la misma planta hay huecos del mismo ancho con distinto alto o antepecho, pasan a V1.1, V1.2, P1.1... y se añade «p» a las ventanas con persiana (V1.1p). Se recalcula sola en el dibujo, en el recuento y en el PDF.
- Resumen de carpinterías al final del PDF: tabla por planta con código, tipo, ancho, alto, antepecho, persiana, unidades y habitaciones. Incluye puertas, ventanas, ventanas de esquina y armarios (con fondo); no incluye sanitarios. Los huecos compartidos entre habitaciones cuentan una vez.

## Novedades de la 1.12
- Cambio de espesor en escalón: cada tramo se dibuja con su propio espesor, la cara interior queda recta y la variación va hacia fuera. Solo se hace inglete en las esquinas reales.
- Enlace visual de puertas: al enlazar habitaciones por una puerta se toca la puerta sobre el dibujo de cada habitación (se marca en naranja), sin elegir códigos de una lista.
- Muros casi alineados al fundir la planta: se iguala la cara exterior engrosando el tramo más interior, sin mover habitaciones ni cambiar las medidas interiores (tolerancia mínima de 10 cm; solo entre muros del mismo tipo).
- Cotas sin solapes en los PDF: se colocan en un sitio libre, evitando textos, puertas, armarios y pilares.
- Exportación a DXF de la planta conjunta (botón «DXF»): metros, escala 1:1, con capas (muros, tabiques, interior, huecos, puertas, ventanas, armarios, sanitarios, pilares, cotas y textos).

## Funciones
- Dibujo a mano alzada y rectificado automático (0°, 90°, 45°).
- Medidas por lado con láser (m o cm).
- Cierre del polígono: ángulos fijos, error de cierre en cm, reparto proporcional; un lado sin medir se calcula.
- Cotas longitudinales entre lados para deducir lados sin medir.
- Espesor de muros y tabiques, con valores por defecto y ajuste por lado.
- Puertas (batiente simple, doble y corredera), ventanas y armarios, con recuento por habitación.
- Sanitarios (WC, bidé, lavabo, bañera y ducha) pegados a muros o tabiques; bañera y ducha ajustables como armarios.
- Pilares rectangulares o redondos, con cotas a los muros.
- Superficie y perímetro por habitación y por planta.
- Habitaciones contiguas enlazadas por puerta o por cota, y planta conjunta fundida a partir de las fichas, con ajuste manual de nodos.
- PDF A4 a escala con cotas (por planta o por expediente) y resumen de carpinterías.
- DXF de la planta conjunta.
- Intercambio entre dispositivos (`Intercambio/plan-*.json`), copia automática y exportar/importar JSON.
- Datos guardados en el propio dispositivo; no se envía nada a ningún servidor.
- Guía de uso (`guia.pdf`) desde el botón «?». Pendiente de reflejar las novedades de la 1.13.

## Archivos
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `guia.pdf`.

## Compatibilidad
- Android (Chrome): selección de carpeta de guardado, intercambio y copia automática.
- iPad / iPhone (Safari): la app funciona y genera PDF y DXF, pero Safari no permite elegir carpeta; los archivos van a Descargas. Los datos viven solo en el navegador, así que conviene exportar el expediente al terminar. Safari y la web app instalada en la pantalla de inicio guardan los datos por separado.

## Pendiente
Integración con CROQUIS, actualización de la guía, validación de la alineación de muros con un levantamiento real y lectura directa del láser Leica DISTO D1 por Bluetooth (solo Chrome en Android).

## Aviso
No borrar los datos del sitio `chocarat.github.io`: las apps comparten dominio. Se recomienda guardar copia JSON antes de usar la app en obra.

## Licencia
MIT. Ver el archivo `LICENSE`.

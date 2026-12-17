# PLANOS

App de la suite JPARQ+ para croquizar plantas en campo con el móvil. Versión 1.12.

**App:** https://chocarat.github.io/PLANOS/index.html

## Estructura
Inicio (expedientes) > Expediente (Datos generales, Plantas) > Planta (habitaciones) > Croquizador. Ajustes: estudio, técnico, carpeta de guardado, intercambio, copia de seguridad y valores por defecto (espesor de muros y tabiques, ancho de puerta, tamaño de pilar, tolerancia).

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
- Habitaciones contiguas enlazadas por puerta o por cota, y planta conjunta fundida a partir de las fichas.
- PDF A4 a escala con cotas (por planta o por expediente).
- DXF de la planta conjunta.
- Intercambio entre dispositivos (`Intercambio/plan-*.json`), copia automática y exportar/importar JSON.
- Datos guardados en el propio dispositivo; no se envía nada a ningún servidor.
- Guía de uso (`guia.pdf`) desde el botón «?». Pendiente de actualizar a la 1.12.

## Archivos
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `guia.pdf`.

## Pendiente
Integración con CROQUIS y actualización de la guía.

## Aviso
No borrar los datos del sitio `chocarat.github.io`: las apps comparten dominio. Se recomienda guardar copia JSON antes de usar la app en obra.

## Licencia
MIT. Ver el archivo `LICENSE`.

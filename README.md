# PLANOS

App de la suite JPARQ+ para croquizar plantas en campo con el móvil. Versión 1.11.

**App:** https://chocarat.github.io/PLANOS/index.html

## Estructura
Inicio (expedientes) > Expediente (Datos generales, Plantas) > Planta (habitaciones) > Croquizador. Ajustes: estudio, técnico, carpeta de guardado, intercambio, copia de seguridad y valores por defecto (espesor de muros y tabiques, ancho de puerta, tamaño de pilar, tolerancia).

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
- PDF A4 a escala con cotas (por planta o por expediente).
- Intercambio entre dispositivos (`Intercambio/plan-*.json`), copia automática y exportar/importar JSON.
- Datos guardados en el propio dispositivo; no se envía nada a ningún servidor.
- Guía de uso (`guia.pdf`) desde el botón «?».

## Archivos
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `guia.pdf`.

## Pendiente
DXF para AutoCAD e integración con CROQUIS.

## Aviso
No borrar los datos del sitio `chocarat.github.io`: las apps comparten dominio. Se recomienda guardar copia JSON antes de usar la app en obra.

## Licencia
MIT. Ver el archivo `LICENSE`.

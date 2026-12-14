# PLANOS

App de la suite JPARQ+ para croquizar plantas en campo con el móvil. v0.2 (fase 1).

**App:** https://chocarat.github.io/PLANOS/index.html

## Estructura
Inicio (expedientes) > Expediente (Datos generales, Plantas) > Planta (habitaciones) > Croquizador. Ajustes: estudio, técnico, carpeta de guardado, intercambio, copia de seguridad.

## Funciones
- Dibujo a mano alzada y rectificado automático (0°, 90°, 45°).
- Medidas por lado con láser (m o cm).
- Cierre del polígono: ángulos fijos, error de cierre en cm, reparto proporcional; un lado sin medir se calcula.
- Superficie y perímetro por habitación y por planta.
- PDF A4 a escala con cotas (por planta o por expediente).
- Intercambio entre dispositivos (`Intercambio/plan-*.json`), copia automática y exportar/importar JSON.

## Archivos
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `guia.pdf`.

## Pendiente
Varias habitaciones con espesor de muro, puertas y ventanas, DXF para AutoCAD, integración con CROQUIS.

## Aviso
No borrar los datos del sitio `chocarat.github.io`: las apps comparten dominio.

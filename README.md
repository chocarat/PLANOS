# PLANOS

App de la suite JPARQ+ para croquizar plantas en campo con el móvil o la tablet. Versión 2.0.

**App:** https://chocarat.github.io/PLANOS/index.html

## Estructura
Inicio (expedientes) > Expediente (Datos generales, Plantas) > Planta (habitaciones) > Croquizador. Ajustes: estudio, técnico, carpeta de guardado, intercambio, copia de seguridad y valores por defecto (espesor de muros y tabiques, ancho y alto de puerta, tamaño de pilar, tolerancia).

## Novedades de la 2.0 (18/12/2026)
- Barra de herramientas del croquizador agrupada y plegable: una franja fija (nombre, altura de techo, deshacer, salir, hecho y plegar) y tres grupos (Habitación, Huecos y Elementos) con una sola fila de herramientas visible. El botón ▾ pliega toda la barra y deja el lienzo casi a pantalla completa; la app recuerda si está plegada y qué grupo estaba abierto.
- Puertas correderas exteriores (PE): las hojas deslizan una sobre otra, sin embutirse en el muro. Se indica el número de hojas (2 a 6), que dividen el dibujo en partes iguales, y si llevan persiana (PE1p). Sin antepecho. Salen en la tabla de carpinterías.
- Hueco sin carpintería (H): paso libre en el muro con ancho y alto, que también sirve para enlazar habitaciones. Aparece en la tabla de carpinterías y en el recuento.
- Puertas dobles asimétricas: en la ficha, «Hoja 1» y «Hoja 2» están enlazadas (si una mide 0,70 en una doble de 1,00 m, la otra pasa a 0,30). Cada hoja se dibuja con su ancho y su arco. La tabla lo indica, por ejemplo «Puerta doble (0,70+0,30)», y las dobles distintas reciben referencias diferentes (PD1.1, PD1.2).
- Tabiques sueltos, antepechos y barandillas: tramos libres dentro de la habitación que se dibujan arrastrando el dedo, se ajustan a 0°, 45° y 90° o a las paredes y se pegan a ellas si las tocan. Se pueden mover, estirar desde sus extremos y editar (longitud, espesor, altura y texto). El tabique va con relleno; el antepecho y la barandilla, sin relleno. No descuentan superficie ni entran en las tablas. Salen en el PDF, en la planta conjunta y en el DXF (capas `TABIQUES_SUELTOS`, `ANTEPECHOS` y `BARANDILLAS`).
- La guía de uso se actualizará en una próxima versión.

## Novedades de la 1.14 (18/12/2026)
- Escaleras y huecos de forjado (modo «⬚ Escalera / hueco»): se dibuja a mano alzada un polígono dentro de la habitación, que se rectifica solo (0°, 90°, 45°) y no lleva espesor. Se miden sus lados y se da la distancia a las paredes (0 = pegado). Al mantener pulsado y arrastrar, se pega a ras de las paredes cercanas, como los armarios.
- Dos tipos: hueco de forjado (contorno discontinuo y aspas) y escalera (con nº de peldaños, flecha de sube o baja y texto opcional).
- La superficie del hueco o de la escalera se descuenta de la habitación y de los totales de planta. La ficha y el PDF indican cuánto se ha descontado.
- Aparecen en el PDF de la habitación, en el PDF de la planta conjunta, en el DXF (capas `ESCALERAS` y `HUECOS_FORJADO`), en la planta fundida, en la vista previa y en el recuento. En una planta conjunta ya creada hay que rehacerla para que aparezcan.
- Las distancias a pared de los pilares también admiten 0.

## Novedades de la 1.13 (17/12/2026)
- Mano alzada con Apple Pencil: el lienzo se reajusta cuando cambia de tamaño, de modo que el trazo coincide con la punta del lápiz, también con zoom. Mientras se usa el lápiz se ignoran los toques con la palma o el dedo.
- Altura de techo por habitación, junto al nombre. Las habitaciones nuevas heredan la última introducida (editable) y se muestra en el título de la hoja del PDF.
- Ventanas con alto, antepecho y persiana (también en ventanas de esquina). Cada ventana nueva sale con el ancho, alto, antepecho y persiana de la última editada.
- Puertas con alto, 2,03 m por defecto (configurable en Ajustes).
- Referencias de huecos con variantes: la referencia base se asigna por ancho (V1, V2, P1...). Si en la misma planta hay huecos del mismo ancho con distinto alto o antepecho, pasan a V1.1, V1.2, P1.1... y se añade «p» a las ventanas con persiana (V1.1p).
- Resumen de carpinterías al final del PDF: tabla por planta con código, tipo, ancho, alto, antepecho, persiana, unidades y habitaciones. Los huecos compartidos entre habitaciones cuentan una vez.

## Novedades de la 1.12
- Cambio de espesor en escalón: cada tramo se dibuja con su propio espesor, la cara interior queda recta y la variación va hacia fuera.
- Enlace visual de puertas: al enlazar habitaciones por una puerta se toca la puerta sobre el dibujo de cada habitación, sin elegir códigos de una lista.
- Muros casi alineados al fundir la planta: se iguala la cara exterior engrosando el tramo más interior, sin mover habitaciones ni cambiar las medidas interiores (tolerancia mínima de 10 cm; solo entre muros del mismo tipo).
- Cotas sin solapes en los PDF.
- Exportación a DXF de la planta conjunta: metros, escala 1:1, con capas.

## Funciones
- Dibujo a mano alzada y rectificado automático (0°, 90°, 45°).
- Medidas por lado con láser (m o cm). Un Leica DISTO X3 o X4 emparejado como teclado Bluetooth escribe la medida en el campo (probado con el X4).
- Cierre del polígono: ángulos fijos, error de cierre en cm, reparto proporcional; un lado sin medir se calcula.
- Cotas longitudinales entre lados para deducir lados sin medir.
- Espesor de muros y tabiques, con valores por defecto y ajuste por lado.
- Puertas (abatible, doble simétrica o asimétrica, corredera embutida y corredera exterior), huecos sin carpintería, ventanas y armarios, con recuento por habitación.
- Sanitarios (WC, bidé, lavabo, bañera y ducha) pegados a muros o tabiques; bañera y ducha ajustables como armarios.
- Pilares rectangulares o redondos, con cotas a los muros.
- Escaleras y huecos de forjado: polígono libre con medidas, distancias a paredes y descuento de superficie.
- Tabiques sueltos, antepechos y barandillas dentro de la habitación.
- Superficie y perímetro por habitación y por planta.
- Habitaciones contiguas enlazadas por puerta o por cota, y planta conjunta fundida a partir de las fichas, con ajuste manual de nodos.
- PDF A4 a escala con cotas (por planta o por expediente) y resumen de carpinterías.
- DXF de la planta conjunta.
- Intercambio entre dispositivos (`Intercambio/plan-*.json`), copia automática y exportar/importar JSON.
- Datos guardados en el propio dispositivo; no se envía nada a ningún servidor.
- Guía de uso (`guia.pdf`) desde el botón «?».

## Archivos
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `guia.pdf`.

## Compatibilidad
- Android (Chrome): selección de carpeta de guardado, intercambio y copia automática.
- iPad / iPhone (Safari): la app funciona y genera PDF y DXF, pero Safari no permite elegir carpeta; los archivos van a Descargas. Los datos viven solo en el navegador, así que conviene exportar el expediente al terminar. Safari y la web app instalada en la pantalla de inicio guardan los datos por separado.

## Pendiente
Integración con CROQUIS, validación de la alineación de muros con un levantamiento real, lectura directa de los Leica DISTO D1 y D2 por Bluetooth (solo Chrome en Android; el X3 y el X4 ya funcionan como teclado Bluetooth) e introducción de descuadres (triángulos y diagonales en las esquinas).

## Aviso
No borrar los datos del sitio `chocarat.github.io`: las apps comparten dominio. Se recomienda guardar copia JSON antes de usar la app en obra.

## Licencia
MIT. Ver el archivo `LICENSE`.

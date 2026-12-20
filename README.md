# PLANOS

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

App de la suite JPARQ+ para croquizar plantas en campo con el móvil o la tablet. Versión 2.4.

**App:** https://chocarat.github.io/PLANOS/index.html

## Estructura
Inicio (expedientes) > Expediente (Datos generales, Plantas) > Planta (habitaciones) > Croquizador. En cada habitación hay además un botón 📷 (fotos en ráfaga) y 🖼 (galería). Ajustes: estudio, técnico, carpeta de guardado, intercambio, copia de seguridad y valores por defecto (espesor de muros y tabiques, ancho y alto de puerta, tamaño de pilar, tolerancia).

## Novedades de la 2.4 (20/12/2026)
- Resumen de superficies: nueva hoja en el PDF con la superficie útil de cada habitación y de cada planta. Las escaleras se suman aparte (útil + escaleras = total de la planta) y los huecos de forjado descontados se indican como nota; si el expediente tiene varias plantas, se añade el total de la vivienda. La ficha de la planta muestra también la superficie útil más las escaleras.
- Escaleras con recorrido: en la ficha de una escalera, «✎ Dibujar recorrido» permite trazar con el dedo o el ratón la línea de marcha, del arranque al final. La app endereza el trazo, lo alarga hasta las paredes y lo centra en el hueco. «Quitar recorrido» vuelve a la flecha simple.
- Ficha con ancho de tramo (cm) y opción de meseta o peldaños en los giros. Los peldaños se dibujan perpendiculares al recorrido y se reparten en proporción a la longitud de cada tramo, de modo que la huella sale casi igual en todos. En las escaleras de ida y vuelta, el ojo queda sin peldaños.
- La ficha indica el número de tramos y la huella media, con un aviso si queda fuera de 22 a 34 cm.
- Con mesetas en los giros, el tramo central lleva peldaños cuando mide más de dos veces el ancho del tramo; si no, queda como meseta.
- Reparto editable por tramo: con los botones − y + se fija el número de peldaños de un tramo (0 lo convierte en meseta) y el resto de tramos se reparte los que faltan. «Auto» devuelve el tramo al reparto proporcional. El número total de peldaños no cambia.
- Los peldaños, la flecha, la huella media y el número de tramos salen en el PDF de la habitación, en la planta conjunta y en el DXF (capa `ESCALERAS`). Una planta conjunta ya creada hay que rehacerla para que recoja el recorrido.
- Principio de uso: la entrada es rápida y mínima (basta el polígono y el número de peldaños); el recorrido, el ancho y el reparto son opcionales y se pueden completar o corregir después, con notas y fotos para las particularidades.

## Novedades de la 2.3 (19/12/2026)
- Detalles con foto: en el croquizador, el modo «📍 Detalle» coloca un marcador numerado en un punto de la habitación y abre la cámara para una foto. Cada detalle admite una nota de texto, con dictado. Se puede repetir la foto, mover el marcador y eliminarlo.
- Las fotos de detalle se guardan con el nombre `Det_Planta_Habitación_nº.jpg` en la subcarpeta `Fotos`.
- En el PDF, los marcadores salen numerados en el croquis de la ficha de la habitación y, justo detrás de la ficha, una hoja «Detalles» con cada foto (6 por página), su número y su nota. No aparecen en la planta conjunta.

## Novedades de la 2.2 (19/12/2026)
- Fotos en ráfaga por habitación: el botón 📷 abre la cámara trasera; un toque hace una foto y mantener pulsado dispara en ráfaga. Prioriza la rapidez sobre la calidad (máximo 1.600 px, JPEG).
- Nombre de archivo `Planta_Habitación_001.jpg`. Si hay habitaciones con el mismo nombre en una planta, se añade `_1`, `_2`… al nombre de la habitación. El contador no se repite aunque se borren fotos.
- Las fotos no van en el JSON del expediente: se guardan en la subcarpeta `Fotos` de la carpeta de guardado, y se sincronizan con la carpeta como el resto de archivos. Sin permiso o sin carpeta quedan pendientes en el dispositivo, con un botón «Guardar ahora».
- Galería por habitación (🖼): miniaturas, borrado de fotos y opción de incluir o no la hoja de fotos en el PDF.
- Hoja de contactos en el PDF, detrás de cada ficha de habitación, con 12 fotos por página y su nombre debajo.

## Novedades de la 2.1 (19/12/2026)
- Planta conjunta en PDF con cotas generales a cara interior: cadena de cotas parciales en cada lado de la fachada y cota total. El botón «📏 Cotas» de la planta conjunta alterna entre cotas generales, por habitación y ambas.
- DXF de la planta conjunta con muros y tabiques fundidos en una sola polilínea de contorno (capa `MUROS_TABIQUES`). Los muros continuos o solapados se unen; puertas, ventanas y huecos van a sus capas e interrumpen el muro; los pilares rectangulares que tocan un muro, un tabique u otro pilar se funden con ellos. Los antepechos y barandillas no se funden.
- Reordenar las plantas de un expediente arrastrando el asa ☰, o invirtiendo el orden de golpe. El PDF y el resumen de carpinterías siguen ese orden.

## Novedades de la 2.0 (18/12/2026)
- Barra de herramientas del croquizador agrupada y plegable: una franja fija (nombre, altura de techo, deshacer, salir, hecho y plegar) y tres grupos (Habitación, Huecos y Elementos) con una sola fila de herramientas visible. El botón ▾ pliega toda la barra y deja el lienzo casi a pantalla completa; la app recuerda si está plegada y qué grupo estaba abierto.
- Puertas correderas exteriores (PE): las hojas deslizan una sobre otra, sin embutirse en el muro. Se indica el número de hojas (2 a 6), que dividen el dibujo en partes iguales, y si llevan persiana (PE1p). Sin antepecho. Salen en la tabla de carpinterías.
- Hueco sin carpintería (H): paso libre en el muro con ancho y alto, que también sirve para enlazar habitaciones. Aparece en la tabla de carpinterías y en el recuento.
- Puertas dobles asimétricas: en la ficha, «Hoja 1» y «Hoja 2» están enlazadas (si una mide 0,70 en una doble de 1,00 m, la otra pasa a 0,30). Cada hoja se dibuja con su ancho y su arco. La tabla lo indica, por ejemplo «Puerta doble (0,70+0,30)», y las dobles distintas reciben referencias diferentes (PD1.1, PD1.2).
- Tabiques sueltos, antepechos y barandillas: tramos libres dentro de la habitación que se dibujan arrastrando el dedo, se ajustan a 0°, 45° y 90° o a las paredes y se pegan a ellas si las tocan. Se pueden mover, estirar desde sus extremos y editar (longitud, espesor, altura y texto). El tabique va con relleno; el antepecho y la barandilla, sin relleno. No descuentan superficie ni entran en las tablas. Salen en el PDF, en la planta conjunta y en el DXF (desde la 2.1, los tabiques sueltos van a la capa `MUROS_TABIQUES`; antepechos y barandillas, a `ANTEPECHOS` y `BARANDILLAS`).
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
- Escaleras y huecos de forjado: polígono libre con medidas, distancias a paredes y descuento de superficie. Las escaleras admiten recorrido dibujado, con peldaños, mesetas y reparto editable por tramo.
- Tabiques sueltos, antepechos y barandillas dentro de la habitación.
- Superficie y perímetro por habitación y por planta, con resumen de superficies en el PDF.
- Habitaciones contiguas enlazadas por puerta o por cota, y planta conjunta fundida a partir de las fichas, con ajuste manual de nodos.
- Fotos en ráfaga por habitación y detalles numerados con foto y nota, con hojas propias en el PDF.
- PDF A4 a escala con cotas (por planta o por expediente), planta conjunta con cotas generales o por habitación, hojas de detalles y de fotos, y resumen de carpinterías.
- DXF de la planta conjunta, con muros y tabiques fundidos.
- Intercambio entre dispositivos (`Intercambio/plan-*.json`), copia automática y exportar/importar JSON.
- Datos guardados en el propio dispositivo; no se envía nada a ningún servidor.
- Guía de uso (`guia.pdf`) desde el botón «?».

## Archivos
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `guia.pdf`.

## Compatibilidad
- Android (Chrome): selección de carpeta de guardado, intercambio, copia automática y cámara de la ráfaga.
- iPad / iPhone (Safari): la app funciona y genera PDF y DXF, pero Safari no permite elegir carpeta; los archivos van a Descargas. Los datos viven solo en el navegador, así que conviene exportar el expediente al terminar. Safari y la web app instalada en la pantalla de inicio guardan los datos por separado. Las fotos no se han probado en Safari; sin carpeta quedan pendientes en el navegador.

## Pendiente
Validación de la alineación de muros con un levantamiento real, lectura directa de los Leica DISTO D1 y D2 por Bluetooth (solo Chrome en Android; el X3 y el X4 ya funcionan como teclado Bluetooth) e introducción de descuadres (triángulos y diagonales en las esquinas).

## Aviso
No borrar los datos del sitio `chocarat.github.io`: las apps comparten dominio. Se recomienda guardar copia JSON antes de usar la app en obra. Las fotos no van en la copia ni en el JSON del expediente: están en la subcarpeta `Fotos` de la carpeta de guardado.

## Licencia
MIT. Ver el archivo `LICENSE`.

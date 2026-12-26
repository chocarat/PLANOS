# PLANOS · Croquis de plantas

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para croquizar plantas en campo: dibujas a mano alzada, la app rectifica los trazos, introduces las medidas con el láser y obtiene superficies, un PDF a escala con resumen de carpinterías, un DXF de la planta conjunta y fotos de apoyo al levantamiento. Además admite croquis, alzados, secciones y detalles acotados, fotocroquis (croquis sobre foto) y una tabla para completar los datos de los huecos.

**Abrir la app:** https://chocarat.github.io/PLANOS/

## Qué hace
- Croquiza cada **habitación** a mano alzada, con el dedo o el lápiz. El contorno se rectifica a 0°, 90° y 45° y las medidas del láser lo ajustan a escala, con el error de cierre repartido.
- Distingue **muros y tabiques** con su espesor, y coloca **huecos y elementos**: puertas (abatible, corredera, corredera exterior, doble, hueco sin carpintería), ventanas (también en esquina), armarios, sanitarios, pilares, escaleras con recorrido, huecos de forjado, tabiques sueltos, antepechos y barandillas.
- **Mide en secuencia** con un láser que funciona como teclado Bluetooth: eliges el orden de los lados y cada medida pasa sola al siguiente.
- Añade a cada planta **croquis, alzados, secciones y detalles** acotados, y **fotocroquis**: una foto sobre la que se ponen cotas, textos, flechas y globos.
- Tiene una **tabla de huecos** editable (apertura, hojas, material, vidrio, persiana, estado) con autorrelleno por referencia.
- **Enlaza** las habitaciones por una puerta compartida o por una pared con cota y las **funde** en una planta conjunta.
- Genera un **PDF A4 a escala** y un **DXF** de la planta conjunta, con capas.
- Hace fotos en ráfaga por habitación y detalles con foto y nota, guardados en la carpeta del expediente.
- **Borrado al toque** de elementos (puertas, ventanas, pilares, escaleras, huecos y tramos) con el botón 🗑 del croquizador.
- **Bloqueo de giro de pantalla** en el croquizador, en los croquis y en los fotocroquis (activado por defecto), para poder girar la tablet al dibujar.
- Funciona sin conexión una vez instalada y no usa librerías externas.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio, por lo que no conviene borrar los datos del sitio.

### Expedientes, plantas y habitaciones
Un **expediente** reúne los datos generales (nombre de la obra, tipo de elemento, fecha, titular, dirección, referencia catastral, plano de situación, fotografías de referencia, logos y valores por defecto). Cada expediente tiene **plantas**, que se pueden reordenar arrastrando, y cada planta tiene sus habitaciones, sus fichas de croquis y sus plantas conjuntas. La lista de expedientes es solo un índice y los datos de cada uno se cargan al abrirlo.

### Valores por defecto por expediente
En Datos generales de cada expediente se definen los espesores de muros (30 cm) y tabiques (10 cm), el ancho (0,72 m) y alto (2,03 m) de puerta, el lado del pilar (0,30 m) y el antepecho de las ventanas (1 m). Cada expediente puede tener los suyos; los expedientes anteriores conservan los valores que había en Ajustes.

### El croquizador
Se dibuja el contorno a mano alzada y se mide cada lado. La barra de herramientas está agrupada en Habitación, Huecos y Elementos, y se puede plegar para dejar el lienzo casi a pantalla completa. El botón 🔒 de la barra bloquea el giro de pantalla (activado al abrirlo).
- **Escala:** un lado sin medir se dibuja discontinuo; con un solo lado sin medir, la app lo calcula. Un botón de medida total deduce los lados intermedios.
- **Huecos:** cada uno lleva un código (P, PC, PE, PD, H, V, VE, AR…). El número se asigna por ancho creciente y las variantes se numeran P1.1, P1.2… según alto, antepecho y los datos de la tabla de huecos.
- **Elementos:** pilares con distancias a paredes, escaleras con recorrido dibujado, peldaños y huella media, hueco de forjado y sanitarios.
- **Notas a mano alzada** y **detalles** con marcador numerado, foto y nota dictada.

### Medición en secuencia con láser
Para un láser que envía la medida como teclado Bluetooth (como el Leica DISTO X4, con la unidad en metros):
1. En el grupo Habitación, **Secuencia**.
2. Se tocan los lados en el orden de medida (globos numerados) o se usan los atajos **Todos** y **Sin medir**.
3. **Medir**: cada medida del láser entra en el lado activo, suena un pitido, vibra y pasa al siguiente. Si el láser no envía Intro, la medida se acepta cuando detecta que llega tecleada de golpe.
4. **Atrás**, **Saltar** y **Terminar**; tocar un globo salta a ese lado. Al acabar se muestra el error de cierre.

### Posicionar huecos con el láser
Cuando ya has medido la habitación y colocado las puertas y ventanas con sus medidas por defecto:
1. En el grupo Habitación, **Posicionar huecos**, y toca el lado. El punto rojo marca la esquina de inicio.
2. Mide hueco a hueco, siempre al borde del hueco: la distancia y el ancho. En las puertas, el ancho es el paso libre (la hoja). En cada distancia eliges **desde dónde** mides: esquina de inicio, hueco anterior (por defecto desde el segundo hueco) o esquina final. Así puedes colocar dos huecos de una pared cada uno desde su esquina.
3. Los tramos se marcan con globos numerados (rojo el actual, verde los hechos). Si el último hueco no se mide desde la esquina final, el resto hasta la esquina no se mide: se calcula y se muestra al terminar.
4. **Saltar** o Intro con el campo vacío mantienen el valor actual (por ejemplo, una puerta normalizada). **Atrás** repite una medida. Las alturas no entran en la serie: se editan en la hoja de cada hueco.
5. Todo el lado se deshace con un solo ↶.

### Croquis, alzados, secciones y detalles
Cada planta admite fichas acotadas que no se funden ni suman superficie.
- **Mano alzada:** el trazo se rectifica a rectas y ángulos rectos, y un trazo redondo se reconoce como círculo. También hay línea, rectángulo, polígono, círculo y arco, con imán a vértices, horizontales y verticales.
- **Cotas:** entre dos puntos (alineada, horizontal o vertical), entre dos lados paralelos (distancia perpendicular), longitud de un lado, radio y diámetro, y desde vértices, centros y cuadrantes.
- **Reproporción:** la primera cota con valor fija la escala y cada cota nueva ajusta el dibujo manteniendo los lados rectos. Si las cotas se contradicen, avisa con el error en cm.
- **Notas a mano** con tres colores, dos grosores y goma.
- **Fotocroquis:** se parte de una foto y se añaden cotas, textos, flechas y globos.
- Salen en el PDF de la planta, una hoja por ficha, a escala 1:N si hay cotas con medida. No generan DXF.

### Tabla de huecos
La pestaña **Huecos** del expediente reúne todos los huecos para completarlos con calma, sobre todo en tablet u ordenador.
- El ancho y la posición son de solo lectura (se editan en el croquizador).
- Editables: alto, antepecho, persiana (casilla y tipo), apertura, hojas (1 a 6), material, vidrio, estado y observaciones. Las correderas no llevan apertura y las hojas de puertas dobles y correderas exteriores salen del levantamiento.
- **Autorrelleno por referencia:** al rellenar un campo se rellenan los huecos de la misma referencia que lo tengan vacío. Si se cambia uno ya rellenado, ese pasa a otro tipo (P1.1 → P1.2).
- Columnas con copia hacia abajo, botón para igualar una referencia entera y exportación a CSV.
- Con datos rellenados, el PDF añade una hoja horizontal de **ficha de huecos y carpinterías**.

### Enlazar y fundir
Las habitaciones se enlazan por una puerta compartida (o un hueco sin carpintería) o por una pared compartida con una cota. **Fundir planta** propone correcciones dentro de una tolerancia, avisa de incoherencias y solapes y crea la planta conjunta, que se puede retocar con nodos y espesores.

### PDF y DXF
- **PDF A4 a escala:** portada opcional con los datos generales, el plano de situación y la fotografía principal; una hoja por planta conjunta y por habitación, con cotas interiores, huecos con su referencia, barra de 1 m y datos del estudio; hojas de detalles y de fotos; fichas de croquis; resumen de carpinterías, resumen de superficies y ficha de huecos.
- **DXF** de la planta conjunta en formato R12, en metros y a escala 1:1, con capas (muros y tabiques fundidos, huecos, puertas, ventanas, armarios, sanitarios, pilares, antepechos, barandillas, escaleras, cotas y textos).

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive (Android con Chrome). La app escribe en ella los PDF, los DXF, las fotos (subcarpeta `Fotos`), la copia automática (`planos-autocopia.json`) y la subcarpeta `Intercambio`, con un JSON por expediente. Sin carpeta, los archivos se descargan.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de expedientes | Recuperar la estructura |
| Exportar JSON | Copia completa de ajustes y expedientes | Copia de seguridad total |
| Intercambio | Un JSON por expediente (`plan-….json`) | Pasar el trabajo entre dispositivos |

Las fotos no van en ninguna copia JSON: están en la subcarpeta `Fotos` de cada expediente.

### Qué funciona en cada dispositivo
| Función | Android (Chrome) | iPad / iPhone (Safari) |
|---|---|---|
| Croquizar, medir, enlazar y fundir | Sí | Sí |
| Carpeta de guardado, copia e intercambio | Sí | No |
| PDF y DXF | Se guardan en la carpeta | Se descargan |
| Láser como teclado Bluetooth | Sí | Sin probar |
| Bloqueo de giro desde la app | Sí (puede pasar a pantalla completa) | No (usar el bloqueo del sistema) |

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil). En Safari, Compartir y Añadir a pantalla de inicio. Para cambiar el icono hay que desinstalar y volver a instalar la app, tras hacer una copia de seguridad.

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso ilustrada (botón ? de la app) |

## Historial de versiones
### v2.23 (26/12/2026)
- **DXF con arcos reales:** los lados curvos de los recintos y de los huecos/escaleras, los muros curvos (cara interior y exterior), las líneas de las ventanas sobre curvas y los barridos de puerta se exportan como arcos (polilíneas con «bulge»), no como polilíneas de tramos cortos. Así en CAD se seleccionan como un solo arco y dan su radio y su centro. La escalera de caracol se exporta con su circunferencia exterior y el poste como círculos (entidad CIRCLE). Los muros se reconstruyen como arcos si cada tramo curvo es un arco de círculo; si no, quedan como polilínea. Unidades: metros, como antes.
- La planta conjunta en PDF y en pantalla no cambia.

### v2.22 (26/12/2026)
- **Escalera de caracol:** nuevo elemento en el grupo «Elementos» (botón «🌀 Caracol»). Se toca el centro dentro de la habitación y se abre su hoja: diámetro exterior, diámetro del poste central, nº de peldaños, giro total (hasta 360°), giro inicial y sentido (horario o antihorario), además de sube/baja y texto. Se dibuja el círculo, los peldaños radiales, la línea de recorrido con su flecha y el poste macizo. Su superficie (πR²) cuenta como escalera, igual que el resto. Aparece en ficha, conjunta, visor y DXF (con el poste como círculo). Se puede mover arrastrándolo con pulsación larga. No se pega a las paredes (la sección es circular).
- **Recorrido de escalera en curva, más fiable:** el reconocimiento automático del arco tolera más temblor del trazo y descarta mejor las rectas. Al terminar el trazo, un aviso indica si se ha reconocido («Recorrido en curva: peldaños radiales») o si parece curvo pero no se ha reconocido.
- **Nuevo botón «⌒ Recorrido curvo»** en la hoja de la escalera: fuerza el arco. Se dibuja un solo trazo del arranque al final y la app traza el arco de círculo que pasa por el inicio, el punto medio y el final, aunque el trazo sea muy irregular. Si no se puede ajustar (trazo casi recto, o que va y vuelve), avisa y permite repetir.

### v2.21 (26/12/2026)
- **Escaleras con peldaños en abanico:** al dibujar el recorrido de una escalera con un trazo en curva (arco de círculo de 35° a 300°), se reconoce como arco y los peldaños salen radiales, repartidos de forma uniforme a lo largo de la línea de recorrido y recortados contra el contorno del hueco (recto o curvo). Un trazo recto o quebrado funciona como hasta ahora. Se guarda también en la planta conjunta.

### v2.20 (26/12/2026)
- **Ventanas y huecos abiertos en lados curvos:** se colocan tocando el lado curvo en los modos «▭ Ventana» y «▯ Hueco». La posición y el ancho se miden a lo largo del arco (cara interior), y se pueden arrastrar por la curva con pulsación larga, como en los lados rectos. Las jambas son radiales y las líneas de la ventana siguen el arco (PDF, visor, DXF y pantalla).
- **Siguen fuera de los lados curvos:** puertas (abatibles, dobles, correderas) y armarios/sanitarios. Si un lado ya los tiene, no se puede curvar hasta borrarlos. En los lados curvos no se muestran las distancias a las esquinas ni funcionan «Secuencia» y «Posicionar huecos».

### v2.19 (26/12/2026)
- **Lados curvos (fase 1):** nuevo modo «⌒ Curva» en el grupo Habitación. Se toca un lado de la habitación (o de una escalera/hueco), aparece un punto azul en el centro del arco y se arrastra para curvarlo hacia fuera o hacia dentro. Máximo un semicírculo (180°). La barra inferior permite dar la **flecha** en cifras, fijar un **semicírculo**, **invertir** el sentido o volver a **recto**.
- **Cálculo:** la superficie suma o resta el segmento circular. El perímetro usa la longitud del arco. En el lado se rotula la cuerda (la medida del láser) y, entre paréntesis, la longitud del arco. Al mover un nodo, el arco conserva su proporción (flecha/cuerda).
- **Dibujo:** muros con espesor concéntricos al arco, también en la planta conjunta, la ficha, el visor y el DXF (polilíneas). Las cotas interiores y los rótulos de la conjunta respetan el recinto curvo.
- **Escaleras y huecos:** el contorno también admite lados curvos; los peldaños se recortan contra la curva (los peldaños en abanico llegarán más adelante).
- **Límites actuales:** no se pueden colocar puertas, ventanas ni armarios sobre un lado curvo (ni curvar un lado que ya los tenga). Partir un lado con «＋ Nodo» o quitar un nodo lo devuelve a recto. Los lados curvos no entran en las correcciones automáticas de medianeras de la fusión.
- Incluye las mejoras de la v2.18 (aviso de superficies en cabecera de la conjunta) y de la v2.17 (rótulos y cotas sin solapes).

### v2.18 (26/12/2026)
- **Aviso de superficies en la conjunta:** si la superficie útil de la planta conjunta difiere de la suma de las fichas, la cabecera de la hoja lo indica a la derecha de la escala: «Planta conjunta con reajustes: superficie ±X m² respecto a las fichas (Y m²), por pequeños reajustes debidos a descuadres». Antes iba al pie y podía cortarse. Compara las habitaciones que siguen existiendo en las fichas.

### v2.17 (26/12/2026)
- **Rótulos de recinto en la conjunta:** el nombre y la superficie se colocan en un lugar donde quepan enteros dentro del recinto, sin pisar muros (propios o de vecinos), puertas y su barrido, escaleras y huecos de forjado, pilares, antepechos, armarios ni sanitarios. Si el recinto es pequeño, el rótulo se reduce hasta un 72 % antes de aceptar un solape; si aun así no cabe, se elige el lugar con menos solape.
- **Cotas interiores:** además de evitar muros, evitan los mismos elementos.

### v2.16 (26/12/2026)
- **Cotas interiores de la conjunta:** ya no se colocan sobre muros ni tabiques (ni propios ni de recintos vecinos, que pueden solaparse cuando hay descuadres). Si en un recinto no hay un sitio limpio para una cota, esa cota se omite.

### v2.15 (26/12/2026)
- **Planta conjunta más limpia:** en la hoja de la conjunta ya no se escribe la información de escaleras, huecos de forjado, antepechos, barandillas y tabiques sueltos (nombre, medidas y superficie): basta con su grafismo. Las hojas de cada habitación siguen mostrándola completa. Se mantienen el nombre y la superficie de cada recinto y las cotas exteriores.
- **Cotas interiores:** en el modo de cotas «generales» se añade a cada recinto su largo y su ancho entre paredes opuestas, con línea fina gris y letra pequeña. Se colocan en un lugar libre, evitando rótulos, huecos y puertas. No salen en los modos «por habitación» y «generales y por habitación», que ya acotan cada lado.

### v2.14 (25/12/2026)
- **Plato de ducha** (antes «Ducha») entre los sanitarios, y selector de **tipo de sanitario** en su ficha: permite convertir, por ejemplo, una bañera en un plato de ducha sin borrarla y volver a colocarla. Si las medidas eran las de serie, pasan a las del nuevo tipo; si las habías cambiado, se conservan.
- **Escala de cada hoja de habitación** contando también el barrido de las puertas, para que los arcos no se salgan del dibujo ni invadan el pie. Si fijas una escala en Ajustes, se respeta.
- **Planta conjunta:** el nombre y la superficie de cada habitación se colocan en un hueco libre, evitando escaleras, huecos, antepechos y puertas. Cuando la suma de superficies de la conjunta difiere de la de las fichas (por retoques o por el fundido), se indica la diferencia al pie. La lista de superficies admite hasta tres líneas.
- **Portada:** el plano de situación y la fotografía se colocan bajo los datos, con su pie justo debajo.
- **Resumen de superficies:** la línea sobre el total ya no atraviesa el texto de «Escaleras».

### v2.13 (24/12/2026)
- **Datos generales ampliados:** nuevos campos de fecha del levantamiento y referencia catastral, plano de situación (con pie opcional) y fotografías de referencia (con pie, ordenables; la primera es la principal).
- **Portada en el PDF:** primera página con título, nombre del expediente, dirección, tipo de elemento, referencia catastral, titular, fecha, logos, plano de situación y primera fotografía. Si hay más fotografías, van en una página aparte («Fotografías de referencia», 6 por página). Se puede desactivar en Datos generales («Incluir portada y fotografías de referencia en el PDF»). La numeración de páginas lo tiene en cuenta.
- Los expedientes anteriores siguen igual: la portada se genera con los datos que tengan.

### v2.12 (23/12/2026)
- **Borrar al toque:** botón 🗑 en la barra superior del croquizador. Con el modo activo, tocar una puerta, ventana, armario, sanitario, pilar, escalera, hueco de forjado o tramo suelto lo borra directamente (↶ lo recupera). Se sale volviendo a pulsar 🗑.

### v2.11 (23/12/2026)
- **Bloqueo de giro de pantalla** (🔒/🔓) en el croquizador de habitaciones, en los croquis y en los fotocroquis, activado por defecto al abrirlos y desbloqueado al cerrarlos.
- Los **valores por defecto** (espesor de muros y tabiques, ancho y alto de puerta, lado del pilar) pasan de Ajustes a los **Datos generales de cada expediente**, con los mismos valores iniciales, y se añade el **antepecho de ventanas** por defecto (1 m).

### v2.10
- **Fotocroquis:** foto sobre la que se ponen cotas, textos, flechas y globos.

### v2.9
- **Posicionar huecos** con el láser (teclado Bluetooth): por cada lado, distancia (desde la esquina de inicio, el hueco anterior o la esquina final, a elegir en cada hueco) y ancho de hueco, medidas al borde del hueco (paso libre en puertas), con globos numerados, pitido y aceptación automática. Un solo ↶ deshace el lado entero.

### v2.8
- Croquis, alzados, secciones y detalles acotados por planta: mano alzada con rectificación, herramientas de dibujo, cotas (distancias entre lados, radios, diámetros, cuadrantes) que reproporcionan el dibujo a escala, notas a mano y una hoja en el PDF.
- Medición en secuencia con láser que funciona como teclado Bluetooth, con globos numerados, pitido y vibración, y aceptación automática de la medida.
- Pestaña **Huecos** con tabla editable: alto, antepecho, persiana, apertura, hojas (1 a 6), material, vidrio, estado y observaciones; autorrelleno por referencia, nuevas variantes (P1.1 → P1.2), copia hacia abajo, igualar referencia y exportación a CSV.
- Hoja horizontal de ficha de huecos y carpinterías en el PDF.
- Guía de uso ilustrada actualizada.

### v2.4
- Escaleras con recorrido dibujado, ancho de tramo, meseta o peldaños en los giros, huella media y reparto editable por tramo, con salida en PDF, planta conjunta y DXF.

### v2.3
- Detalles con marcador numerado, foto y nota dictada, y hoja de Detalles en el PDF.

### v2.2
- Fotos en ráfaga por habitación en la subcarpeta `Fotos`, con galería y hoja de fotos en el PDF.

### v2.1
- Planta conjunta del PDF con cotas generales a cara interior; DXF con muros, tabiques y pilares fundidos en una sola capa; plantas reordenables arrastrando.

### v2.0
- Barra del croquizador agrupada y plegable; correderas exteriores, huecos sin carpintería y puertas dobles asimétricas; tabiques sueltos, antepechos y barandillas.

### v1.14
- Escaleras y huecos de forjado con descuento de superficie.

### v1.x
- Versiones anteriores (sin documentar).

## Autor y licencia
© 2026 Javier Peña Alcalde. Licencia MIT. Sin librerías externas.

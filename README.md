# PLANOS · Croquis de plantas

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para croquizar plantas en campo: dibujas a mano alzada, la app rectifica los trazos, introduces las medidas con el láser y obtiene superficies, un PDF a escala con resumen de carpinterías, un DXF de la planta conjunta y fotos de apoyo al levantamiento. Además admite croquis, alzados, secciones y detalles acotados, fotocroquis (croquis sobre foto) y una tabla para completar los datos de los huecos. Desde la versión 3.0 se puede partir de una **planta boceto** trazada sobre un calco: la app genera los recintos ya enlazados y reparte entre ellos cada medida que tomas.

**Abrir la app:** https://chocarat.github.io/PLANOS/

## Qué hace
- Croquiza cada **habitación** a mano alzada, con el dedo o el lápiz. El contorno se rectifica a 0°, 90° y 45° y las medidas del láser lo ajustan a escala, con el error de cierre repartido.
- Traza una **planta boceto** (muros y tabiques sobre un calco o a mano alzada), genera de golpe todos los **recintos** y **coordina las medidas** entre los que comparten pared.
- Distingue **muros y tabiques** con su espesor, y coloca **huecos y elementos**: puertas (abatible, corredera, corredera doble, corredera exterior, doble, hueco sin carpintería), ventanas (también en esquina), armarios, sanitarios, **encimeras de cocina y aparatos**, pilares, escaleras con recorrido, huecos de forjado, tabiques sueltos, antepechos y barandillas.
- **Mide en secuencia** con un láser que funciona como teclado Bluetooth: eliges el orden de los lados y cada medida pasa sola al siguiente.
- Añade a cada planta **croquis, alzados, secciones y detalles** acotados, y **fotocroquis**: una foto sobre la que se ponen cotas, textos, flechas y globos.
- Tiene una **tabla de huecos** editable (apertura, hojas, material, vidrio, persiana, estado) con autorrelleno por referencia.
- **Enlaza** las habitaciones por una puerta compartida o por una pared con cota y las **funde** en una planta conjunta, que se puede **restituir**: alinear muros, unir tabiques dobles y ajustar sobre un trazo.
- Genera un **PDF A4 a escala** y un **DXF** de la planta conjunta, con capas.
- Hace fotos en ráfaga por habitación y detalles con foto y nota, guardados en la carpeta del expediente.
- **Borrado al toque** de elementos (puertas, ventanas, pilares, escaleras, huecos y tramos) con el botón 🗑 del croquizador.
- **Bloqueo de giro de pantalla** en el croquizador, en los croquis y en los fotocroquis (activado por defecto), para poder girar la tablet al dibujar.
- Trae del **Catastro** la parcela y la huella de los edificios a partir de la referencia catastral (aproximado), para usarlas de fondo en el boceto y en el croquis, para colocar la planta conjunta y para georreferenciarla de forma orientativa.
- Funciona sin conexión una vez instalada y no usa librerías externas. Solo se conecta a internet cuando se pulsa «Traer del Catastro».

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio, por lo que no conviene borrar los datos del sitio. Los datos del navegador son de ese dispositivo y ese navegador: para pasar un expediente a otro equipo hay que exportarlo e importarlo, o usar la carpeta de guardado.

### Expedientes, plantas y habitaciones
Un **expediente** reúne los datos generales (nombre de la obra, tipo de elemento, fecha, titular, dirección, referencia catastral, plano de situación, fotografías de referencia, logos y valores por defecto). Cada expediente tiene **plantas**, que se pueden reordenar arrastrando, y cada planta tiene sus habitaciones, su planta boceto, sus fichas de croquis y sus plantas conjuntas. La lista de expedientes es solo un índice y los datos de cada uno se cargan al abrirlo.

### Valores por defecto por expediente
En Datos generales de cada expediente se definen los espesores de muros (30 cm) y tabiques (10 cm), el ancho (0,72 m) y alto (2,03 m) de puerta, el lado del pilar (0,30 m) y el antepecho de las ventanas (1 m). Cada expediente puede tener los suyos; los expedientes anteriores conservan los valores que había en Ajustes.

### Planta boceto
Sirve para levantar de una vez la distribución de una planta y medirla después recinto a recinto sin perder la coherencia entre ellos. Se abre desde la planta con **Crear planta boceto** (o **Abrir**).

**1. Trazar.** Con el dedo o el lápiz se dibujan los muros y los tabiques, a mano alzada o sobre una imagen de calco (botones Imagen, Croquis, Opacidad y Quitar imagen). Con **✏ Croquis** se abre una pizarra de dibujo libre, la misma que usa la app CROQUIS: lienzo infinito (dos dedos para desplazar y hacer zoom), lápiz, goma, borrar trazo, cinco colores, cuatro grosores, deshacer y rehacer, rechazo de la palma con lápiz, bloqueo de giro y **🖼 JPG**. Al pulsar Hecho el dibujo pasa como imagen de fondo para calcar los muros encima; la escala se fija después con el botón Escala. Al volver a pulsar ✏ Croquis se puede seguir editando el dibujo; si ya hay muros trazados, se mantiene el encuadre (recuadro azul) para que no se desplacen. Los trazos se enderezan a rectas. Tras cada trazo, los tabiques casi horizontales o verticales (hasta unos 7° de desviación) se alinean exactamente, moviendo los nodos lo mínimo. Los diagonales no se tocan. Hay herramientas para mover nodos, borrar, cambiar el espesor de un tramo (muro o tabique), colocar puertas y mover la vista.

**2. Escala.** Con la herramienta **Escala** se toca un tramo y se da su medida real. Hasta entonces la escala es provisional.

**3. Premedición entre nodos.** Una vez fijada la escala, con **📐 Medir** se tocan dos nodos cualesquiera (por ejemplo, el largo de un pasillo) y se escribe su distancia real. En el propio cuadro se elige si la medida es **a caras interiores** (lo habitual con el láser: se descuenta medio espesor del muro o tabique perpendicular en cada extremo) o **a ejes** de los muros; la app recuerda la última elección y las medidas a caras se rotulan con «(c)». El tramo o la línea se marcan en azul y el boceto se estira o comprime para ajustarse, repartiendo la deformación de forma proporcional entre los recintos aún sin medir y manteniendo los nodos y la ortogonalidad. No hay límite de medidas: con unas 9 o 10 repartidas en las dos direcciones, el boceto queda bien proporcionado antes de medir recinto a recinto. Si una medida contradice las anteriores no se aplica, y se avisa. Tocar una medida azul permite cambiarla o borrarla (con el campo vacío), y mover un nodo retira las medidas que lo usan.

**4. Generar recintos.** Cada espacio cerrado se convierte en un recinto, ya enlazado a los contiguos por sus puertas o por la pared que comparten. Los recintos medidos se sombrean en verde. Al tocar un recinto se abre su ficha para medirlo y editarlo.

**5. Nodos compartidos.** Donde un tabique toca un muro u otro tabique, ese punto es un vértice de los recintos que lo rodean. Así cada pared compartida tiene los mismos extremos en los dos recintos. Dentro de un lado recto, el espesor mayor fija la cara interior: los tramos alineados de distinto espesor no producen escalones.

**6. Medidas coordinadas.** Las medidas de cada recinto son a cara interior, y el boceto está a ejes. La app convierte unas en otras con los espesores y resuelve toda la planta a la vez:
- Al medir un lado, se rellena el lado equivalente de los recintos contiguos y el lado opuesto de una estancia rectangular.
- Si un muro largo da a dos recintos y se miden el muro y uno de ellos, el otro se deduce.
- Los lados que ninguna medida determina siguen como estimados y se ajustan al resto, de modo que la planta completa no se solapa aunque falten recintos por medir.
- Si se mide a mano un lado deducido, manda la medida propia.
- Si dos medidas se contradicen, la app reparte el error y avisa de cuánto y en qué recintos, sin dejar que ningún tramo del boceto colapse. La **Medida total entre lados paralelos** también entra en esta coordinación.
- Cambiar el espesor de un lado compartido lo cambia también en el contiguo y en el boceto.

**7. Lado completo.** En un lado con nodos intermedios (encuentros en T), **↔ Medida total** permite medir de extremo a extremo: se tocan el primer y el último tramo alineados. Los tramos ya medidos o deducidos se respetan y el resto se ajusta hasta completar el total.

**8. Si cambia el boceto.** Los recintos sin medir se rehacen solos. Un recinto ya medido cuya forma cambia en el boceto deja de coordinarse, y la app lo avisa. Se puede borrar un recinto del boceto de dos maneras: **Reiniciar** (se borran sus medidas y se rehace desde el boceto) o **Quitar** (no se vuelve a generar, para crearlo a mano y enlazarlo). Los quitados aparecen en gris en el boceto («excluido · toca para recuperar») y se recuperan tocándolos, o con **↺ Recuperar recintos excluidos** en la tarjeta de la planta boceto. La exclusión va ligada a la forma del recinto, de modo que no afecta a un boceto que se rehaga desde cero. Si un recinto no se puede construir (nodos casi pegados o tabiques que se cruzan), se marca en rojo y se conserva el que ya existía.

### El croquizador
Se dibuja el contorno a mano alzada y se mide cada lado. La barra de herramientas está agrupada en Habitación, Huecos y Elementos, y se puede plegar con el botón ▾/▴ del extremo derecho de la primera fila para dejar el lienzo casi a pantalla completa (la app recuerda si está plegada). El botón 🔒 de la barra bloquea el giro de pantalla (activado al abrirlo).
- **Escala:** un lado sin medir se dibuja discontinuo; con un solo lado sin medir, la app lo calcula. **Medida total** deduce los lados intermedios entre dos lados paralelos o mide de una vez un lado formado por varios tramos alineados.
- **Huecos:** cada uno lleva un código (P, PC, PE, PD, H, V, VE, AR…). El número se asigna por ancho creciente y las variantes se numeran P1.1, P1.2… según alto, antepecho y los datos de la tabla de huecos.
- **Elementos:** pilares con distancias a paredes, escaleras con recorrido dibujado (recto, quebrado o en curva con peldaños radiales), escalera de caracol, hueco de forjado y sanitarios.
- **Lados curvos:** el modo **⌒ Curva** curva un lado de la habitación, de una escalera o de un hueco (hasta un semicírculo). Admite ventanas y huecos abiertos sobre la curva.
- **Notas a mano alzada** y **detalles** con marcador numerado, foto y nota dictada.

### Medición en secuencia con láser
Para un láser que envía la medida como teclado Bluetooth (como el Leica DISTO X4, con la unidad en metros):
1. En el grupo Habitación, **Secuencia**.
2. Se tocan los lados en el orden de medida (globos numerados) o se usan los atajos **Todos** y **Sin medir**.
3. **Medir**: cada medida del láser entra en el lado activo, suena un pitido, vibra y pasa al siguiente. Si el láser no envía Intro, la medida se acepta cuando detecta que llega tecleada de golpe.
4. **Atrás**, **Saltar** y **Terminar**; tocar un globo salta a ese lado. Al acabar se muestra el error de cierre.

### Copiar huecos y lados cortos
- **⧉ Copiar hueco** (grupo Huecos): toca un hueco ya colocado para elegirlo como modelo y después toca los lados donde quieras copias. Cada toque coloca una copia con las mismas medidas, alturas, antepecho, persiana y apertura, así que lleva el mismo código. Tocando otro hueco cambias de modelo; las ventanas de esquina no se copian. El modelo se conserva al pasar a otra habitación.
- **Lado corto:** si el hueco por defecto no cabe en un lado (un tabique de 70 cm, por ejemplo), se coloca el más ancho que sí cabe, nunca menos de 0,20 m, y avisa de que se ha reducido. Después se edita para dar su medida real (58, 60…). El ancho máximo editable es el del lado menos 10 cm.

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
- **🖼 JPG:** guarda el croquis como imagen JPG, en la carpeta de guardado si hay una elegida o como descarga.

### Tabla de huecos
La pestaña **Huecos** del expediente reúne todos los huecos para completarlos con calma, sobre todo en tablet u ordenador.
- El ancho y la posición son de solo lectura (se editan en el croquizador).
- Editables: alto, antepecho, persiana (casilla y tipo), apertura, hojas (1 a 6), material, vidrio, estado y observaciones. Las correderas no llevan apertura y las hojas de puertas dobles, correderas dobles y correderas exteriores salen del levantamiento.
- **Autorrelleno por referencia:** al rellenar un campo se rellenan los huecos de la misma referencia que lo tengan vacío. Si se cambia uno ya rellenado, ese pasa a otro tipo (P1.1 → P1.2).
- Columnas con copia hacia abajo, botón para igualar una referencia entera y exportación a CSV.
- Con datos rellenados, el PDF añade una hoja horizontal de **ficha de huecos y carpinterías**.

### Enlazar y fundir
Las habitaciones se enlazan por una puerta compartida (o un hueco sin carpintería) o por una pared compartida con una cota. Si vienen de la planta boceto, los enlaces se crean y se recalculan solos al medir, salvo los que se hayan fijado a mano. **Fundir planta** propone correcciones dentro de una tolerancia, avisa de incoherencias y solapes y crea la planta conjunta, que se puede retocar con nodos, espesores, notas y la herramienta Restituir. Si la superficie de la conjunta difiere de la suma de las fichas, la cabecera de la hoja lo indica.

### Restituir la planta conjunta
En la planta conjunta editable, **⇄ Restituir** resuelve los pequeños descuadres entre recintos medidos por separado. Actúa solo sobre la planta conjunta: las fichas de cada recinto conservan sus medidas, y las superficies de la conjunta pueden variar unos centímetros. Todo se deshace con **↶ Deshacer**. Tiene tres modos:
- **Alinear:** se tocan los lados que deben quedar en línea y que miran al mismo lado de la pared, por ejemplo un muro exterior continuo, y se pulsa **Aplicar**. Se elige entre **Promedio** o **Manda** uno de los lados. Los demás se desplazan en paralelo y sus lados contiguos se ajustan sin cambiar de dirección.
- **Unir tabiques:** se toca donde se ven dos paredes pegadas o dobladas entre dos recintos. La app detecta la pareja y ofrece que mande uno, que mande el otro o el promedio. La pared queda con un solo espesor, el mayor de los dos.
- **Trazo:** se dibuja una línea recta sobre el eje de una pared. Los lados cercanos y casi paralelos se alinean a ella, y las caras enfrentadas se unen en una sola pared. Antes de aplicar se listan los lados captados y cuánto se mueve cada uno. Con dos dedos se mueve y se amplía el plano.

### PDF y DXF
- **PDF A4 a escala:** portada opcional con los datos generales, el plano de situación y la fotografía principal; plantas conjuntas, resumen de superficies, resumen de carpinterías y ficha de huecos, y después una hoja por habitación (croquis a 1:50–1:75 con cotas interiores, huecos con su referencia, barra de 1 m y fotos en miniatura debajo), hojas de detalles y de fotos sobrantes, y al final las fichas de croquis y fotocroquis. La planta conjunta puede colorearse por tipo de recinto.
- **Hoja «Situación en la parcela»** (si hay parcela colocada bajo la planta conjunta): parcela y huella del Catastro con la planta a escala, flecha del norte, barra de escala, coordenadas UTM del centro de la planta y advertencia de que la referenciación es aproximada.
- **DXF** de la planta conjunta en formato R12, en metros y a escala 1:1, con capas (muros y tabiques fundidos, huecos, puertas, ventanas, armarios, sanitarios, pilares, antepechos, barandillas, escaleras, cotas y textos). Los lados curvos, los muros curvos, las ventanas sobre curvas y los barridos de puerta se exportan como arcos reales, y la escalera de caracol con su circunferencia y su poste como círculos.

### Catastro: parcela, huella y georreferenciación
Los datos del Catastro son siempre aproximados y la colocación se hace a ojo: sirven para encajar y orientar, no sustituyen a un levantamiento topográfico.
- **Traer los datos:** en Datos generales, la tarjeta «🌐 Catastro: parcela y huella» usa la referencia catastral (14 primeros caracteres) y descarga del Catastro el GML de la parcela y el de los edificios (servicios INSPIRE). El huso se deduce de la provincia y se puede cambiar. Si el navegador no deja leer el servicio, se ofrece abrir los dos enlaces, guardar los .gml y **cargarlos a mano**, o indicar un proxy. En el expediente se guardan la geometría (en cm, con el norte arriba) y los GML originales. Desde la tarjeta se descargan además un DXF local (en metros, origen en el centro de la parcela), un DXF UTM y los GML.
- **Fondo del boceto:** en «🗂 Fondo: otra planta» aparece «Catastro: parcela y huella». Se coloca y se gira como cualquier otro fondo. Si el boceto no tenía escala, la toma del fondo (metros reales).
- **Croquis sobre el fondo:** con un fondo colocado, el ✏ Croquis (pizarra) se abre con el fondo debajo y el dibujo se carga como calco alineado y a escala, sin fijar la escala después.
- **Coordinar con el Catastro como base:** la planta conjunta se coloca sobre la huella (⌖ Sugerir, pares, giro). Solo hay ajuste rígido, no se deforma la planta.
- **Parcela bajo la planta conjunta (🌐 Parcela, en el visor):** la parcela se coloca por debajo de la planta (un dedo la mueve, dos dedos la giran, sin escalar; ⌖ Sugerir, ↺ ↻ de 0,5°). Con ella colocada se obtienen: la hoja «Situación en la parcela» del PDF, las **coordenadas UTM** (centro de la planta y CSV con los vértices de los recintos) y el **DXF georreferenciado** (botón «DXF geo»: planta orientada al norte, en UTM, con las capas CATASTRO_PARCELA, CATASTRO_EDIFICIO y CATASTRO_PARTES).

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive (Android con Chrome). La app escribe en ella los PDF, los DXF, las fotos (subcarpeta `Fotos`), la copia automática (`planos-autocopia.json`) y la subcarpeta `Intercambio`, con un JSON por expediente. Sin carpeta, los archivos se descargan.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de expedientes | Recuperar la estructura |
| Exportar JSON | Copia completa de ajustes y expedientes (`planos-backup-AAAA-MM-DD_HHMM.json`) | Copia de seguridad total |
| Intercambio | Un JSON por expediente (`plan-NOMBRE__id.json`, en `Intercambio`) | Pasar el trabajo entre dispositivos |
| Exportar expediente | Un JSON de un solo expediente (`plan-NOMBRE_AAAA-MM-DD_HHMM.json`) | Enviar una obra o reproducir un fallo |

Las fotos no van en ninguna copia JSON: están en la subcarpeta `Fotos` de cada expediente.

### Qué funciona en cada dispositivo
| Función | Android (Chrome) | iPad / iPhone (Safari) |
|---|---|---|
| Croquizar, medir, enlazar y fundir | Sí | Sí |
| Planta boceto y Restituir | Sí | Sin probar |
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
### v3.9.1 (30/12/2026)
- **Nombres de los JSON legibles.** Intercambio: `plan-NOMBRE__id.json` (antes solo el código del expediente); si renombras el expediente, el archivo se renombra solo y desaparece el antiguo, y los archivos con el nombre antiguo se migran al sincronizar. Exportar expediente: `plan-NOMBRE_AAAA-MM-DD_HHMM.json`. Exportar JSON (copia total): `planos-backup-AAAA-MM-DD_HHMM.json`, con la hora, de modo que ya no se sobrescribe la copia del mismo día. La copia automática mantiene su nombre.

### v3.9.0 (30/12/2026)
- **Parcela bajo la planta conjunta:** nuevo botón «🌐 Parcela» en el visor de la planta conjunta (aparece si el expediente tiene datos del Catastro). Se coloca una propuesta automática (⌖ Sugerir) y se ajusta moviendo la parcela con un dedo y girándola con dos, sin escalar; ↺ ↻ giran 0,5°, con opacidad regulable, ocultar y quitar. La colocación se guarda en la planta conjunta. En el visor, la rueda del ratón también hace zoom.
- **PDF:** hoja nueva «Situación en la parcela» a continuación de la planta conjunta (se activa o desactiva con «PDF: sí/no»): parcela, huella y planta a escala, flecha del norte, barra de escala, referencia catastral, coordenadas UTM del centro y advertencia de que es aproximado.
- **📍 Coordenadas:** centro de la planta en UTM, orientación del norte y CSV de los vértices de los recintos (E, N). Con advertencia de aproximación.
- **DXF georreferenciado:** botón «DXF geo» en la tarjeta de la planta conjunta. La planta sale orientada al norte y en coordenadas UTM, con las capas CATASTRO_PARCELA, CATASTRO_EDIFICIO y CATASTRO_PARTES. Pide confirmación porque las coordenadas son aproximadas. El DXF normal no cambia.

### v3.8.1 (30/12/2026)
- **✏ Croquis sobre el fondo:** en la planta boceto, con una planta o el Catastro de fondo, la pizarra se abre con el fondo debajo (se ve más marcado) y el dibujo se carga como calco alineado con el fondo y a su escala, sin fijar la escala después. La goma solo borra el dibujo. Si el croquis ya existía sin fondo, no se puede alinear y se avisa (hay que borrarlo y rehacerlo). El grosor del trazo se mide ahora en unidades del boceto.

### v3.8.0 (30/12/2026)
- **Catastro: parcela y huella.** Tarjeta nueva en Datos generales para traer, a partir de la referencia catastral, la parcela y los edificios del Catastro (GML de los servicios INSPIRE), con superficie de parcela, huella y plantas si las trae. Alternativas si el navegador bloquea la conexión: cargar los .gml guardados o usar un proxy. Se guardan en el expediente la geometría y los GML originales. Descargas: DXF local, DXF UTM y GML.
- **Fondo del boceto:** «Catastro: parcela y huella» como planta de fondo (parcela en verde discontinuo, huella en azul).
- **Coordinar con el Catastro como base:** la planta conjunta se encaja sobre la huella (⌖ Sugerir, pares, giro). Solo ajuste rígido.
- **⌖ Sugerir** de Coordinar busca ahora cualquier ángulo (antes solo múltiplos de 90°).

### v3.7.0 (30/12/2026)
- **⟳ Girar planta conjunta:** nuevo botón en el visor de la planta conjunta: 90° a la izquierda, 90° a la derecha, 180° u otro ángulo (positivo = sentido horario). Gira todo a la vez (recintos, huecos y escaleras, pilares, tabiques sueltos, encimeras, aparatos y notas) alrededor del centro. Se deshace con ↶.
- **🧭 Coordinar plantas:** nuevo botón en la tarjeta de cada planta conjunta. Eliges otra planta conjunta del expediente como base (queda fija, en azul) y la actual (en naranja) se superpone para moverla y girarla encima: un dedo la desplaza, dos dedos la giran y la desplazan, ↶ 90°, ↷ 90°, 180° y ↺ ↻ (0,5°) giran, «✋ Vista» mueve y amplía la vista. «⌖ Sugerir» propone giro y posición por mejor solape de las huellas de los recintos; el solape se muestra en %. «✔ Aplicar» transforma solo esa planta conjunta (las fichas no se tocan) y guarda una copia para «↶ Deshacer coordinación». **🔗 Pares:** en el modo «Pares» se marca, en cada planta, el elemento que sabes que está sobre el otro: un lado de pared (también de un hueco o escalera), una esquina o un pilar. Un lado solo se empareja con otro lado, y una esquina o pilar con otra esquina o pilar. «⚖ Ajustar con los pares» gira y desplaza la planta naranja sin deformarla para que los pares encajen, y la lista muestra el desfase que queda de cada par (en cm y en grados). Para cada par se elige quién manda: la planta azul, el promedio o la naranja. Al aplicar, si está marcada la casilla «Corregir también los lados y esquinas», el elemento que no manda se mueve hasta coincidir (los lados de un recinto se desplazan y sus lados contiguos se ajustan; las esquinas y los pilares se mueven). Si manda la naranja o el promedio, también se modifica la planta azul, y en ese caso se guarda copia de las dos para «↶ Deshacer coordinación».

### v3.6.1 (30/12/2026)
- **El boceto toma la escala de la planta de fondo:** si el boceto aún no tenía escala, al elegir una planta de fondo se fija automáticamente la escala del boceto a la de esa planta (se indica como «Escala fijada desde la planta de fondo»). Así, lo que trazas sobre una pared de 4 m sale ya con unos 4 m, sin pinzamientos, y a partir de ahí se meten las medidas de premedición (Medir entre nodos, Escala) que ajustan el boceto. Si el boceto ya tenía escala, el fondo se coloca a esa escala. Con la herramienta Escala sigues pudiendo fijarla con una cota real.

### v3.6.0 (30/12/2026)
- **Planta de fondo en el boceto:** en la planta boceto, botón «🗂 Fondo: otra planta». Elige otra planta del expediente (su planta conjunta, o sus habitaciones enlazadas si no tiene) y se dibuja muy suave bajo el boceto para proporcionar el trazado y localizar elementos comunes. Escaleras y huecos de forjado (naranja y azul), pilares (rojo) y muros (azul oscuro) se marcan con más fuerza; los tabiques, más suaves. Con «✥ Colocar» se arrastra con un dedo y se gira y ajusta con dos; ↺ ↻ afinan el giro en pasos de 0,5°. Si ya fijaste la escala del boceto, la planta de fondo se coloca a escala 1:1 y no se deforma. Opacidad regulable, opción de resaltar y «Quitar fondo». La colocación se guarda con el boceto. Es solo una ayuda visual: no se exporta ni cambia medidas.

### v3.5.2 (30/12/2026)
- **⊾ Recuadrar en la planta conjunta:** nuevo botón en el visor de la planta conjunta. Toca un recinto, o pulsa «Todos los recintos», y los lados casi rectos (hasta 10° de desvío) se cuadran respecto a la orientación dominante de toda la planta; las esquinas se recalculan como intersección de los lados corregidos y los tramos colineales se enderezan juntos. Los lados en diagonal y los curvos no se tocan. Se puede deshacer con ↶.
- **DXF de la planta conjunta, muros:** corregido un fallo por el que los muros podían desaparecer del DXF (o salir solo fragmentos) cuando los recintos tenían pequeños descuadres entre sí (huecos de 0,3 a 3 cm entre paredes). Ahora se cierran esos huecos al generar el contorno de muros (hasta 6 cm). La misma tolerancia se aplica al perímetro exterior de las cotas generales del PDF.

### v3.5.1 (29/12/2026)
- **Encimera, edición directa:** en modo «▭ Encimera» los nodos se pueden arrastrar para estirar o encoger la encimera (los extremos se enderezan y se pegan a la pared; los vértices intermedios se alinean con los vecinos). Con una pulsación larga sobre la encimera se mueve entera, llevándose los aparatos que tiene encima, y al soltarla se pega a las paredes cercanas. Una pulsación larga sin mover abre la edición del tramo.

### v3.5.0 (29/12/2026)
- **Encimeras de cocina:** nuevo modo «▭ Encimera» en Elementos. Se traza con el dedo como un recorrido (tipo gusano): se endereza, se pega a las caras interiores de las paredes cercanas y se dibuja como un único contorno continuo, con las esquinas en L resueltas. Ancho de 60 cm por defecto, editable en cada tramo; la longitud de cada tramo (lado más largo) también se edita. Al cambiar el ancho de un tramo pegado a la pared, el borde trasero se mantiene en la pared.
- **Aparatos:** nuevo modo «🍳 Aparatos»: fregadero de 1 o 2 senos, hornilla, horno, nevera, lavavajillas, lavadora y secadora (60 cm por defecto, editables, con giro de 90° y texto opcional). Se ajustan solos a la encimera o a la pared más cercana; se pueden arrastrar.
- La encimera queda sobre el suelo y bajo los aparatos. No descuenta superficie. Sale en el croquizador, en las fichas de PDF, en la planta conjunta (también PDF) y en el DXF (capa MOBILIARIO). La ficha resume «Encimera X m · N aparatos».
- Límites conocidos: la encimera y los aparatos no siguen a la pared si después cambias una medida de la habitación; los aparatos no se recolocan al cambiar el ancho de un tramo; las encimeras se dibujan de un solo trazo (una península o isla se traza aparte). Las plantas conjuntas ya creadas necesitan «Rehacer» para incluirlas.

### v3.4.2 (29/12/2026)
- **Resumen de superficies ordenado por tipo** cuando 🎨 Color está activado en la planta conjunta: vestíbulo, salón, cocina, despensa, dormitorio, baño, despacho, trastero, garaje y otros (los recintos sin tipo, al final) y, dentro de cada tipo, por nombre con numeración natural (Dormitorio 1, 2… 10). Con el color desactivado se mantiene el orden de la planta. Los exteriores se ordenan igual dentro de su bloque.

### v3.4.1 (29/12/2026)
- **Hoja de habitación más grande:** el croquis se dibuja a la mayor escala que cabe entre 1:50 y 1:75 (si no cabe, 1:100, 1:125…), girándolo 90° cuando así entra a mejor escala. Con 3 filas de fotos las miniaturas son algo más bajas para dejar más sitio al plano.
- **Leyenda de colores más grande** (9 pt, con nombres cortos para que quepa en una fila) en la planta conjunta.
- **Resumen de superficies a color:** con 🎨 Color activado en la planta conjunta, cada fila de recinto lleva su color pastel, con su leyenda.

### v3.4.0 (29/12/2026)
- **PDF, nuevo orden de hojas:** portada, plantas conjuntas, resumen de superficies, resumen de carpinterías, ficha de huecos, fichas de habitación (por plantas) y, al final, croquis y fotocroquis.
- **Hoja de habitación compacta:** el croquis va arriba, a escala entre 1:75 y 1:100 siempre que cabe (si no, 1:125, 1:150…), y debajo las fotografías en miniatura, de 3 en 3 y hasta 3 filas (9 fotos). Si el recinto cabe mejor, el plano se gira 90° (los textos siguen horizontales) y la hoja lo indica. Las fotos que sobren pasan a hojas aparte (12 por página).
- **Color por tipo de recinto en la planta conjunta (solo PDF):** botón 🎨 Color en la tarjeta de la planta conjunta. Tonos pastel suaves y leyenda. El tipo se deduce del nombre o se asigna con el nuevo modo 🎨 Tipos del visor de la planta conjunta; se conserva al rehacer.
- **Portada:** el título pasa a «LEVANTAMIENTO PLANIMÉTRICO».

### v3.3.1 (29/12/2026)
- **∠ Ángulo, sistemas ortogonales completos.** Al definir un ángulo, el tabique o muro arrastra a todos los que le «atacan» de forma casi ortogonal (hasta 12°) y a los que le salen alineados, y estos a los suyos, hasta formar un sistema entero. Pueden convivir varios sistemas que se cruzan. Funciona también con un boceto dibujado ortogonal: al dar el ángulo gira el sistema menor (el que tiene menos tramos) y el mayor se queda en los ejes. Con la herramienta activa, los tramos del sistema girado se marcan en naranja.
- **Los recintos generados recuerdan los ángulos definidos.** El lado que arranca en un vértice con ángulo definido queda marcado y el botón ⊾ Recuadrado del croquizador ya no lo fuerza a 90° ni alinea con los ejes un recinto que tenga ángulos definidos.

### v3.3.0 (29/12/2026)
- **Planta boceto: herramienta ∠ Ángulo.** Para tabiques y muros que giran (esquina de fachadas no ortogonal, quiebros). Se toca el vértice, se miden a cara un tramo sobre cada tabique (a y b) y la distancia entre sus extremos (c), y la app calcula el ángulo (ley del coseno). También admite escribir el ángulo en grados. El boceto gira el tabique y arrastra con él los que le salen casi perpendiculares o alineados (hasta unos 7°), que quedan exactos. Si el ángulo contradice el resto del boceto, no se aplica y se avisa. El ángulo se ve en naranja sobre el vértice y se puede editar o quitar; mover un nodo que lo usa lo retira. Los recintos generados llevan esos ángulos. Queda pendiente la herramienta equivalente en el croquizador de un recinto.

### v3.2.4 (29/12/2026)
- **Puertas compartidas por identificador:** en el DXF y en el PDF de la planta conjunta, los huecos que comparten identificador de puerta entre recintos distintos (`gdid`) se tratan como la misma puerta y se dibujan una sola vez, aunque los recintos estén desalineados en la restitución. Antes, si dos copias de una misma puerta quedaban separadas más de unos centímetros, salían las dos. Para el resto de huecos se mantiene la comparación por posición. Si la copia omitida queda lejos de la puerta que se dibuja, el DXF tampoco abre en el muro el hueco de la copia, para que no quede un agujero vacío.

### v3.2.3 (29/12/2026)
- **DXF y PDF de la planta conjunta sin puertas duplicadas ni perdidas:** antes solo se omitían las puertas marcadas como repetidas al fundir los recintos, de modo que una puerta compartida que no estaba enlazada salía dos veces (con las dos etiquetas superpuestas) y otra marcada como repetida, sin su pareja cerca, no salía ninguna. Ahora se comparan las posiciones: si dos huecos del mismo tipo, de ancho parecido y paralelos coinciden a ambos lados de un muro, se dibuja uno solo; y un hueco marcado como repetido sin pareja a su lado se dibuja. El recuento de carpinterías del PDF usa el mismo criterio.

### v3.2.2 (29/12/2026)
- **Corrección del DXF:** el estilo de texto Arial llevaba un dato extra que AutoCAD rechazaba («Grupo desconocido 1001 para tabla») y descartaba el dibujo. Se elimina y el estilo queda como `arial.ttf`.

### v3.2.1 (29/12/2026)
- **Símbolos de la plantilla también en pantalla:** el croquizador, «Ver planta completa» y la planta conjunta dibujan ahora puertas (hoja de 3 cm, marcos de 4 cm, arco), ventanas (marcos, vidrio, alféizar) y sanitarios (WC, bidé, lavabo, bañera y plato de ducha) con el mismo dibujo que el PDF y el DXF.
- **DXF con letra Arial:** se define el estilo de texto «Arial» (arial.ttf), igual que el de tu plantilla, y se asigna a las etiquetas de recinto, a las referencias de huecos y al resto de textos.
- **PDF, cotas generales más finas:** la línea de cota y sus marcas pasan a negro con 0,15 pt de grosor. Las líneas auxiliares, en gris, siguen como estaban.

### v3.2.0 (29/12/2026)
- **DXF, fase 1 (alineado con la plantilla JPARQ):**
  - **Capas y colores:** MUROS (2), INTERIOR (3), EXTERIOR (9), SECCIÓN (2, jambas de huecos), CARPINTERÍA (4, hojas, arcos, ventanas y armarios), CARPINTERÍA_ref (7, referencia y ancho), SANITARIOS (6), PILARES (2), ANTEPECHOS y BARANDILLAS (8), ESCALERAS (8), HUECOS_FORJADO (5), Textos (4) y Textos_sup (7). Los nombres llevan tildes.
  - **Etiqueta de recinto:** cada recinto lleva un bloque **ETI_RECINTO**, como el de la plantilla, con los atributos NOMBRE y SUPERF (visibles) y PLANTA y VIVIENDA (ocultos). Sustituye a los dos textos sueltos de nombre y superficie.
  - **Textos:** las referencias de huecos van a CARPINTERÍA_ref con 6 cm de altura. El DXF ya no lleva cotas de texto (capa ACOTACIÓN_ALBAÑILERÍA): se acota después en CAD.
  - **Codificación:** el archivo se guarda en ANSI (Windows-1252) para conservar las tildes. Sigue siendo formato R12 y en metros.
- **PDF con los dibujos de la plantilla:** la hoja de cada habitación y la planta conjunta dibujan ahora **puertas** (hoja con espesor de 3 cm, marcos de 4 cm, arco de giro y jambas), **ventanas** (marcos, vidrio y alféizar) y **sanitarios** (WC, bidé, lavabo, bañera y plato de ducha, con la geometría de los bloques de la plantilla) igual que en el DXF. El hueco del muro de las puertas se ensancha 4 cm por lado para alojar los marcos. El croquizador en pantalla no cambia. Las puertas compartidas entre dos recintos se dibujan una sola vez.
- **DXF, fase 2 (bloques):** puertas, ventanas, armarios, sanitarios y pilares sueltos pasan a ser **bloques** con atributos, con la geometría de la plantilla JPARQ:
  - **Puertas** (PUERTA, PUERTA_DOBLE, CORREDERA, CORREDERA_DOBLE, PUERTA_EXT_CORR): hoja con **espesor de 3 cm**, **marcos de 4 cm** a cada lado, arco de giro, jambas en SECCIÓN y referencia en círculo (CARPINTERÍA_ref). El hueco del muro se ensancha 4 cm por lado para alojar los marcos.
  - **Ventanas** (VENTANA): marcos, líneas de vidrio, alféizar y referencia; dos hojas si la tabla de huecos lo indica.
  - **Armarios** (ARMARIO) y **pilares** rectangulares que no tocan muros (PILAR_axb), con diagonales.
  - **Sanitarios con los bloques de la plantilla JPARQ:** WC, BIDÉ, LAVABO, BAÑERA y PLATO DUCHA se insertan con la geometría y el nombre exactos de la plantilla (más sus bloques anidados LAV-2, 60607032 y EES). WC, bidé y lavabo van a su tamaño de plantilla, centrados en el rectángulo que dibujó PLANOS. La bañera y el plato de ducha se escalan al largo y fondo medidos, y la bañera se gira 90° si queda con el lado largo hacia el interior. Si se inserta el DXF en la plantilla, se usan sus definiciones (dinámicas) porque los nombres coinciden. No se exportan las máscaras (WIPEOUT).
  - **Atributos** en puertas y ventanas: REF_CARP y ANCHO_HOJA visibles (en el círculo), y TIPO, MATERIAL y ALTURA_HOJA ocultos, rellenados con la tabla de huecos.
  - **Nombres:** los bloques son estáticos y se nombran por tipo y medida (por ejemplo, PUERTA_72x10_0 es una puerta de 72 cm en un tabique de 10 cm). Una definición por cada variante.
  - **Sin bloque** (siguen como líneas): huecos sin carpintería, huecos y ventanas sobre lados curvos, pilares redondos y los pilares fundidos con un muro.

### v3.1.1 (28/12/2026)
- **Recintos ya medidos que se desligaban al añadir tramos al boceto:** cuando un tramo se parte en dos al llegar a él otro tramo (por ejemplo, el lado de una terraza que se apoya en un muro), el recinto vecino cambiaba la identidad de ese lado y dejaba de reconocerse, aunque su forma no hubiera cambiado. La app ahora lo reconoce por su forma (mismo número de lados y mismas direcciones) y actualiza su firma. Al pulsar ✔ Hecho en el boceto se regeneran los recintos afectados y se vuelven a anclar a la red de nodos, sin necesidad de tocar nada. Después hay que usar **Rehacer** en la planta conjunta.
- Al volver a encontrar su forma, desaparece la marca interna de «huérfano» que quedaba en recintos que el boceto ya reconoce.

### v3.1.0 (28/12/2026)
- **Recintos exteriores** (terrazas, porches, balcones, patios): un recinto es exterior si tiene algún lado con **espesor 0** o si se le asigna un tipo exterior. En la planta boceto, la herramienta **Espesor** admite 0 (el tramo se dibuja de puntos): los recintos que lo tengan se generan como «Terraza N» y el resto de lados se cambian después (peto, cerramiento…). En el croquizador hay un selector **Interior / Terraza / Porche / Balcón / Patio / Exterior**; al poner un lado a 0 el recinto pasa a Terraza. El nombre por defecto se adapta al tipo.
- **Superficies:** los exteriores salen aparte, en el resumen de superficies del PDF, en la ficha de la planta y en la cabecera de la planta conjunta. No se suman al total, y no se aplica ningún coeficiente de cómputo.
- **Escaleras exteriores:** son las mismas escaleras de siempre, dentro de un recinto exterior; su superficie se suma al bloque de exteriores.
- **Planta conjunta, hoja de habitación y croquizador:** los exteriores se dibujan con línea fina y trama de cuadrícula gris clara; los lados de espesor 0 no llevan banda de muro.
- **DXF:** capa propia **EXTERIOR** con el contorno de cada recinto exterior.
- **Muro compartido:** el tramo que separa un recinto exterior de otro interior sale por defecto como muro.

### v3.0.9 (28/12/2026)
- **Cuadros de medida del boceto con la cifra seleccionada:** al tocar dos nodos con **Medir** (y en Escala, Espesor y al editar una medida) el campo se abre con el valor ya seleccionado y el teclado enfocado, de modo que la primera cifra, tecleada o enviada por el láser, sustituye al valor propuesto sin tener que borrarlo. Si tocas el campo para colocar el cursor, se edita normalmente. La selección se reaplica unos milisegundos después de abrir el cuadro, porque algunos teclados la perdían.

### v3.0.8 (28/12/2026)
- Corrección de texto: la ayuda de la herramienta **Medir** del boceto seguía diciendo «entre ejes» y ahora indica que se elige entre caras interiores y ejes.

### v3.0.7 (28/12/2026)
- **Guía de uso** (`guia.pdf`) rehecha para la v3.0.7: planta boceto, premedición, Restituir, copiar huecos, corredera doble, lados cortos, lados curvos, caracol y todo lo anterior, con capturas nuevas.
- **Puerta corredera doble (PCD):** nuevo botón **⇄⇄ Corredera doble** en el grupo Huecos. Son dos hojas que se embuten en el muro, una a cada lado del hueco, por lo que ocupan medio ancho de pared a cada lado. Se dibuja con las dos cajas de embutir y las hojas en dos carriles. Lleva su propio código (PCD1, PCD2…), cuenta como dos hojas en la tabla de huecos, sale en el resumen de carpinterías y se puede copiar. En el DXF se exporta la línea de las hojas completa.

### v3.0.6 (28/12/2026)
- **Recintos que se desligaban del boceto:** cuando el boceto cambiaba después de generar un recinto (un nodo nuevo en un encuentro en T, un cambio de espesor o un ligero desvío de ángulo), el recinto ya no encajaba con su cara y dejaba de aportar sus medidas a la red. Ahora la app busca la lectura de la cara que coincide con la estructura guardada del recinto, tolerando tramos alineados con espesores distintos y pequeños desvíos, y alinea el lado de inicio si ha cambiado.
- **Planta conjunta anclada al boceto:** los recintos que vienen del boceto se colocan en la planta conjunta según la red de nodos ya resuelta, y no encadenando enlaces de puerta o de cota desde un recinto semilla, que acumulaba errores. Los recintos sin correspondencia siguen colocándose por sus enlaces.

### v3.0.5 (28/12/2026)
- **Premedición a caras interiores:** las medidas entre nodos se pueden dar a caras interiores (por defecto) o a ejes. En el primer caso se descuenta medio espesor del muro o tabique perpendicular en cada extremo, con los espesores reales del boceto. Las medidas anteriores se mantienen a ejes.

### v3.0.4 (28/12/2026)
- **Huecos en lados cortos:** puertas, correderas, dobles, huecos sin carpintería y ventanas ya no se rechazan si la medida por defecto no cabe. Se coloca el hueco más ancho que quepa (mínimo 0,20 m) y se edita después.
- **⧉ Copiar hueco:** nueva herramienta en el grupo Huecos para colocar copias iguales de un hueco ya puesto, tocando los lados.

### v3.0.3 (28/12/2026)
- **Pizarra de CROQUIS en la planta boceto:** el botón **✏ Croquis** abre ahora la pizarra de la app CROQUIS (lienzo infinito, lápiz, goma, borrar trazo, colores, grosores, deshacer y rehacer, rechazo de palma, bloqueo de giro). Al terminar, el dibujo pasa como imagen de fondo del boceto, sin capturas de pantalla. El dibujo se puede reabrir y seguir editando; con muros ya trazados se mantiene el encuadre.
- **🖼 JPG** en la pizarra y en los croquis, alzados, secciones y detalles: guarda la imagen en la carpeta de guardado o la descarga.

### v3.0.1 (27/12/2026)
- **Premedición entre nodos en el boceto:** nueva herramienta **📐 Medir**. Se miden distancias entre nodos elegidos a mano y el boceto se estira o comprime de forma proporcional, manteniendo nodos y ortogonalidad, para partir de una planta ya proporcionada. Las medidas se muestran en azul, se pueden editar o borrar y se deshacen con ↶.
- **Recintos del boceto que no desaparecen:** los que no se pueden construir se marcan en rojo y se conservan, en lugar de retirarse. Los recintos excluidos se ven en gris y se recuperan tocándolos, y la exclusión ya no se arrastra a un boceto rehecho.
- **Coordinación más robusta:** las medidas contradictorias ya no pueden reducir un tramo del boceto casi a cero, y la medida total entre lados paralelos se tiene en cuenta al repartir las medidas entre recintos. Los vértices que caen muy cerca de una esquina se absorben en lugar de impedir la construcción del recinto.

### v3.0 (27/12/2026)
- **Planta boceto:** se traza la distribución (muros y tabiques) a mano alzada o sobre un calco, con escala por una cota real, puertas y espesores por tramo. Los tabiques casi ortogonales se alinean solos al trazar. «Generar recintos» crea todos los recintos ya enlazados entre sí por sus puertas o paredes compartidas.
- **Nodos compartidos:** en los encuentros de tabique con muro o tabique, el punto es un vértice de los recintos contiguos, de modo que cada pared compartida tiene los mismos extremos en los dos. En los tramos alineados de distinto espesor, la cara interior es recta, con el espesor mayor.
- **Medidas coordinadas:** cada medida a cara interior se convierte con los espesores y se reparte por toda la planta. Se rellenan los lados equivalentes de los recintos contiguos, el lado opuesto de las estancias rectangulares y los lados que se deducen de una medida total más un tramo conocido. Los lados no determinados se ajustan a lo medido, y la planta completa deja de solaparse con solo algunos recintos medidos. Si dos medidas se contradicen, se avisa del error en cm y de los recintos implicados.
- **Medida total de un lado:** en un lado con nodos intermedios, «↔ Medida total» se toca en el primer y el último tramo alineados para medir de extremo a extremo. El tramo sin medir se completa con el resto.
- **Espesor compartido:** al cambiar el espesor de un lado compartido, lo hereda el recinto contiguo y el boceto.
- **Recintos del boceto:** borrar uno ofrece **Reiniciarlo** (se rehace desde el boceto, ya ajustado a lo medido) o **Quitarlo** (no se regenera, para dibujarlo a mano y enlazarlo); los quitados se recuperan desde la tarjeta de la planta boceto. Si el boceto cambia en un recinto ya medido, la app avisa y ese recinto deja de coordinarse.
- **Enlaces automáticos al día:** los enlaces por cota creados desde el boceto se recalculan al medir, también en los recintos ya medidos. Los enlaces fijados a mano no se tocan.
- **Restituir la planta conjunta (⇄):** alinear muros eligiendo promedio o cuál manda, unir tabiques dobles y ajustar los lados cercanos a un trazo dibujado sobre el eje de la pared. Actúa solo sobre la planta conjunta y se deshace con ↶.
- **Bandas de muro sin deformaciones:** el encuentro de lados casi alineados con espesores distintos se corta recto, y los ingletes extremos se limitan, de modo que ya no aparecen cuñas que se alargan hasta espesor cero.
- **Nombres de recintos:** los recintos nuevos o recuperados toman el primer número libre («Recinto N»), sin repetir nombres.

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

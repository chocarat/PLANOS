# PLANOS · Croquis de plantas

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para croquizar plantas en campo: dibujas a mano alzada, la app rectifica los trazos, introduces las medidas con el láser y obtiene superficies, un PDF a escala con resumen de carpinterías, un DXF de la planta conjunta y fotos de apoyo al levantamiento. Además admite croquis, alzados, secciones y detalles acotados, fotocroquis (croquis sobre foto) y una tabla para completar los datos de los huecos.

**Abrir la app:** https://chocarat.github.io/PLANOS/

## Qué hace
- Croquiza cada **habitación** a mano alzada, con el dedo o el lápiz. El contorno se rectifica a 0°, 90° y 45° y las medidas del láser lo ajustan a escala, con el error de cierre repartido.
- Distingue **muros y tabiques** con su espesor, y coloca **huecos y elementos**: puertas (abatible, corredera, corredera exterior, doble, hueco sin carpintería), ventanas (también en esquina), armarios, sanitarios, pilares, escaleras con recorrido, huecos de forjado, tabiques sueltos, antepechos y barandillas.
- **Mide en secuencia** con un láser que funciona como teclado Bluetooth: eliges el orden de los lados y cada medida pasa sola al siguiente.
- Añade a cada planta **croquis, alzados, secciones y detalles** acotados, y **fotocroquis**: una foto sobre la que se ponen cotas, textos, flechas y globos.
- Tiene una **tabla de huecos** editable (apertura, hojas, material, vidrio, persiana, estado) con autorrelleno por referencia. El número de hojas se dibuja en la ventana, también por lado en las de esquina.
- **Enlaza** las habitaciones por una puerta compartida o por una pared con cota y las **funde** en una planta conjunta, que se retoca con nodos (los encuentros se mueven juntos) y con la herramienta Restituir (alinear por el interior o por el exterior, unir tabiques y trazar sobre el eje de la pared).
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
- **DXF** de cada planta conjunta, o de todas juntas en un mismo fichero colocadas una al lado de la otra («DXF todas»), en formato R12, en metros y a escala 1:1, con capas (muros y tabiques fundidos, huecos, puertas, ventanas, armarios, sanitarios, pilares, antepechos, barandillas, escaleras, cotas y textos).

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

### v3.15.0 (02/01/2027)
Versión hito. Agrupa todo lo añadido desde la 3.9.1.

**Croquis y mobiliario**
- Mobiliario nuevo: coche con carrocería curva, cabina y ruedas a la vista, y pileta de lavadero de 45 × 65 cm con seno cuadrado, escurridor delantero y grifo.
- Encimeras y mobiliario en negro fino sobre fondo blanco, sin el relleno azul.
- Puertas con fijos, garaje seccional y puertas de paso libre.
- Mediciones entre nodos y autonumeración de nombres de recinto.

**Plantas conjuntas**
- Los nodos que coinciden se mueven juntos, y un lado se puede partir para crear un nodo nuevo.
- Restituir: alinear por el interior o por el exterior (útil con recintos de espesor distinto), unir tabiques y trazar sobre el eje de la pared.
- El ancla no se puede fijar si quedan lados derivados del boceto sin medir.
- Las plantas conjuntas se pueden renombrar y las nuevas llevan el nombre de su planta, para no sobrescribir los DXF.

**Planos y PDF**
- La hoja de la parcela va delante de su planta conjunta.
- El cuadro resumen de la portada ya no pisa las dos primeras columnas cuando aparece la planta con parcela.
- Muros y tabiques se sombrean igual en la planta conjunta; en las fichas individuales se mantienen distintos.
- Líneas de cota y de límite más discretas, y cotas de la conjunta más legibles.

**Carpinterías**
- El número de hojas de la tabla de huecos se dibuja en el croquis, en pantalla, en el PDF y en el DXF, también por lado en las ventanas de esquina.

**DXF**
- «DXF todas»: todas las plantas conjuntas del expediente en un solo fichero, una al lado de la otra y con su nombre.

### v3.9.1
Última versión con README completo anterior a la 3.15.

## Versiones anteriores
El detalle de las versiones 2.19 a 3.9 está en el historial del repositorio.

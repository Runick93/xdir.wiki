# Funciones

Qué se puede hacer con xdir y cómo llegar a cada cosa. Los atajos están en Windows y Linux / macOS; la
lista completa está en [[Atajos de teclado|Atajos-de-teclado]]. Casi todo también se encuentra
escribiendo en la paleta de comandos (`Ctrl+Shift+P` / `⇧⌘P`).

## Paneles y layouts

- **Hasta cuatro paneles**: 1 panel, 2 lado a lado, 2 apilados, 3 o 4. Elegí el layout con los botones de
  la barra de estado o con `Ctrl+1` … `Ctrl+5` (`⌘1` … `⌘5`).
- **Panel activo**: clic en un panel, `Tab` / `Shift+Tab` para pasar al siguiente o al anterior, o
  `Alt+1` … `Alt+4` (`⌥1` … `⌥4`) para ir a uno.
- **Divisores**: arrastralos para cambiar el tamaño de los paneles; doble clic los vuelve al medio.
- **Maximizar un panel**: el botón de la tira de pestañas, doble clic en la tira o `Ctrl+M` (`⌘M`).
  Lo mismo lo restaura.
- **Barra de dirección**: tocá un tramo de la ruta para ir ahí, o la flecha entre tramos para elegir una
  subcarpeta. Clic en la barra (o `Ctrl+L` / `⌘L`) para escribir una ruta, con sugerencias mientras escribís.
- **Historial de Atrás y Adelante**: clic derecho en el botón Atrás o Adelante muestra hasta 15 carpetas
  de esa pestaña; elegí una para ir directo.
- **Barra de estado**: muestra cuántos elementos hay y, con algo seleccionado, cuántos y cuánto pesan.
  Si elegiste carpetas, primero dice «calculando…» y después el total con todo su contenido, sin trabar
  la ventana. No cruza a otros discos, enlaces ni archivos solo en la nube: si dejó algo afuera, el total
  dice «al menos». En carpetas de red no calcula solo: tocá «calcular tamaño». Si algo cambia varios niveles
  adentro de una carpeta elegida, `F5` actualiza el total. Indica «(filtrado)» cuando hay filtros por columna.
- **Indicador de actividad**: a la derecha de la barra de estado gira un círculo mientras xdir hace algo en
  segundo plano (conectar, expulsar, calcular tamaños o sumas, comparar, buscar, leer una carpeta que tarda,
  analizar con xtree cerrado). Al pasar el mouse dice qué está haciendo; si hay copias, un clic abre la
  ventana de copia. Si lo único pendiente es una carpeta de red que no responde, muestra un aviso fijo.
- **Carpetas que tardan**: si leer una carpeta (local, de red o comprimida) tarda más de medio segundo, la
  lista muestra «Cargando…» encima de lo que ya llegó. La ventana nunca se traba mientras tanto.

## Pestañas

- **Pestaña nueva** con el botón `+` de la tira o `Ctrl+T` (`⌘T`): abre la misma carpeta.
- **Cerrar** con la cruz, clic medio o `Ctrl+W` (`⌘W`). `Ctrl+Shift+T` (`⇧⌘T`) reabre la última cerrada.
- **Moverlas**: arrastrá una pestaña para reordenarla o soltala en otro panel para pasarla ahí.
- **Abrir una carpeta en pestaña nueva**: clic medio sobre ella en la lista.
- `Ctrl+AvPág` / `Ctrl+RePág` (`⌘⇟` / `⌘⇞`) pasan de pestaña.

## Grupos

Un grupo guarda el layout, los divisores y las pestañas de cada panel con un nombre, para volver a esa
disposición con un clic.

- **Guardar**: «Guardar paneles y carpetas como grupo…» en la paleta o en el menú del botón de grupos
  de la barra de estado. Escribí un nombre nuevo o elegí uno existente para reemplazarlo.
- **Abrir**: desde el menú del botón de grupos o escribiendo su nombre en la paleta.
- **Barra de grupos**: prendela en la rueda dentada («Barra de grupos») o con el comando «Mostrar u
  ocultar la barra de grupos». Cada grupo es una pestaña arriba de los paneles; `+` crea uno nuevo
  («Grupo N»), doble clic lo renombra y `Ctrl+Tab` / `Ctrl+Shift+Tab` pasan de uno a otro.
- Mientras hay un grupo activo, cada cambio de paneles, pestañas o carpetas se guarda solo en él.
- Si prendés la barra sin grupos, aparece una pestaña temporal con los paneles de ahora; al cerrarla
  xdir pregunta si la guardás como grupo o la descartás.
- El menú del botón de grupos también permite eliminar grupos y editar `grupos.toml` a mano.

## Favoritos

- **Agregar o quitar** la carpeta actual con la estrella de la barra de dirección o `Ctrl+Shift+D`
  (`⇧⌘D`). `Ctrl+D` (`⌘D`) ahora es [Duplicar](#duplicar).
- **Barra de favoritos** debajo de la dirección; se muestra u oculta con `Ctrl+Shift+B` (`⇧⌘B`).
- **Carpetas de favoritos** (como los marcadores de un navegador): creálas desde el menú contextual de la
  barra y arrastrá favoritos adentro. Arrastrar también los reordena.
- Clic abre el favorito en el panel; clic medio o `Ctrl`+clic (`⌘`+clic), en una pestaña nueva. En una
  carpeta de favoritos, «Abrir todo en pestañas nuevas».
- Si no entran todos, el botón del final muestra el resto. El menú contextual de la barra permite
  renombrar, eliminar, agregar la carpeta actual y editar el archivo de favoritos.

## Árbol de carpetas (columna izquierda)

En las versiones con árbol (las publicadas lo traen; en la paleta figura como experimental):

- Se muestra u oculta con `Ctrl+Shift+E` (`⇧⌘E`) o con el switch «Árbol de carpetas» de la rueda dentada.
- Navega el panel activo. Arriba están **Inicio** (lleva a Este equipo) y **xtree**; después la carpeta
  del usuario, las unidades y, en Windows, el **Acceso rápido** del Explorador (se puede plegar).
- **Fijarlo o soltarlo** con su botón: fijo queda al lado de los paneles; suelto queda una franja con los
  íconos que se expande al pasar el mouse. El ancho se cambia arrastrando el borde.
- **El árbol sigue al panel**: despliega y muestra la carpeta del panel activo cuando cambia, también
  si llegaste desde un favorito o el Acceso rápido (despliega su ubicación real, bajo su disco). Se apaga
  con el switch de la rueda dentada o con `arbol_sigue_panel` en `config.toml`.
- En Windows, «Anclar a Acceso rápido» / «Desanclar de Acceso rápido» en el menú del fondo de la carpeta.
- **Soltar archivos en una carpeta del árbol**: arrastrá archivos o carpetas, desde un panel de xdir o
  desde el Finder o el Explorador, y soltalos sobre una carpeta del árbol (Acceso rápido, favoritos,
  carpetas del usuario, discos, subcarpetas y conexiones de red ya conectadas). Ver
  [Soltar en el árbol](#soltar-en-el-árbol).
- Los discos que se pueden expulsar muestran un **⏏** (ver [Expulsar discos](#expulsar-discos)), y al final
  está **Red**, con los servidores favoritos y conectados (ver [Red](#red)).

### Soltar en el árbol

- La carpeta de destino se resalta mientras arrastrás encima, igual que al soltar en una carpeta de la lista.
- **Las mismas reglas que en la lista**: mueve si es en el mismo disco y copia si es a otro; `Ctrl` (Mac: `⌥`)
  y `Shift` (Mac: `⌘`) cambian entre copiar y mover. Pasa por la [ventana de copia](#ventana-de-copia), con
  sus conflictos, y se deshace con `Ctrl+Z` (`⌘Z`).
- **Carpetas que se abren al arrastrar**: si el puntero se queda un momento (menos de un segundo) sobre una
  carpeta plegada, se despliega; así llegás a una subcarpeta sin soltar. Si lo llevás al borde de arriba o de
  abajo del árbol, se desplaza.
- **No acepta** (el puntero queda con el gesto de prohibido): Este equipo, **Red** y sus equipos o favoritos
  sin conectar, la Papelera, lo que no es una carpeta, el interior de un archivo comprimido, ni soltar una
  carpeta en sí misma o en una de sus subcarpetas.
- Pasar el puntero por encima no lee el disco ni le pregunta nada al servidor, así que no se traba la
  ventana aunque haya una conexión de red lenta.
- Arrastrar una carpeta del árbol hacia un panel sigue como antes.

## Búsqueda

- **Buscar en la carpeta y sus subcarpetas**: la caja de búsqueda del panel o `Ctrl+F` (`⌘F`). Busca
  cuando dejás de escribir un momento; la lista suma la columna **Carpeta** y la barra muestra el avance.
- Lo escrito puede ser parte del nombre (`informe`) o un patrón con `*` y `?` (`*.pdf`); varios
  separados por `;`. No distingue mayúsculas.
- En **Este equipo** busca en todas las unidades.
- En carpetas virtuales (Papelera, Acceso rápido…) no se recorre nada: se filtra lo que la carpeta muestra.
- `Enter` deja la búsqueda; `Esc` (o la cruz de la caja) la termina y vuelve a la carpeta.

## Salto rápido y paleta de comandos

- **Salto rápido** (`Ctrl+P` / `⌘P`): escribí parte del nombre de una carpeta y saltá a ella. Busca en
  las carpetas que visitaste (las más usadas y recientes primero) y en los favoritos. Con `Ctrl+Enter`
  (`⌘↩`) se abre en una pestaña nueva.
- **Paleta de comandos** (`Ctrl+Shift+P` / `⇧⌘P`): todas las acciones con su atajo, y además favoritos,
  carpetas recientes y grupos guardados.
- Dentro de la paleta, `Ctrl+P` y `Ctrl+Shift+P` pasan de un modo al otro.

## Vistas

- **Siete vistas**: Detalles, Lista, Contenido, Íconos medianos, Íconos grandes, Miniaturas y Galería.
  - **Lista**: ícono chico y nombre, en columnas de arriba abajo; se desplaza en horizontal.
  - **Contenido**: una fila alta por elemento con nombre y tipo, y a la derecha fecha y tamaño.
  - **Miniaturas**: imágenes reales de fotos, videos y documentos.
  - **Galería**: una imagen grande del elemento enfocado y una tira de miniaturas abajo. Las flechas,
    la rueda sobre la tira o un clic pasan de uno a otro; doble clic o `Enter` lo abre.
- **Cambiar la vista**: el botón de vistas del pie del panel (pasa a la siguiente), el submenú «Ver» del
  clic derecho en el fondo o en el encabezado de columnas, `Ctrl+Shift+1` … `Ctrl+Shift+7`
  (`⌥⌘1` … `⌥⌘7`) o `Ctrl` + rueda (`⌘` + rueda).

## Vista por carpeta

- **Cada carpeta recuerda cómo la ves**: vista, orden, agrupación (y grupos plegados), columnas con sus
  anchos y filtros. Las que nunca tocaste usan la vista por defecto.
- **«Usar esta vista en todas las carpetas»**: en el submenú «Ver» (menú del fondo y del encabezado de
  columnas) o en la paleta. La vista de esta carpeta pasa a ser la por defecto y se borran las guardadas
  de las demás. No copia los filtros.
- **«Restablecer la vista de esta carpeta»**: la carpeta vuelve a la vista por defecto.
- Este equipo, la Papelera y otras ubicaciones especiales recuerdan la suya; los resultados de buscar en
  una carpeta también tienen su propia vista.

## Ordenar, agrupar y filtrar

- **Ordenar**: clic en el encabezado de una columna (otro clic invierte el orden), el submenú «Ordenar por»
  del clic derecho o los comandos «Ordenar por…» de la paleta.
- **Agrupar** por nombre, fecha de modificación, fecha de creación, tipo, tamaño, dimensiones o duración:
  submenú «Agrupar por» (en el fondo y en el encabezado) o la paleta. Cada grupo muestra su nombre y
  cantidad («Hoy (3)») y se pliega con un clic o con `←` / `→`. Funciona en todas las vistas.
- **Filtrar por columna**: pasá el mouse por el encabezado de una columna y tocá la flecha; tildá los
  grupos que querés ver. Los filtros de varias columnas se combinan. La columna filtrada muestra un embudo.
  «Quitar el filtro» en el desplegable, o «Quitar los filtros» en la paleta para todas.

## Columnas

- Clic derecho en el encabezado: elegí las columnas que se ven. Están Nombre, Fecha de modificación,
  Fecha de creación, Tipo, Extensión, Tamaño y Atributos, y las de metadatos: **Dimensiones**, **Duración**,
  **Autor**, **Etiquetas**, **Artista** y **Álbum**. «Columnas de fábrica» vuelve a las de siempre.
- Los metadatos se leen en segundo plano y aparecen solos (en Windows, los del Explorador; en macOS, los
  de Spotlight).
- Arrastrá el borde de una columna para cambiar su ancho; doble clic en el borde la ajusta al contenido.

## Selección

- Clic, `Ctrl`+clic y `Shift`+clic como siempre; `Ctrl+A` (`⌘A`) selecciona todo y `Ctrl+I` (`⌥⌘I`) invierte.
- **Casillas de selección**: switch en la rueda dentada (apagado de fábrica). Cada elemento muestra una
  casilla que lo suma o lo quita sin tocar los demás; en Detalles, la del encabezado selecciona o quita todo.
- **Seleccionar por patrón** (`Ctrl+Más` / `⌘+`) y **Deseleccionar por patrón** (`Ctrl+Menos` / `⌘-`):
  escribí `*.jpg` o varios separados por `;` (`*.jpg;*.png`) y `Enter`.
- **Búsqueda por tipeo**: escribí las primeras letras de un nombre para saltar a él.

## Columna de vista previa

- Se prende con el botón de la barra de estado, `Alt+P` (`⌥⌘P`) o «Mostrar u ocultar la vista previa».
  El ancho se cambia arrastrando su borde; se recuerda entre sesiones.
- Arriba muestra lo seleccionado en el panel activo: imagen grande de fotos, videos, PDF y documentos;
  las primeras líneas de archivos de texto y código; en carpetas, su cantidad de elementos.
- Abajo, los detalles: tipo, tamaño, fechas y metadatos (dimensiones, duración, autor…). Con varios
  seleccionados, cuántos y el tamaño total; sin selección, los de la carpeta.
- Los archivos que están solo en la nube (OneDrive, iCloud, Dropbox) no se descargan: se ve el ícono.

## Vista rápida

- Seleccioná algo y tocá **Espacio** (o «Vista rápida» en el clic derecho o la paleta) para ver el
  archivo completo encima de xdir: videos que se reproducen, PDF con todas sus páginas, documentos.
- `Espacio` o `Esc` la cierran; las flechas pasan al anterior o al siguiente. Con varios seleccionados
  recorre solo esos.
- **macOS**: usa el QuickLook del sistema.
- **Windows**: una ventana de xdir con el visor del panel de vista previa del Explorador. Su barra
  tiene ‹ y › para recorrer, «Abrir» y la cruz para cerrar. Si el tipo no tiene visor (o el visor se
  cuelga), muestra la imagen grande con «Abrir» y «Abrir con…».
- Lo que está solo en la nube no se descarga: se ve «Disponible solo en línea».

## xtree: mapa de uso de disco

- Se abre con el botón «xtree» de la barra de estado, la entrada «xtree» del árbol o el comando
  «Mapa de uso de disco (xtree)». De fábrica no analiza al abrirse: elegí arriba el disco o la carpeta
  (de entrada, la del panel activo) y tocá **Analizar** o `F5`. Para que analice solo, encendé «Analizar al
  abrir xtree» en Configuración ▸ xtree.
- **← xdir** (arriba a la izquierda) o `Esc` vuelven a los paneles.
- Muestra lo más pesado de la carpeta en una tabla y en un mapa. Clic selecciona, doble clic entra,
  clic derecho o `Retroceso` suben y `F5` vuelve a analizar.
- **Colores**: el botón «Colores» de la barra (o `Ctrl+T` / `⌘T`) alterna entre colorear el mapa por carpeta
  (por posición) o por tipo de archivo. Antes era la tecla `T`: ahora esa letra salta a una carpeta (ver
  abajo). La opción «Colorear el mapa por tipo de archivo al abrir» de Configuración ▸ xtree lo deja
  elegido desde el arranque.
- **Saltar por letra**: con la tabla enfocada, escribí las primeras letras de un nombre y va a la primera
  fila del nivel actual que empieza así (sin distinguir mayúsculas ni acentos). Las letras seguidas dentro
  de un segundo se juntan («te» va a «temp»); repetir la misma letra pasa a la siguiente que empieza igual,
  como en la lista de archivos.
- **Buscar en xtree**: `Ctrl+F` (`⌘F`) o la lupa de la barra abren una caja arriba que busca por nombre en
  **todo lo analizado**, no solo en el nivel que ves, y sin leer el disco: usa lo que xtree ya tiene en
  memoria. Busca mientras escribís y, si todavía está analizando, en lo que ya se leyó.
  - Los resultados salen en una lista bajo la caja con el nombre, la ruta (relativa a lo analizado) y el
    tamaño; las carpetas primero y, dentro de cada tipo, las más pesadas primero. Muestra hasta 200 y dice
    «y N más».
  - `↑` `↓` se mueven, `Enter` entra en el mapa en esa carpeta (o en la carpeta del archivo, con el archivo
    marcado) y `Esc` cierra la búsqueda; un segundo `Esc` vuelve a xdir.
  - Con muchos millones de elementos busca en un hilo aparte, así que la ventana no se traba, y se
    cancela si seguís escribiendo.
- La tarjeta del elemento elegido tiene «Abrir en el panel» (una carpeta se abre; un archivo, su
  carpeta con el archivo enfocado), «Copiar ruta» y, en carpetas, «Explorar aquí» (entra en el mapa).
- Mientras analiza muestra un cronómetro y, si es un disco entero, el porcentaje. Al terminar dice
  cuánto tardó.
- Si faltaron permisos, `Ctrl+Shift+A` (`⇧⌘A`) vuelve a analizar con permisos (administrador en Windows; en macOS, el ajuste
  de Acceso total al disco).
- **Seguí trabajando mientras analiza**: cerrá la vista y el análisis sigue. El botón de la barra de
  estado (y la entrada del árbol) muestra el avance, un tilde verde al terminar o un aviso si hubo carpetas
  sin permiso. Pasá el mouse para ver el detalle.

### Historial de crecimiento

- Cada vez que xtree termina un análisis completo guarda una **foto** con el tamaño de las carpetas de los
  dos primeros niveles y de las que pesan 100 MB o más. Guarda una por día el último mes y una por semana
  hasta un año. No guarda para discos de red. El historial se arma solo cuando analizás.
- La tarjeta de la carpeta elegida suma **7 · 30 · 90 días**, el cambio en ese período («+14,2 GB en 7
  días»), un gráfico y **las 5 subcarpetas que más crecieron** (clic entra en esa carpeta; las nuevas dicen
  «nueva»). Sin fotos dice «Sin historial todavía»; con una, «Primera foto».
- En la tabla, una **▲** junto al tamaño marca las carpetas que crecieron mucho (al menos 100 MB y, además,
  al menos 1 GB o un 25 %); el cartel dice cuánto.
- Si una carpeta no se pudo leer en una foto y sí en otra (por ejemplo, el primer análisis en la Mac sin
  «Acceso total al disco»), el cambio se muestra aproximado («≈ … aprox. (sin permiso)») y no lleva ▲.
- Se apaga con «Guardar historial de tamaños» en Configuración ▸ xtree, donde también está «Borrar
  historial». Se guarda en la carpeta `xtree-historial` junto a `config.toml`.

## Archivos

- **Copiar, cortar, pegar, deshacer** con los atajos de siempre, arrastrando entre paneles o desde y hacia
  otras aplicaciones. Copiar y mover entre carpetas del disco usa la [ventana de copia](#ventana-de-copia)
  de xdir, igual en Windows y en macOS (en macOS sigue clonando en APFS). Pegar en la misma carpeta hace
  una copia «nombre copia», como Duplicar.
- **Carpeta nueva** (`Ctrl+Shift+N` / `⇧⌘N`, o el botón del pie del panel) y **Archivo de texto nuevo**
  (`Ctrl+Alt+N` / `⌥⌘N`), también desde el clic derecho en el espacio vacío de la carpeta en la Mac: se crean y queda abierto el renombrado. Se deshacen con `Ctrl+Z` (`⌘Z`).
- **Renombrar** en línea con `F2`. Con varios seleccionados, `F2` abre [Renombrar varios](#renombrar-varios).
- **Papelera** (`Supr` / `⌘⌫`) y **eliminar definitivamente** (`Shift+Supr` / `⌥⌘⌫`). Lo que está en la
  Papelera se puede [devolver](#devolver-desde-la-papelera).
- **Propiedades** (`Alt+Enter`) en Windows y Linux, **Obtener información** (`⌘I`) en macOS: abre el
  [panel de información](#panel-de-información) de la selección, o de la carpeta si no hay nada
  seleccionado.
- **Comparar contenido** (paleta o clic derecho, con dos archivos elegidos): ver
  [Comparar archivos y suma de verificación](#comparar-archivos-y-suma-de-verificación).
- **Menú contextual**: en Windows, el del Explorador; xdir le suma «Vista rápida», «Copiar como ruta de
  acceso» y sus acciones (Duplicar, Comprimir, Extraer, Crear acceso directo, Mostrar el original, Carpeta
  nueva con la selección, Renombrar N elementos…, Expulsar). En el fondo de la carpeta suma «Ver»,
  «Ordenar por», «Agrupar por», «Actualizar», «Pegar» y «Deshacer».

## Duplicar

- `Ctrl+D` (`⌘D`), «Duplicar» del clic derecho o la paleta: crea al lado de cada seleccionado «nombre
  copia» (antes de la extensión: «informe copia.pdf»); si ya existe, «nombre copia 2», «copia 3»… Igual
  en Windows y en macOS. Las carpetas se copian enteras.
- Al terminar quedan seleccionadas las copias. Un `Ctrl+Z` las saca.

## Carpeta nueva con la selección

- `Ctrl+Shift+Alt+N` (`⌃⌘N`, como el Finder), «Carpeta nueva con la selección» del clic derecho (con dos o
  más seleccionados) o la paleta. En los teclados español y latinoamericano `Ctrl+Alt` es `AltGr`.
- Crea «Carpeta nueva con N elementos» (« 2» si ya existe), mueve ahí la selección y deja abierto el
  renombrado. Un `Ctrl+Z` devuelve todo a su lugar.

## Ventana de copia

Copiar, mover, pegar, arrastrar, duplicar, comprimir, extraer y devolver de la Papelera pasan por una
ventana propia de xdir (una ventana aparte, que no traba el resto: se sigue trabajando mientras copia).

- **Aparece si la operación tarda más de un segundo** (o antes, si hay un conflicto o un error); lo rápido
  no muestra nada. Cuando la cola termina sin errores se cierra sola. «Mostrar operaciones» en la paleta la
  vuelve a abrir.
- **La cola**: cada operación con su barra, porcentaje, velocidad, tiempo restante y el archivo actual, y
  **un gráfico de la velocidad** de la copia en curso. **Pausa** / **Reanudar** y **Cancelar** en cada
  una. Las que usan el mismo disco que otra en curso esperan «En cola»; las de discos distintos corren a la
  vez.
- **Conflictos**: si algo ya existe en el destino, la operación espera y muestra los dos (tamaño y fecha)
  con **Reemplazar**, **Conservar ambos** (agrega « 2», « 3»… antes de la extensión: «informe 2.pdf»),
  **Omitir** y, en carpetas, **Combinar** (entra y decide archivo por archivo). «Hacer esto con todos»
  aplica la elección a los conflictos que quedan.
- **Nada se pierde**: «Reemplazar» escribe primero en un temporal y recién al terminar bien pone el nuevo
  en lugar del viejo; lo reemplazado va a la Papelera (así `Ctrl+Z` lo devuelve). Cancelar borra solo el
  archivo a medio copiar. Mover a otro disco copia, comprueba y recién ahí borra el original.
- **Errores**: un archivo en uso, sin permiso o que desapareció no corta la operación; al final dice
  «Terminó con N errores», con la lista y **Reintentar** (solo esos). Si no hay espacio, la operación no
  empieza y avisa cuánto falta.
- Cada operación se deshace con un solo `Ctrl+Z` (`⌘Z`).
- Si cerrás xdir con operaciones en curso, pregunta si las cancelás.
- Borrar y mandar a la Papelera no pasan por esta ventana. Las copias desde o hacia carpetas virtuales
  (teléfonos, la Red del Explorador) siguen con el sistema.

## Renombrar varios

- `F2` con varios seleccionados, «Renombrar N elementos…» del clic derecho o «Renombrar varios…» en la
  paleta. Se abre un panel a la derecha y la lista muestra al lado de cada nombre el nuevo mientras
  escribís.
- Modos, como el Finder: **Reemplazar texto** (buscar y reemplazar con), **Agregar texto** (antes o
  después del nombre) y **Formato** (nombre y número, nombre y contador con ceros, o nombre y fecha de
  modificación; con el texto base y el número inicial). Se numera en el orden de la lista.
- La extensión no se toca. Los choques (dos nombres iguales, un nombre que ya existe, vacíos o con
  caracteres no válidos) se marcan en rojo en la fila y «Renombrar» queda apagado hasta corregirlos.
- «Renombrar» aplica todo junto (aunque los nombres se crucen) y un solo `Ctrl+Z` lo deshace. «Cancelar»
  o `Esc` vuelven a la lista normal.

## Comprimir y extraer

- **Comprimir** (clic derecho o paleta): un elemento da «nombre.zip»; varios, «Archivo.zip» (« 2» si ya
  existe). Al terminar queda seleccionado el zip.
- **Extraer aquí** pone el contenido en la carpeta del archivo; **Extraer en una carpeta** (en el menú,
  «Extraer en "nombre"») crea la carpeta con el nombre del archivo (« 2» si existe). Si el archivo trae una
  sola carpeta arriba de todo, no queda repetida («Viaje/Viaje»). `__MACOSX` no se extrae.
- Formatos: `.zip` en todos los sistemas; `.tar.gz` y `.tgz` también en macOS y Linux.
- El avance, la pausa, cancelar, los conflictos y los errores son los de la [ventana de copia](#ventana-de-copia).
- Si el contenido es muy grande (más de 10 GB, más de 100 veces lo que ocupa el archivo o más de 100.000
  elementos), pregunta antes de extraer.
- Zips con contraseña: xdir no la pide; ofrece «¿Abrir con el sistema?».
- Lo extraído hereda la **marca de descargado** del archivo: en Windows la marca de la web (SmartScreen y
  la Vista protegida siguen avisando); en macOS la cuarentena (Gatekeeper sigue pidiendo permiso).

## Navegar dentro de archivos comprimidos

- **Doble clic** (o `Enter`) en un `.zip` (o `.tar.gz` / `.tgz` en macOS y Linux) lo abre como una carpeta
  en el mismo panel: la barra muestra `Descargas › fotos.zip › 2024`, y andan subir, Atrás y Adelante,
  pestaña nueva, la búsqueda del panel y la sesión. Con `Alt` (`⌥`) + doble clic se abre con el programa
  del sistema, como antes.
- Las columnas son Nombre, Tamaño, **Tamaño comprimido** y Fecha de modificación. Todas las carpetas de
  adentro de comprimidos comparten una misma vista.
- **Abrir** un archivo de adentro lo extrae solo a él a una carpeta temporal de xdir y lo abre con su
  programa; la vista previa, la Galería y la vista rápida usan esa misma extracción. Las temporales se
  borran al cerrar xdir. Lo que edites ahí en otro programa no vuelve al zip.
- Un zip dentro de otro también se puede abrir y recorrer.
- **Sacar cosas**: copiá (`Ctrl+C` / `⌘C`) y pegá en otro panel, o arrastrá a otro panel de xdir; se extrae
  con la [ventana de copia](#ventana-de-copia) y sus conflictos. «Extraer aquí» y «Extraer en…» siguen en
  el clic derecho. Lo extraído hereda la marca de descargado del archivo, como al extraer.
- **Solo lectura**: adentro no se puede borrar, renombrar, cortar, pegar, crear carpetas ni archivos,
  duplicar ni comprimir. Esas entradas del menú aparecen apagadas y por atajo avisa «El contenido de un
  archivo comprimido es solo de lectura».
- Un zip con contraseña o dañado no se abre adentro: ofrece «¿Abrir con el sistema?». Los enlaces de
  adentro se muestran pero no se siguen, y los nombres no válidos se ven pero no se abren ni se copian.

## Accesos directos

- **Crear acceso directo** (clic derecho o paleta), en la misma carpeta: en Windows un `.lnk` («nombre -
  Acceso directo»), en macOS un alias («nombre alias»), en Linux un enlace («Enlace a nombre»). Queda con
  el renombrado abierto; `Ctrl+Z` lo saca.
- **Mostrar el original** (en el clic derecho de un acceso directo, alias o enlace, y en la paleta): abre
  su carpeta en el panel con el original seleccionado, o avisa si ya no existe.

## Devolver desde la Papelera

- **Devolver** en el clic derecho de lo que está en la Papelera, en la paleta y como botón cuando el panel
  muestra la Papelera. Cada elemento vuelve a su carpeta original (si ya no existe, se crea); si ahí ya hay
  algo con ese nombre, conflicto de la [ventana de copia](#ventana-de-copia).
- En la Papelera de la Mac, `⌘⌫` y `⌦` devuelven, como en el Finder.
- En macOS se usa el lugar que guarda el Finder (y el que anota xdir de lo que manda él); si no se sabe de
  dónde vino, «Devolver» queda apagado.

## Expulsar discos

- Los discos extraíbles, externos, lectoras e imágenes montadas tienen un botón **⏏** en «Este equipo» y en
  el árbol, y «Expulsar» en el clic derecho y en la paleta (sobre el disco enfocado o el de la carpeta del
  panel). En macOS también las carpetas de red.
- Antes de expulsar, xdir suelta lo suyo en ese disco y las pestañas que estaban ahí pasan a «Este equipo».
  Si hay copias sobre el disco, pregunta si se cancelan.
- Mientras expulsa, la barra de estado dice «Expulsando "USB (E:)"…» (o «Esperando a que terminen N
  operaciones…» si hay copias) y el ⏏ de ese disco gira y no se puede tocar de nuevo, en el árbol, Este
  equipo, el panel de información y Configuración ▸ Red. Lo mismo al desconectar una carpeta de red.
- Al terminar: «Se expulsó "USB (E:)": ya lo podés quitar». Si está ocupado, dice qué programa lo usa
  (cuando el sistema lo informa) con «Reintentar». Si el sistema no responde en 60 s, avisa el error y el
  ⏏ vuelve a funcionar.

## Panel de información

- `Alt+Enter` (`⌘I`), o «Propiedades» / «Obtener información» del clic derecho, abre el panel
  **Información** a la derecha de los paneles (en el lugar de la vista previa). Muestra lo seleccionado en
  el panel activo, o la carpeta si no hay nada; en «Este equipo», el disco. Se cierra con su botón o con el
  mismo atajo.
- Secciones que se pliegan (y se recuerda cuáles abriste):
  - **Encabezado**: imagen, nombre, tipo, tamaño y fecha.
  - **Etiquetas**: ver, agregar y quitar (en macOS las del Finder; en Windows las palabras clave, en los
    formatos que las admiten).
  - **General**: tipo, tamaño exacto y en disco, ubicación (clic para ir), fechas; en carpetas, el tamaño y
    la cantidad de elementos (se calcula aparte); en discos, capacidad, libre y formato. Casillas
    **Oculto** y **Solo lectura** en Windows, **Bloqueado** y **Oculto** en macOS.
  - **Más información**: dimensiones, duración, autores, artista, álbum y la última apertura.
  - **Nombre y extensión**: renombrar desde acá; en macOS, «Ocultar la extensión».
  - **Comentarios**: editables (los del Finder en macOS; la propiedad «Comentarios» en Windows).
  - **Abrir con**: la app de ahora y las que pueden abrirlo. En macOS elegir una la deja para ese archivo
    y «Cambiar todos…» para el tipo; en Windows elegir una lo abre esa vez y «Cambiar todos…» abre el
    diálogo «Abrir con» del sistema.
  - **Compartir y permisos**: dueño, grupo y todos; editables en macOS (con «Aplicar a los elementos
    incluidos» en carpetas), solo para ver en Windows.
  - **Suma de verificación** (solo archivos, plegada de fábrica): SHA-256 o MD5, «Copiar» y «Comparar
    con…» (ver [Comparar archivos y suma de verificación](#comparar-archivos-y-suma-de-verificación)).
- Con varios seleccionados: cuántos, el tamaño total y las casillas para todos.
- **«Más en el sistema…»** abre la ventana de Propiedades del Explorador o la de información del Finder.
- No baja archivos que están solo en la nube: lo que haría falta leer se muestra vacío.

## Comparar archivos y suma de verificación

### Comparar contenido

- Elegí **dos archivos** (no carpetas): uno en cada panel (el que está elegido en el panel activo y el del
  otro panel) o los dos en el mismo panel. Después «Comparar contenido» desde la paleta o el clic derecho
  (no trae atajo de fábrica; se le puede asignar uno, `comparar_contenido`). Con otra cosa elegida avisa que
  hacen falta dos archivos.
- Si los tamaños son distintos, responde «Distintos (tamaños distintos)» al instante, sin leer nada.
- Si no, compara **byte a byte** en segundo plano, con barra de avance y **Cancelar**, y se detiene en el
  primer byte distinto. El resultado dice **Iguales** o **Distintos** con la posición de ese byte. Si las
  dos rutas son el mismo archivo (un enlace duro, otro camino al mismo lugar), dice «Es el mismo archivo».
- El resultado aparece en un panel a la derecha, con el nombre, la carpeta y el tamaño de cada uno y, para
  cada archivo, **Calcular SHA-256** (con «Copiar» cuando termina).
- **Red y comprimidos**: sirve con archivos de carpetas de red (una conexión lenta pero viva no se corta; un
  servidor que se cuelga avisa «no responde» sin trabar la ventana) y con archivos dentro de un comprimido
  (se extraen antes a la carpeta temporal de xdir, con sus mismos límites). Expulsar un disco o desconectar
  un servidor corta estos trabajos.
- Nada de esto lee en el hilo de la ventana, así que podés seguir trabajando mientras compara.

### Suma de verificación

- En el [panel de información](#panel-de-información) de un archivo, la sección **Suma de verificación**
  (plegada de fábrica): elegí **SHA-256** o **MD5** y tocá **Calcular**. Muestra la suma en hexadecimal y en
  minúscula, con **Copiar**.
- Se calcula en segundo plano, con avance y **Cancelar**; se corta solo al cambiar de archivo o cerrar el
  panel. Con archivos en la red o dentro de comprimidos se comporta como al comparar.
- **Comparar con…**: pegá la suma que publica la página de descarga y dice **Coincide** o **No coincide**.
  Se ignoran los espacios y las mayúsculas, y entiende los formatos habituales: `hash  nombre`,
  `SHA256 (archivo) = hash`, la tabla de `Get-FileHash`, `sha256:hash` y los archivos de sumas de varias
  líneas (toma la del archivo). Detecta el algoritmo por el largo: 64 caracteres es SHA-256 y 32, MD5; si
  todavía no calculaste esa suma, la calcula.

## Red

- **Conectar a un servidor…** (`Ctrl+K` / `⌘K`, la paleta o el clic derecho en «Red» del árbol y en el
  fondo de «Este equipo»): escribí la dirección (`smb://servidor/recurso` o `\\servidor\recurso`;
  también `afp://` en macOS) y «Conectar» (o `Enter`). Un nombre suelto (`nas`) se toma como `smb://nas`.
  Lo conectado se abre en una pestaña nueva.
- Abajo están los **favoritos** (la estrella del campo agrega o quita la dirección) y los **recientes**
  (las últimas 10). Un clic pone la dirección en el campo, doble clic conecta.
- **Las contraseñas las pide y las guarda el sistema** (Llavero en macOS, Administrador de credenciales en
  Windows); xdir no guarda ninguna.
- Escribir `smb://…` o `\\…` en la barra de dirección también conecta.
- **Red en el árbol**: favoritos, lo conectado ahora (con ⏏) y las máquinas que anuncia la red local (en
  Windows, las de la Red del Explorador; en macOS, las de Bonjour, que la primera vez piden permiso de «Red
  local»). Clic derecho: «Conectar a un servidor…», «Desconectar», agregar o quitar de favoritos y «Copiar
  la dirección».
- **Desconectar** con el ⏏, «Desconectar» o «Expulsar»: como expulsar un disco (pregunta si hay copias
  sobre esa conexión). Si algo lo está usando, ofrece «Reintentar» y, si el sistema lo permite,
  «Desconectar igual».
- **Unidades de red (solo Windows)**: «Conectar unidad de red…» (letra, carpeta, «Conectar de nuevo al
  iniciar sesión» y «Conectar con otras credenciales», como el Explorador) y «Desconectar unidad de
  red…», en la paleta y en el clic derecho de «Este equipo» y de «Red». Las unidades de red siguen
  también en «Este equipo».
- **Una carpeta de red lenta no traba la ventana**: si tarda, la lista muestra «Conectando con "nas"…» y,
  a los 20 segundos, «"nas" no responde» con «Reintentar» y «Cerrar la pestaña». Mientras tanto se puede
  seguir usando todo lo demás. Si el servidor no avisa los cambios, `F5` recarga.
- Favoritos y recientes se editan en Configuración ▸ Red (ver [[Configuración|Configuracion]]).

## Copiar rutas

- **«Copiar las rutas como texto»** (`Ctrl+Shift+C` / `⌥⌘C`) o **«Copiar como ruta de acceso»** del clic
  derecho: copia las rutas de la selección entre comillas, una por línea.

## Terminal en la carpeta

- El botón de terminal del panel abre un menú con las terminales instaladas:
  - Windows: PowerShell (la 7 si está instalada), CMD, Windows Terminal y Git Bash si los tenés.
  - macOS: Terminal, y si los tenés iTerm, Ghostty, Warp, WezTerm, Alacritty, kitty, Hyper y Tabby.
  - Linux: todas las que estén en el PATH.
- **Terminal por defecto**: «Abrir la terminal en la carpeta» (paleta, atajo propio) y «Abrir en la
  terminal» del clic derecho sobre el fondo de la carpeta (macOS) abren la que elijas en Configuración ▸
  Avanzado ▸ Terminal, o con clic derecho sobre una del menú → «Usar por defecto». En el menú, la elegida
  dice «Por defecto». Si no elegís ninguna, es la primera.
- Una terminal que no aparece sola se agrega con `terminal_propia` en `config.toml` (ver
  [[Configuración|Configuracion]]).
- «Abrir CMD en la carpeta» (solo Windows) sigue abriendo CMD.

## Apariencia

- **Modo claro y oscuro**: sigue al sistema hasta que lo cambiás en la rueda dentada o con «Cambiar entre
  modo claro y oscuro».
- **Color de acento**: doce colores, el del sistema o uno personalizado, en la rueda dentada.
- **Colores por tipo de archivo**: el nombre se pinta según el tipo (PDF, imágenes, comprimidos…). Se
  prende en la rueda dentada y se ajusta en `config.toml`.
- **Mostrar extensiones** y **Mostrar archivos ocultos**: switches de la rueda dentada (los ocultos también
  con `Ctrl+H` / `⇧⌘.`).

## Configuración

- **La pestaña Configuración** (`Ctrl+,` / `⌘,`, «Más opciones…» de la rueda dentada o la paleta) tiene
  todo lo que se puede ajustar, con buscador: Apariencia, Lista y vistas, Árbol, Vista previa, Atajos de
  teclado, Red, xtree y Avanzado. Es una pestaña más: se cierra, se arrastra a otro panel y hay una sola.
- Los atajos se cambian ahí mismo apretando la combinación nueva (ver
  [[Atajos de teclado|Atajos-de-teclado]]).

Todo lo de la pestaña, la rueda dentada y `config.toml` está en [[Configuración|Configuracion]].

## Novedades

La pestaña **Novedades** muestra qué cambió en cada versión (el `CHANGELOG.md` del repo, el mismo
texto que las notas de cada release). Se abre desde la rueda dentada (Novedades · Más opciones… ·
Acerca de xdir), desde **Acerca de xdir**, desde la paleta (`novedades`) y en la Mac desde el menú xdir.
No necesita internet: el texto viene con la app.

La primera vez que abrís una versión nueva, la barra de estado muestra «xdir se actualizó a X · Ver
novedades»; con un clic se abre la pestaña en esa versión.

## Acerca de xdir

En la rueda dentada (o en el menú xdir de la Mac): la versión, un botón para ver las **Novedades** y
otro para reportar un problema.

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
- **Barra de estado**: muestra cuántos elementos hay y, con algo seleccionado, cuántos y cuánto pesan
  (las carpetas no suman). Indica «(filtrado)» cuando hay filtros por columna.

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

- **Agregar o quitar** la carpeta actual con la estrella de la barra de dirección o `Ctrl+D` (`⌘D`).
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
- **El árbol sigue al panel**: despliega y muestra la carpeta del panel activo cuando cambia. Se apaga
  con el switch de la rueda dentada o con `arbol_sigue_panel` en `config.toml`.
- En Windows, «Anclar a Acceso rápido» / «Desanclar de Acceso rápido» en el menú del fondo de la carpeta.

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
  «Mapa de uso de disco (xtree)». Analiza la carpeta del panel activo (o un disco que elijas arriba).
- Muestra lo más pesado de la carpeta en una tabla y en un mapa. Clic selecciona, doble clic entra,
  clic derecho o `Retroceso` suben, `T` cambia los colores (por tipo o por posición) y `F5` vuelve a analizar.
- La tarjeta del elemento elegido tiene «Abrir en el panel» (una carpeta se abre; un archivo, su
  carpeta con el archivo enfocado), «Copiar ruta» y, en carpetas, «Explorar aquí» (entra en el mapa).
- Mientras analiza muestra un cronómetro y, si es un disco entero, el porcentaje. Al terminar dice
  cuánto tardó.
- Si faltaron permisos, `A` vuelve a analizar con permisos (administrador en Windows; en macOS, el ajuste
  de Acceso total al disco).
- **Seguí trabajando mientras analiza**: cerrá la vista y el análisis sigue. El botón de la barra de
  estado (y la entrada del árbol) muestra el avance, un tilde verde al terminar o un aviso si hubo carpetas
  sin permiso. Pasá el mouse para ver el detalle.

## Archivos

- **Copiar, cortar, pegar, deshacer** con los atajos de siempre, arrastrando entre paneles o desde y hacia
  otras aplicaciones. En Windows se usan el progreso y los conflictos del Explorador; en macOS las copias
  usan el clonado de APFS.
- **Carpeta nueva** (`Ctrl+Shift+N` / `⇧⌘N`, o el botón del pie del panel) y **Archivo de texto nuevo**
  (`Ctrl+Alt+N` / `⌥⌘N`): se crean y queda abierto el renombrado. Se deshacen con `Ctrl+Z` (`⌘Z`).
- **Renombrar** en línea con `F2`.
- **Papelera** (`Supr` / `⌘⌫`) y **eliminar definitivamente** (`Shift+Supr` / `⌥⌘⌫`).
- **Propiedades** (`Alt+Enter`) en Windows, **Obtener información** (`⌘I`) en macOS: de la selección, o de
  la carpeta si no hay nada seleccionado.
- **Menú contextual**: en Windows, el del Explorador; xdir le suma «Vista rápida» y «Copiar como ruta de
  acceso». En el fondo de la carpeta suma «Ver», «Ordenar por», «Agrupar por», «Actualizar», «Pegar» y
  «Deshacer».

## Copiar rutas

- **«Copiar las rutas como texto»** (`Ctrl+Shift+C` / `⌥⌘C`) o **«Copiar como ruta de acceso»** del clic
  derecho: copia las rutas de la selección entre comillas, una por línea.

## Terminal en la carpeta

- El botón de terminal del panel abre un menú con las consolas: en Windows, PowerShell (la 7 si está
  instalada), CMD y Windows Terminal si la tenés; en macOS, Terminal e iTerm si la tenés.
- También desde la paleta: «Abrir PowerShell en la carpeta» y «Abrir CMD en la carpeta» (en macOS,
  «Abrir Terminal en la carpeta»).

## Apariencia

- **Modo claro y oscuro**: sigue al sistema hasta que lo cambiás en la rueda dentada o con «Cambiar entre
  modo claro y oscuro».
- **Color de acento**: doce colores, el del sistema o uno personalizado, en la rueda dentada.
- **Colores por tipo de archivo**: el nombre se pinta según el tipo (PDF, imágenes, comprimidos…). Se
  prende en la rueda dentada y se ajusta en `config.toml`.
- **Mostrar extensiones** y **Mostrar archivos ocultos**: switches de la rueda dentada (los ocultos también
  con `Ctrl+H` / `⇧⌘.`).

Todo lo de la rueda dentada y `config.toml` está en [[Configuración|Configuracion]].

## Acerca de xdir

En la rueda dentada (o en el menú xdir de la Mac): la versión, el aviso de versión nueva para
actualizar y un botón para reportar un problema.

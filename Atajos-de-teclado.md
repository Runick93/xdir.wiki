# Atajos de teclado

En macOS los atajos siguen las convenciones del Finder: donde en Windows va **Ctrl** va **⌘**, y donde
va **Alt** va **⌥** (⇧ es Shift). Algunos cambian de tecla en la Mac porque el sistema ya las usa
(⌘H oculta la app, ⇧⌘3, ⇧⌘4 y ⇧⌘5 son las capturas de pantalla): en esas filas la tecla de la Mac es
distinta, no solo el símbolo.

Todos los atajos de las tablas se pueden cambiar o quitar en `config.toml` (ver
[[Configuración|Configuracion]]). La paleta de comandos (`Ctrl+Shift+P`, `⇧⌘P`) muestra al lado de
cada acción su atajo actual, así que siempre podés consultarlos ahí.

Las acciones sin atajo de fábrica están al final; se usan desde la paleta de comandos y también se
les puede asignar uno.

## Navegación

| Acción | Windows y Linux | macOS |
|---|---|---|
| Ir a una carpeta… (salto rápido) | `Ctrl+P` | `⌘P` |
| Atrás | `Alt+←`, botón atrás del mouse | `⌘[`, `⌘←`, botón atrás del mouse |
| Adelante | `Alt+→`, botón adelante del mouse | `⌘]`, `⌘→`, botón adelante del mouse |
| Subir a la carpeta superior | `Alt+↑`, `Retroceso` | `⌘↑`, `⌫` |
| Recargar | `F5` | `F5`, `⌘R` |
| Escribir una ruta | `Ctrl+L`, `F4`, `Alt+D` | `⌘L`, `⇧⌘G`, `F4` |
| Buscar en la carpeta y sus subcarpetas | `Ctrl+F` | `⌘F` |
| Mostrar u ocultar archivos ocultos | `Ctrl+H` | `⇧⌘.` |

## Pestañas y paneles

| Acción | Windows y Linux | macOS |
|---|---|---|
| Pestaña nueva | `Ctrl+T` | `⌘T` |
| Cerrar pestaña | `Ctrl+W` | `⌘W` |
| Reabrir la última pestaña cerrada | `Ctrl+Shift+T` | `⇧⌘T` |
| Pestaña siguiente | `Ctrl+AvPág` | `⌘⇟` |
| Pestaña anterior | `Ctrl+RePág` | `⌘⇞` |
| Grupo siguiente (sin grupos: pestaña siguiente) | `Ctrl+Tab` | `⌘⇥` ¹ |
| Grupo anterior (sin grupos: pestaña anterior) | `Ctrl+Shift+Tab` | `⇧⌘⇥` ¹ |
| Panel siguiente | `Tab` | `⇥` |
| Panel anterior | `Shift+Tab` | `⇧⇥` |
| Ir al panel 1, 2, 3 o 4 | `Alt+1` … `Alt+4` | `⌥1` … `⌥4` |
| Layout: 1 panel | `Ctrl+1` | `⌘1` |
| Layout: 2 paneles lado a lado | `Ctrl+2` | `⌘2` |
| Layout: 2 paneles apilados | `Ctrl+3` | `⌘3` |
| Layout: 3 paneles | `Ctrl+4` | `⌘4` |
| Layout: 4 paneles | `Ctrl+5` | `⌘5` |
| Maximizar o restaurar el panel | `Ctrl+M` | `⌘M` |
| Agregar o quitar de favoritos | `Ctrl+D` | `⌘D` |
| Mostrar u ocultar la barra de favoritos | `Ctrl+Shift+B` | `⇧⌘B` |

¹ macOS usa ⌘⇥ y ⇧⌘⇥ para cambiar de aplicación, así que en la Mac estos dos atajos pueden no llegar a
xdir. Si te pasa, asignales otra tecla en `config.toml` (`grupo_siguiente`, `grupo_anterior`).

## Selección

| Acción | Windows y Linux | macOS |
|---|---|---|
| Seleccionar todo | `Ctrl+A` | `⌘A` |
| Invertir selección | `Ctrl+I` | `⌥⌘I` |
| Seleccionar por patrón… | `Ctrl+Más` (también el `+` del teclado numérico) | `⌘+` |
| Deseleccionar por patrón… | `Ctrl+Menos` (también el `-` del teclado numérico) | `⌘-` |

## Archivos

| Acción | Windows y Linux | macOS |
|---|---|---|
| Copiar | `Ctrl+C` | `⌘C` |
| Cortar | `Ctrl+X` | `⌘X` |
| Pegar | `Ctrl+V` | `⌘V` |
| Copiar las rutas como texto | `Ctrl+Shift+C` | `⌥⌘C` |
| Deshacer | `Ctrl+Z` | `⌘Z` |
| Carpeta nueva | `Ctrl+Shift+N` | `⇧⌘N` |
| Archivo de texto nuevo | `Ctrl+Alt+N` | `⌥⌘N` |
| Enviar a la papelera (Mac: «Trasladar a la Papelera») | `Supr` | `⌘⌫`, `⌦` |
| Eliminar definitivamente | `Shift+Supr` | `⌥⌘⌫`, `⇧⌦` |
| Renombrar | `F2` | `F2` |
| Propiedades (Mac: «Obtener información») | `Alt+Enter` | `⌘I` |

## Vistas

| Acción | Windows y Linux | macOS |
|---|---|---|
| Vista: detalles | `Ctrl+Shift+1` | `⌥⌘1` |
| Vista: íconos medianos | `Ctrl+Shift+2` | `⌥⌘2` |
| Vista: íconos grandes | `Ctrl+Shift+3` | `⌥⌘3` |
| Vista: miniaturas | `Ctrl+Shift+4` | `⌥⌘4` |
| Vista: lista | `Ctrl+Shift+5` | `⌥⌘5` |
| Vista: contenido | `Ctrl+Shift+6` | `⌥⌘6` |
| Vista: galería | `Ctrl+Shift+7` | `⌥⌘7` |
| Vista anterior o siguiente (de la más compacta a la más grande) | `Ctrl` + rueda del mouse | `⌘` + rueda |

## Vista previa y vista rápida

| Acción | Windows y Linux | macOS |
|---|---|---|
| Mostrar u ocultar la vista previa (columna derecha) | `Alt+P` | `⌥⌘P` |
| Vista rápida | `Espacio` | `Espacio` |

Con la vista rápida abierta:

- `Espacio` o `Esc` la cierran.
- `←` / `↑` pasan al anterior y `→` / `↓` al siguiente. Si había varios elementos seleccionados recorre
  solo esos; si no, toda la carpeta, y la selección de la lista acompaña.
- La rueda y los clics van al visor (para recorrer un PDF o un documento).

`Espacio` no abre la vista rápida si no hay nada seleccionado, si estás escribiendo un nombre para saltar
a él (ahí el espacio es parte del nombre) o si el foco está en el encabezado de un grupo (ahí lo pliega).

## xtree

Con la vista de xtree abierta:

| Tecla | Qué hace |
|---|---|
| `T` | Colorear el mapa por tipo de archivo o por posición |
| `F5` | Volver a analizar |
| `Retroceso` (Mac: `⌫`) o clic derecho | Subir a la carpeta superior |
| `A` | Volver a analizar con permisos (administrador en Windows; en macOS abre el ajuste de Acceso total al disco). Solo si faltaron permisos |
| `Esc` | Cerrar el menú de discos, o cerrar xtree |

Mientras xtree está abierto siguen andando la paleta de comandos y las acciones que no tocan los
paneles; las demás cierran xtree para que se vea el efecto.

## Otros

| Acción | Windows y Linux | macOS |
|---|---|---|
| Paleta de comandos | `Ctrl+Shift+P` | `⇧⌘P` |
| Mostrar u ocultar el árbol de carpetas (en las versiones con árbol) | `Ctrl+Shift+E` | `⇧⌘E` |
| Abrir la configuración | (sin atajo; desde la paleta) | `⌘,` (menú xdir → Configuración…) |

En la Mac también están los de toda app: `⌘H` oculta xdir y `⌘Q` lo cierra.

## Acciones sin atajo de fábrica

Se usan desde la paleta de comandos (o desde los menús) y se les puede asignar un atajo en `config.toml`
con el identificador de la izquierda.

| Identificador | Acción |
|---|---|
| `este_equipo` | Ir a Este equipo |
| `powershell` | Abrir PowerShell en la carpeta (Mac: «Abrir Terminal en la carpeta») |
| `cmd` | Abrir CMD en la carpeta (solo Windows) |
| `modo_oscuro` | Cambiar entre modo claro y oscuro |
| `guardar_grupo` | Guardar paneles y carpetas como grupo… |
| `barra_grupos` | Mostrar u ocultar la barra de grupos |
| `abrir_configuracion` | Abrir la configuración (config.toml) |
| `xtree` | Mapa de uso de disco (xtree) |
| `acerca_de` | Acerca de xdir (versión y reportar un problema) |
| `ordenar_nombre`, `ordenar_modificado`, `ordenar_creado`, `ordenar_tipo`, `ordenar_extension`, `ordenar_tamano` | Ordenar por nombre, fecha de modificación, fecha de creación, tipo, extensión o tamaño (repetirlo invierte el orden) |
| `agrupar_nombre`, `agrupar_modificado`, `agrupar_creado`, `agrupar_tipo`, `agrupar_tamano`, `agrupar_dimensiones`, `agrupar_duracion`, `no_agrupar` | Agrupar por nombre, fechas, tipo, tamaño, dimensiones o duración, o no agrupar |
| `vista_en_todas` | Usar esta vista en todas las carpetas |
| `restablecer_vista` | Restablecer la vista de esta carpeta |
| `quitar_filtros` | Quitar los filtros |

## Teclas fijas

Estas no están en `config.toml` y no se pueden cambiar.

**En la lista**

- `↑` `↓` `←` `→`, `RePág`, `AvPág`, `Inicio`, `Fin`: mueven la selección. Con `Shift` se arma un rango;
  con `Ctrl` (Mac: `⌘`) se mueve solo el foco, sin cambiar la selección.
- `Ctrl+Espacio`: suma o quita de la selección el elemento con foco. En la Mac sería `⌘Espacio`, que
  el sistema suele usar para Spotlight.
- `Enter` (Mac: `↩`): abre el elemento (en una carpeta, entra).
- En la vista **Lista** (columnas de arriba abajo), `↑`/`↓` pasan de a un elemento y `←`/`→` de a una
  columna. En las vistas de íconos y miniaturas, `↑`/`↓` saltan una fila de celdas.
- En la **Galería**, las cuatro flechas pasan al anterior o al siguiente, `RePág`/`AvPág` saltan lo que
  entra en la tira y la rueda sobre la tira también recorre.
- **Con grupos**: con el foco en el encabezado de un grupo, `←` lo pliega, `→` lo despliega y `Enter` o
  `Espacio` lo alternan. En Detalles y Contenido, `←` desde un elemento lleva al encabezado de su grupo.
- **Búsqueda por tipeo**: escribí las primeras letras de un nombre para saltar a él. Repetir la misma
  letra (`a`, `a`, `a`…) recorre los que empiezan con ella.
- `Esc`: cierra lo que esté flotando (Acerca de, la rueda dentada, el menú de terminales, el desplegable
  de filtros) o termina la búsqueda del panel.
- Tecla de menú o `Shift+F10` (Windows): menú contextual sobre el elemento con foco.

**En la paleta y el salto rápido**

- `↑` `↓`, `RePág`, `AvPág`: moverse por los resultados. `Enter`: abrir. `Esc`: cerrar.
- `Ctrl+Enter` (Mac: `⌘↩`), o `Ctrl`+clic: abre la carpeta elegida en una pestaña nueva.
- `Ctrl+P` / `Ctrl+Shift+P` (Mac: `⌘P` / `⇧⌘P`) con la paleta abierta: pasar de un modo al otro.

**Con el mouse**

- Botones laterales del mouse: atrás y adelante en el panel que está debajo. En la Mac también deslizar
  con dos dedos en el touchpad.
- Clic medio: en una pestaña la cierra; en una carpeta de la lista o en un favorito, lo abre en una
  pestaña nueva. `Ctrl`+clic (Mac: `⌘`+clic) en un favorito también.
- Doble clic en la tira de pestañas: maximizar o restaurar el panel. Doble clic en un divisor: lo vuelve
  al medio. Doble clic en el borde de una columna: la ajusta al contenido.
- Arrastrar archivos: en Windows como en el Explorador (en la misma unidad mueve y a otra copia; `Ctrl`
  copia y `Shift` mueve); en la Mac como en el Finder (`⌥` copia, `⌘` mueve).

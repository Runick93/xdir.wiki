# Atajos de teclado

En macOS los atajos siguen las convenciones del Finder: donde en Windows va **Ctrl** va **⌘**, y donde
va **Alt** va **⌥** (⇧ es Shift). Algunos cambian de tecla en la Mac porque el sistema ya las usa
(⌘H oculta la app, ⇧⌘3, ⇧⌘4 y ⇧⌘5 son las capturas de pantalla): en esas filas la tecla de la Mac es
distinta, no solo el símbolo.

Todos los atajos se pueden cambiar o quitar desde **Configuración ▸ Atajos de teclado** (ver
[Cambiar un atajo](#cambiar-un-atajo)) o a mano en `config.toml` (ver [[Configuración|Configuracion]]). La
paleta de comandos (`Ctrl+Shift+P`, `⇧⌘P`) muestra al lado de cada acción su atajo actual, así que siempre
podés consultarlos ahí.

Las acciones sin atajo de fábrica figuran en su grupo con «—»; se usan desde la paleta de comandos (y
muchas desde el clic derecho) y también se les puede asignar uno. Los identificadores para `config.toml`
están en [Identificadores](#identificadores).

## Navegación

| Acción | Windows y Linux | macOS |
|---|---|---|
| Ir a una carpeta… (salto rápido) | `Ctrl+P` | `⌘P` |
| Atrás | `Alt+←`, botón atrás del mouse | `⌘[`, `⌘←`, botón atrás del mouse |
| Adelante | `Alt+→`, botón adelante del mouse | `⌘]`, `⌘→`, botón adelante del mouse |
| Subir a la carpeta superior | `Alt+↑`, `Retroceso` | `⌘↑`, `⌫` |
| Recargar | `F5` | `F5`, `⌘R` |
| Escribir una ruta | `Ctrl+L`, `F4`, `Alt+D` | `⌘L`, `⇧⌘G`, `F4` |
| Buscar en la carpeta y sus subcarpetas (dentro de xtree, buscar en lo analizado) | `Ctrl+F` | `⌘F` |
| Ir a Este equipo | — | — |
| Agregar o quitar de favoritos | `Ctrl+Shift+D` | `⇧⌘D` |
| Mostrar u ocultar la barra de favoritos | `Ctrl+Shift+B` | `⇧⌘B` |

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
| Guardar paneles y carpetas como grupo… | — | — |
| Mostrar u ocultar la barra de grupos | — | — |

¹ macOS usa ⌘⇥ y ⇧⌘⇥ para cambiar de aplicación, así que en la Mac estos dos atajos pueden no llegar a
xdir. Si te pasa, asignales otra tecla desde Configuración ▸ Atajos de teclado o en `config.toml`
(`grupo_siguiente`, `grupo_anterior`).

## Selección

| Acción | Windows y Linux | macOS |
|---|---|---|
| Seleccionar todo | `Ctrl+A` | `⌘A` |
| Invertir selección | `Ctrl+I` | `⌥⌘I` |
| Seleccionar por patrón… | `Ctrl+Más` (también el `+` del teclado numérico) | `⌘+` (también el del teclado numérico) |
| Deseleccionar por patrón… | `Ctrl+Menos` (también el `-` del teclado numérico) | `⌘-` (también el del teclado numérico) |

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
| Carpeta nueva con la selección | `Ctrl+Shift+Alt+N` ² | `⌃⌘N` |
| Enviar a la papelera (Mac: «Trasladar a la Papelera») | `Supr` | `⌘⌫`, `⌦` |
| Eliminar definitivamente | `Shift+Supr` | `⌥⌘⌫`, `⇧⌦` |
| Devolver (desde la Papelera) | — | — ³ |
| Crear acceso directo | — | — |
| Mostrar el original | — | — |
| Comprimir | — | — |
| Extraer aquí | — | — |
| Extraer en una carpeta | — | — |
| Expulsar | — | — |
| Renombrar (con varios seleccionados: Renombrar varios) | `F2` | `F2` |
| Renombrar varios… | — | — |
| Comparar contenido (con dos archivos elegidos) | — | — |
| Propiedades (Mac: «Obtener información») | `Alt+Enter` | `⌘I` |
| Duplicar | `Ctrl+D` | `⌘D` |
| Mostrar operaciones (la ventana de copia) | — | — |

² En los teclados español y latinoamericano `Ctrl+Alt` es `AltGr`, así que es `AltGr+Shift+N`.

³ En la Papelera de la Mac, `⌘⌫` y `⌦` devuelven lo seleccionado a su lugar (como el Finder) en vez de
borrarlo.

## Vistas

| Acción | Windows y Linux | macOS |
|---|---|---|
| Mostrar u ocultar archivos ocultos | `Ctrl+H` | `⇧⌘.` |
| Cambiar entre modo claro y oscuro | — | — |
| Vista: detalles | `Ctrl+Shift+1` | `⌥⌘1` |
| Vista: íconos medianos | `Ctrl+Shift+2` | `⌥⌘2` |
| Vista: íconos grandes | `Ctrl+Shift+3` | `⌥⌘3` |
| Vista: miniaturas | `Ctrl+Shift+4` | `⌥⌘4` |
| Vista: lista | `Ctrl+Shift+5` | `⌥⌘5` |
| Vista: contenido | `Ctrl+Shift+6` | `⌥⌘6` |
| Vista: galería | `Ctrl+Shift+7` | `⌥⌘7` |
| Ordenar por nombre, fecha de modificación, fecha de creación, tipo, extensión o tamaño (repetirlo invierte el orden) | — | — |
| Agrupar por nombre, fecha de modificación, fecha de creación, tipo, tamaño, dimensiones o duración; No agrupar | — | — |
| Usar esta vista en todas las carpetas | — | — |
| Restablecer la vista de esta carpeta | — | — |
| Quitar los filtros | — | — |
| Mostrar u ocultar el árbol de carpetas (en las versiones con árbol) | `Ctrl+Shift+E` | `⇧⌘E` |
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

| Acción | Windows y Linux | macOS |
|---|---|---|
| Colorear el mapa por carpeta o por tipo de archivo (el botón «Colores» de la barra) | `Ctrl+T` | `⌘T` |
| Volver a analizar con permisos (administrador en Windows; en macOS abre el ajuste de Acceso total al disco). Solo si faltaron permisos | `Ctrl+Shift+A` | `⇧⌘A` |
| Buscar por nombre en todo lo analizado (la lupa de la barra) | `Ctrl+F` | `⌘F` |

Y estas teclas, que no se pueden cambiar:

| Tecla | Qué hace |
|---|---|
| Letras | Saltar a la primera fila del nivel que empieza con lo escrito (ver abajo) |
| `F5` | Volver a analizar |
| `Retroceso` (Mac: `⌫`) o clic derecho | Subir a la carpeta superior |
| `Esc` | Cerrar la búsqueda, el menú de discos o, si no hay nada abierto, xtree |

- **Las letras ya no son atajos**: antes la `T` cambiaba los colores y la `A` volvía a analizar con permisos;
  ahora esas acciones son `Ctrl+T` (`⌘T`) y `Ctrl+Shift+A` (`⇧⌘A`), y la `T` y la `A` saltan a la carpeta que
  empieza así, como cualquier otra letra. Se pueden cambiar desde Configuración ▸ Atajos de teclado.
- **Saltar por letra**: con la tabla enfocada, escribí las primeras letras de un nombre y va a la primera
  fila del nivel actual que empieza así (sin distinguir mayúsculas ni acentos). Las letras seguidas dentro
  de un segundo se juntan («te» va a «temp»); repetir la misma letra pasa a la siguiente que empieza igual.
- **Buscar**: `Ctrl+F` (`⌘F`) o la lupa abren una caja que busca en todo lo analizado, no solo en el nivel
  visible (ver [[xtree en Funciones|Funciones#xtree-mapa-de-uso-de-disco]]). `↑` `↓` se mueven por los
  resultados, `Enter` entra en el mapa en esa carpeta y `Esc` cierra la búsqueda (un segundo `Esc` cierra
  xtree).
- `Ctrl+T` y `Ctrl+Shift+A` solo valen dentro de xtree: no chocan con «Pestaña nueva» ni con ningún
  atajo de los paneles. Si le asignás a un comando de xtree una tecla que xtree ya usa, el editor avisa.

Mientras xtree está abierto siguen andando la paleta de comandos y las acciones que no tocan los
paneles; las demás cierran xtree para que se vea el efecto.

## Red

| Acción | Windows y Linux | macOS |
|---|---|---|
| Conectar a un servidor… | `Ctrl+K` | `⌘K` |
| Conectar unidad de red… (solo Windows) | — | (no existe) |
| Desconectar unidad de red… (solo Windows) | — | (no existe) |

## Otros

| Acción | Windows y Linux | macOS |
|---|---|---|
| Paleta de comandos | `Ctrl+Shift+P` | `⇧⌘P` |
| Abrir PowerShell en la carpeta (Mac: «Abrir Terminal en la carpeta») | — | — |
| Abrir CMD en la carpeta (solo Windows) | — | (no existe) |
| Abrir config.toml | — | — |
| Configuración (la pestaña) | `Ctrl+,` | `⌘,` (también menú xdir → Configuración…) |
| Configuración: Atajos de teclado | — | — |
| Mapa de uso de disco (xtree) | — | — |
| Acerca de xdir (versión y reportar un problema) | — | — |
| Novedades de xdir (la pestaña con el CHANGELOG) | — | — |

En la Mac también están los de toda app: `⌘H` oculta xdir y `⌘Q` lo cierra.

## Cambiar un atajo

En **Configuración ▸ Atajos de teclado** (`Ctrl+,` / `⌘,`, o «Configuración: Atajos de teclado» en la
paleta) están todos los comandos, con estos mismos grupos y sus atajos de ahora. El buscador de arriba
encuentra también por atajo («ctrl+k», «⌘K»).

- **✎** graba un atajo nuevo en lugar del elegido: la fila dice «Apretá la combinación…» y la siguiente
  tecla con sus modificadores queda como atajo. **+** graba uno más. **Esc** cancela (Esc solo no se puede
  asignar desde acá), igual que un clic afuera.
- Al pasar el mouse por un atajo aparece su **✕** para quitarlo. **↺** vuelve los de fábrica de ese
  comando (aparece solo si lo cambiaste, junto a «(cambiado)»). **Restablecer todos** vuelve todos a los de
  fábrica (pregunta antes).
- **Choques**: si la combinación ya es de otro comando, la fila lo dice («⌘K ya es de "Conectar a un
  servidor…"») con **Reasignar** (se la saca al otro y se la da a este) o **Cancelar**.
- No se aceptan las teclas que usa la lista sin `Ctrl`, `Alt` ni `Meta` (letras, números, flechas,
  Enter…: «Esa tecla ya la usa la lista») ni las del sistema (`⌘Q`, `⌘H`, `⌘Tab`, `Alt+F4`, `Alt+Tab`…:
  «La usa el sistema»). Un modificador solo sigue esperando.
- Cada cambio se aplica al instante y se guarda en la sección `[atajos]` de `config.toml`, sin tocar lo
  demás del archivo. También se puede editar ese archivo a mano (ver [[Configuración|Configuracion]]).

## Identificadores

Para escribir atajos en `config.toml` a mano: `identificador = "atajo"`.

| Grupo | Identificadores |
|---|---|
| Navegación | `ir_a_carpeta`, `atras`, `adelante`, `subir`, `recargar`, `escribir_ruta`, `filtrar`, `este_equipo`, `favorito`, `barra_favoritos` |
| Pestañas y paneles | `pestana_nueva`, `cerrar_pestana`, `reabrir_pestana`, `pestana_siguiente`, `pestana_anterior`, `grupo_siguiente`, `grupo_anterior`, `panel_siguiente`, `panel_anterior`, `panel_1` … `panel_4`, `layout_1`, `layout_2_lado_a_lado`, `layout_2_apilados`, `layout_3`, `layout_4`, `maximizar_panel`, `guardar_grupo`, `barra_grupos` |
| Selección | `seleccionar_todo`, `invertir_seleccion`, `seleccionar_patron`, `deseleccionar_patron` |
| Archivos | `copiar`, `cortar`, `pegar`, `copiar_rutas`, `deshacer`, `carpeta_nueva`, `archivo_texto_nuevo`, `carpeta_con_seleccion`, `papelera`, `eliminar`, `devolver`, `crear_acceso_directo`, `mostrar_original`, `comprimir`, `extraer_aqui`, `extraer_en`, `expulsar`, `renombrar`, `renombrar_varios`, `comparar_contenido`, `propiedades`, `duplicar`, `mostrar_operaciones` |
| Vistas | `mostrar_ocultos`, `modo_oscuro`, `vista_detalles`, `vista_iconos`, `vista_iconos_grandes`, `vista_miniaturas`, `vista_lista`, `vista_contenido`, `vista_galeria`, `ordenar_nombre`, `ordenar_modificado`, `ordenar_creado`, `ordenar_tipo`, `ordenar_extension`, `ordenar_tamano`, `agrupar_nombre`, `agrupar_modificado`, `agrupar_creado`, `agrupar_tipo`, `agrupar_tamano`, `agrupar_dimensiones`, `agrupar_duracion`, `no_agrupar`, `vista_en_todas`, `restablecer_vista`, `quitar_filtros`, `arbol` |
| Vista previa y vista rápida | `vista_previa`, `vista_rapida` |
| Red | `conectar_servidor`, `conectar_unidad_red`, `desconectar_unidad_red` |
| xtree | `xtree_colores`, `xtree_permisos` |
| Otros | `paleta`, `powershell`, `cmd`, `abrir_configuracion`, `configuracion`, `configuracion_atajos`, `xtree`, `acerca_de`, `novedades` |

## Teclas fijas

Estas no están en `config.toml` ni en la configuración, y no se pueden cambiar.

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
  de filtros, Conectar a un servidor, Renombrar varios) o termina la búsqueda del panel.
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
- Doble clic en un archivo comprimido: entra como a una carpeta; con `Alt` (Mac: `⌥`) lo abre con el
  programa del sistema.
- Doble clic en la tira de pestañas: maximizar o restaurar el panel. Doble clic en un divisor: lo vuelve
  al medio. Doble clic en el borde de una columna: la ajusta al contenido.
- Arrastrar archivos: en Windows como en el Explorador (en la misma unidad mueve y a otra copia; `Ctrl`
  copia y `Shift` mueve); en la Mac como en el Finder (`⌥` copia, `⌘` mueve).

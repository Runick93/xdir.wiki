# Configuración

xdir se ajusta en tres lugares: la **rueda dentada** de la barra de estado, para lo de todos los días;
la **pestaña Configuración**, con todo lo que se puede cambiar (atajos incluidos) y un buscador; y el
archivo **`config.toml`**, para escribir atajos, colores por tipo de archivo y opciones a mano. Lo que se
cambia en uno se ve en los otros al instante.

## Dónde se guarda

| Sistema | Carpeta de configuración |
|---|---|
| Windows (instalado) | `%APPDATA%\xdir` |
| Windows portable | la carpeta del `.exe` |
| macOS | `~/Library/Application Support/xdir` |
| Linux | `$XDG_CONFIG_HOME/xdir` (si no está, `~/.config/xdir`) |

**Modo portable**: si junto al ejecutable hay un archivo llamado `xdir.portable` (puede estar vacío), xdir
guarda todo en esa carpeta en vez de la del usuario. El `.zip` portable de Windows ya lo trae. En
Windows y Linux también se prende y se apaga desde Configuración ▸ Avanzado (ver más abajo); el cambio
se aplica **al volver a abrir xdir**.

## La rueda dentada

El botón con la rueda dentada de la barra de estado abre un panel con:

- **Color de acento**: doce colores (Azul, Celeste, Turquesa, Verde, Lima, Amarillo, Naranja, Rojo, Rosa,
  Violeta, Índigo y Gris), «Color de Windows» (el acento del sistema) o «Personalizado…» para elegir
  cualquiera.
- **Switches**:

| Switch | Qué hace | De fábrica |
|---|---|---|
| Modo oscuro | Tema oscuro o claro. Hasta que lo tocás, sigue al sistema | según el sistema |
| Colores por tipo | Pinta el nombre según el tipo de archivo (ver [Colores por tipo de archivo](#colores-por-tipo-de-archivo)) | apagado |
| Mostrar extensiones | Apagado, los archivos se ven sin la extensión (el renombrado edita el nombre completo) | prendido |
| Casillas de selección | Una casilla por elemento para sumarlo o quitarlo de la selección | apagado |
| El árbol sigue al panel | El árbol despliega y muestra la carpeta del panel activo (en las versiones con árbol) | prendido |
| Mostrar archivos ocultos | Lo mismo que `Ctrl+H` / `⇧⌘.`, en todas las pestañas | apagado |
| Barra de grupos | Los grupos como pestañas arriba de los paneles | apagado |
| Árbol de carpetas | La columna izquierda (en las versiones con árbol) | prendido |

- **Acerca de xdir**: la versión, las actualizaciones y el enlace para reportar un problema.
- **Más opciones…**: cierra la rueda y abre la [pestaña Configuración](#la-pestaña-configuración).

Todo esto se guarda en la sesión y se mantiene al volver a abrir xdir.

## La pestaña Configuración

Se abre con `Ctrl+,` (`⌘,`, también menú xdir → Configuración… en la Mac), con «Más opciones…» de la rueda
dentada o con «Configuración» en la paleta («Configuración: Atajos de teclado» va directo a los atajos).
Es una pestaña más: se cierra con `Ctrl+W` (`⌘W`), se arrastra a otro panel y queda en la sesión. Hay una
sola: abrirla de nuevo la enfoca.

Arriba está **«Buscar en la configuración»**: muestra lo que coincide de todas las secciones (sin importar
mayúsculas ni tildes), y en Atajos también busca por nombre de comando y por atajo. A la izquierda, las
secciones:

| Sección | Qué tiene | Dónde se guarda |
|---|---|---|
| Apariencia | Tema (Claro / Oscuro / Sistema), color de acento, animaciones (Sistema / Sí / No) | Tema y acento en `sesion.toml`; animaciones en `config.toml` |
| Lista y vistas | Mostrar extensiones, archivos ocultos, casillas de selección, barra de grupos, colores por tipo (con las reglas activas, solo para ver, y «Editar en config.toml»), vista por defecto, «Usar la vista de la carpeta en todas» y «Restablecer las vistas…» | `sesion.toml`; la vista por defecto en `carpetas.toml` |
| Árbol | Mostrar el árbol, fijo al lado de los paneles, el árbol sigue al panel, y «Volver a lo de config.toml» (`arbol_sigue_panel`) | `sesion.toml` |
| Vista previa | Mostrar la vista previa y su ancho (240 a 640) | `sesion.toml` |
| Atajos de teclado | Todos los comandos por grupo, para grabar, quitar, reasignar o restablecer atajos (ver [[Atajos de teclado\|Atajos-de-teclado]]) | `config.toml` `[atajos]` |
| Red | Favoritos (nombre, dirección, orden), recientes, lo conectado ahora con ⏏, y dónde guarda el sistema las contraseñas | `red.toml` |
| xtree | Colorear el mapa por tipo al abrir; disco que se analiza al abrir; las teclas de xtree (solo para ver) | `config.toml` `[opciones]` |
| Avanzado | Terminal por defecto (`config.toml` `terminal`), «Abrir config.toml», la carpeta de configuración con «Mostrar en el Finder / el Explorador», qué guarda cada archivo, y el modo portable | — |

No hay botón «Guardar»: cada cambio se aplica al instante y se guarda solo. Si no se pudo escribir
`config.toml`, la pestaña lo avisa.

**Modo portable** (Avanzado): dice dónde se guardan los archivos. En Windows y Linux, «Activar el modo
portable» copia los archivos de configuración junto a xdir y crea `xdir.portable` (pregunta antes);
«Desactivar» lo borra (los archivos quedan). Los dos **se aplican al volver a abrir xdir**. En macOS solo
se informa: el ejecutable está dentro de la app firmada.

## config.toml

Se abre con «Abrir config.toml» de la paleta o desde Configuración ▸ Avanzado. La primera vez xdir lo crea
con una plantilla comentada que trae todos los atajos de fábrica de tu sistema.

Después xdir **solo cambia las líneas de lo que tocás en la pestaña Configuración**; comentarios, orden,
líneas con error y claves que no conoce quedan como estaban. Lo que escribe la pestaña:

- `[atajos]`: la línea del comando que cambiaste, con la lista completa de sus atajos (`id = ""` si le
  quitaste todos); al reasignar, también la del comando que perdió la tecla. Restablecer un comando borra
  su línea, y «Restablecer todos» borra todas las líneas activas de `[atajos]` (los comentarios quedan).
- `[opciones]`: `animaciones`, `xtree_por_tipo`, `xtree_abrir`, `xtree_analizar_al_abrir`, `xtree_historial` y `terminal`. Volver al valor de fábrica borra la línea.
- Si un ejemplo comentado de la plantilla (`# clave = …`) está en la sección, la línea nueva va justo
  debajo; si no, al final de la sección.

Los cambios se aplican **al guardar el archivo y volver a la ventana de xdir**, sin reiniciar. Si algo
está mal escrito, la barra de estado avisa en qué línea; lo que está bien se aplica igual.

El archivo tiene tres secciones: `[atajos]`, `[colores]` y `[opciones]`. Las líneas que empiezan con `#`
son comentarios.

### [atajos]

Cada línea es `identificador = "atajo"`. Los identificadores son los de la columna de la izquierda de la
plantilla (y de [[Atajos de teclado|Atajos-de-teclado]]).

```toml
[atajos]
pestana_nueva = "Ctrl+N"                # un atajo
recargar = ["F5", "Ctrl+R"]             # varios
carpeta_nueva = ""                      # sin atajo
xtree = "Ctrl+Shift+X"                  # una acción que no traía atajo
```

- **Modificadores**: `Ctrl`, `Shift` (o `Mayús`) y `Alt`. En la Mac, `Ctrl` es **⌘** y `Alt` es **⌥**
  (`"Ctrl+Alt+P"` es ⌥⌘P).
- **Teclas**: letras, números, `F1` … `F24`, `Tab`, `Enter`, `Supr`, `Insert`, `Retroceso`, `Esc`,
  `Espacio`, `Izquierda`, `Derecha`, `Arriba`, `Abajo`, `Inicio`, `Fin`, `RePag`, `AvPag`, `Punto`,
  `Coma`, `[`, `]`, `Más`, `Menos`, `MásNum` y `MenosNum` (los del teclado numérico), `NavegadorAtras` y
  `NavegadorAdelante` (los botones laterales del mouse). También se aceptan en inglés (`Delete`,
  `Backspace`, `Space`, `Left`, `PageUp`…). No distingue mayúsculas.
- `Meta` (o `Win`, `Super`) es la tecla Control (⌃) en la Mac y la tecla Windows / Super en Windows y
  Linux: `"Meta+Ctrl+N"` es ⌃⌘N.
- Escribir un atajo **reemplaza** los de fábrica de esa acción.
- Si la tecla ya la usaba otra acción, **pasa a la nueva** (la otra se queda sin esa tecla).
- Si un atajo está mal escrito, la acción conserva los que tenía.

### [colores]

Color del nombre según el tipo de archivo: `patrón = "#RRGGBB"`. Solo se ve con el switch **Colores por
tipo** de la rueda dentada prendido.

```toml
[colores]
"*.pdf" = "#E5534B"
"*.jpg;*.jpeg;*.png" = "#57AB5A"
"informe*" = "#4F8CE8"
"@oculto" = "#768390"
```

- Patrones con `*` (cualquier cosa) y `?` (un carácter); varios separados por `;`. Sin comodines, el nombre
  tiene que ser exacto. No distingue mayúsculas.
- Con `@` se elige por atributo: `@carpeta`, `@oculto`, `@sistema`, `@solo_lectura`, `@comprimido`,
  `@cifrado`.
- **Gana la primera regla que coincide**, y las tuyas van antes que las de fábrica.

### Colores por tipo de archivo

Los de fábrica, que se usan cuando ninguna regla tuya coincide:

| Tipos | Color |
|---|---|
| PDF | `#E5534B` |
| Imágenes (jpg, jpeg, png, gif, bmp, webp, svg, ico, heic) | `#57AB5A` |
| Comprimidos (zip, 7z, rar, tar, gz, iso) | `#C69026` |
| Ejecutables y scripts (exe, msi, bat, cmd, ps1, com) | `#B083F0` |
| Audio y video (mp3, wav, flac, ogg, m4a, mp4, mkv, avi, mov) | `#39C5CF` |
| Documentos de texto (doc, docx, odt, rtf) | `#4F8CE8` |
| Planillas (xls, xlsx, csv, ods) | `#3FA45F` |
| Presentaciones (ppt, pptx, odp) | `#E8833A` |
| Código (rs, py, js, ts, c, cpp, h, cs, java, go, json, toml, html, css) | `#8FB4E8` |
| Archivos ocultos (`@oculto`) | `#768390` |

### [opciones]

| Opción | Tipo | De fábrica | Qué hace |
|---|---|---|---|
| `animaciones` | `true` o `false` | sin poner: sigue al sistema | Animaciones sutiles (scroll suave y transición al cambiar de layout). Sin la opción, xdir sigue a Windows (Accesibilidad → Efectos visuales → Mostrar animaciones) o a macOS («Reducir movimiento» las apaga). `true` o `false` lo fuerza |
| `arbol_sigue_panel` | `true` o `false` | `true` | El árbol de carpetas despliega y muestra la carpeta del panel activo. Si alguna vez tocaste el switch «El árbol sigue al panel» (rueda dentada o Configuración ▸ Árbol), manda el switch hasta que elijas «Volver a lo de config.toml» |
| `xtree_por_tipo` | `true` o `false` | `false` | xtree arranca coloreando el mapa por tipo de archivo (lo mismo que el botón «Colores» o `Ctrl+T` / `⌘T` dentro de xtree) |
| `xtree_abrir` | `"sistema"`, `"panel"` o `"ultimo"` | `"panel"` | Qué analiza xtree al abrirse: el disco del sistema, la carpeta del panel activo o lo último que analizó |
| `xtree_analizar_al_abrir` | `true` o `false` | `false` | xtree analiza apenas se abre (apagado: espera a que toques Analizar o `F5`) |
| `xtree_historial` | `true` o `false` | `true` | Guardar el historial de tamaños de xtree (carpeta `xtree-historial`) |
| `terminal` | clave entre comillas | sin poner: la primera | La terminal que abre «Abrir la terminal en la carpeta». Windows: `"powershell"`, `"cmd"`, `"wt"`, `"git_bash"`; macOS: `"terminal"`, `"iterm"`, `"ghostty"`, `"warp"`, `"wezterm"`, `"alacritty"`, `"kitty"`, `"hyper"`, `"tabby"`; Linux: `"sistema"`, `"gnome_terminal"`, `"konsole"`, `"xfce4_terminal"`, `"kitty"`, `"alacritty"`, `"wezterm"`, `"xterm"`; o `"propia"`. Si no está instalada, se usa la primera |
| `terminal_propia` | texto entre comillas | sin poner | Una terminal que no se detecta sola: el programa (en macOS también una app, como `"Hyper"` o `"/Applications/Hyper.app"`). Se abre con la carpeta como carpeta de trabajo y va al final del menú de terminales |

```toml
[opciones]
animaciones = false
arbol_sigue_panel = false
xtree_por_tipo = true
xtree_abrir = "ultimo"
terminal = "iterm"
```

## Otros archivos

En la misma carpeta de configuración xdir guarda estos archivos. Se pueden borrar para volver a empezar
(con xdir cerrado); los que dicen «a mano» están pensados para editarse.

| Archivo | Qué guarda |
|---|---|
| `config.toml` | Atajos, colores y opciones (esta página). Lo escribís vos o la pestaña Configuración (solo las líneas que cambiás) |
| `sesion.toml` | Lo de la última vez: tamaño y posición de la ventana, layout y divisores, panel activo, las pestañas de cada panel, los switches de la rueda dentada, el color de acento y el modo, el árbol (visible, fijo, Acceso rápido plegado), la columna de vista previa (prendida y ancho), las secciones abiertas del panel de información (incluida la Suma de verificación, en `informacion_suma`) y el grupo activo. Se reescribe al cerrar |
| `carpetas.toml` | La vista de cada carpeta (vista, orden, agrupación y grupos plegados, columnas con anchos y filtros) y la vista por defecto. Recuerda hasta 2000 carpetas; cuando se pasa, olvida las usadas hace más tiempo |
| `favoritos.txt` | Los favoritos, una línea `nombre = ruta` por favorito; las carpetas de favoritos terminan en `:` y su contenido va con dos espacios. Se puede editar a mano: xdir lo relee al volver a la ventana |
| `grupos.toml` | Los grupos guardados (layout, divisores y pestañas de cada panel). Se puede editar a mano |
| `red.toml` | Favoritos (`[[favorito]]` con `nombre` y `direccion`) y recientes (`[[reciente]]` con `direccion` y `fecha`, hasta 10) de Conectar a un servidor. Lo escribe xdir y se puede editar a mano. **Nunca guarda contraseñas**: si una dirección trae `usuario:clave@`, se guarda sin la clave; las contraseñas las guarda el sistema (Llavero en macOS, Administrador de credenciales en Windows, el llavero del escritorio en Linux). Las unidades de red de Windows no van acá: las recuerda Windows |
| `historial.txt` | Las carpetas visitadas para el salto rápido (`Ctrl+P` / `⌘P`), con cuántas veces y cuándo |
| `rutas.txt` (macOS y Linux) | Las rutas escritas en la barra de dirección. En Windows se usan las del Explorador |

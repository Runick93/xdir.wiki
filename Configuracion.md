# Configuración

xdir se ajusta en dos lugares: la **rueda dentada** de la barra de estado, para lo de todos los días, y
el archivo **`config.toml`**, para atajos, colores por tipo de archivo y algunas opciones.

## Dónde se guarda

| Sistema | Carpeta de configuración |
|---|---|
| Windows (instalado) | `%APPDATA%\xdir` |
| Windows portable | la carpeta del `.exe` |
| macOS | `~/Library/Application Support/xdir` |

**Modo portable**: si junto al ejecutable hay un archivo llamado `xdir.portable` (puede estar vacío), xdir
guarda todo en esa carpeta en vez de la del usuario. El `.zip` portable de Windows ya lo trae.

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

Todo esto se guarda en la sesión y se mantiene al volver a abrir xdir.

## config.toml

Se abre con el comando «Abrir la configuración (config.toml)» de la paleta (en la Mac también con `⌘,`).
La primera vez xdir lo crea con una plantilla comentada que trae todos los atajos de fábrica de tu
sistema. Después xdir **nunca lo reescribe**: solo lo lee.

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
| `arbol_sigue_panel` | `true` o `false` | `true` | El árbol de carpetas despliega y muestra la carpeta del panel activo. Si alguna vez tocaste el switch «El árbol sigue al panel» de la rueda dentada, manda el switch |

```toml
[opciones]
animaciones = false
arbol_sigue_panel = false
```

## Otros archivos

En la misma carpeta de configuración xdir guarda estos archivos. Se pueden borrar para volver a empezar
(con xdir cerrado); los que dicen «a mano» están pensados para editarse.

| Archivo | Qué guarda |
|---|---|
| `config.toml` | Atajos, colores y opciones (esta página). Lo escribís vos |
| `sesion.toml` | Lo de la última vez: tamaño y posición de la ventana, layout y divisores, panel activo, las pestañas de cada panel, los switches de la rueda dentada, el color de acento y el modo, el árbol (visible, fijo, Acceso rápido plegado), la columna de vista previa (prendida y ancho) y el grupo activo. Se reescribe al cerrar |
| `carpetas.toml` | La vista de cada carpeta (vista, orden, agrupación y grupos plegados, columnas con anchos y filtros) y la vista por defecto. Recuerda hasta 2000 carpetas; cuando se pasa, olvida las usadas hace más tiempo |
| `favoritos.txt` | Los favoritos, una línea `nombre = ruta` por favorito; las carpetas de favoritos terminan en `:` y su contenido va con dos espacios. Se puede editar a mano: xdir lo relee al volver a la ventana |
| `grupos.toml` | Los grupos guardados (layout, divisores y pestañas de cada panel). Se puede editar a mano |
| `historial.txt` | Las carpetas visitadas para el salto rápido (`Ctrl+P` / `⌘P`), con cuántas veces y cuándo |
| `rutas.txt` (solo macOS) | Las rutas escritas en la barra de dirección. En Windows se usan las del Explorador |

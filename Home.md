# xdir

**Tu espacio. Tus reglas.**

xdir es un explorador de archivos multipanel: hasta cuatro paneles, cada uno con sus pestañas,
favoritos y grupos para volver a tu espacio de trabajo con un clic, salto rápido y paleta de comandos,
varias vistas con miniaturas reales, vista previa, vista rápida, xtree (un mapa de uso de disco),
una ventana de copia propia con cola y pausa, zips que se recorren como carpetas y conexión a servidores
de red.
Es nativo y liviano: está hecho en Rust, sin .NET ni Electron.

## Plataformas

- **Windows 10 y 11**: un solo `.exe`, con el menú contextual del Explorador.
- **macOS 12 o superior**: app universal (Apple Silicon e Intel), con Papelera, Abrir con, Obtener
  información y QuickLook.
- **Linux**: por ahora sin interfaz. El núcleo y los servicios del sistema ya están, pero la ventana
  todavía no está hecha.

## Instalación

Bajá la última versión desde [Releases](https://github.com/Runick93/xdir/releases/latest).

**Windows**

- **Instalador** (`xdir-<versión>-setup.exe`): se instala en Program Files, con accesos directos.
- **Portable** (`xdir-<versión>-portable.zip`): descomprimí y listo; la configuración queda junto al `.exe`.

**macOS**

- **Imagen de disco** (`xdir-<versión>-macos.dmg`): abrila y arrastrá xdir a Aplicaciones.
- Si la versión no está notarizada, la primera vez abrila con clic derecho → Abrir.

xdir avisa cuando hay una versión nueva y se actualiza desde «Acerca de xdir» (en la rueda dentada).

## Páginas

- [[Atajos de teclado|Atajos-de-teclado]]: todos los atajos, en Windows y en macOS.
- [[Funciones]]: todo lo que se puede hacer y cómo llegar a cada cosa.
- [[Configuración|Configuracion]]: la pestaña Configuración, la rueda dentada, `config.toml` y los archivos que guarda xdir.

¿Algo falla o te falta algo? Abrí un [issue](https://github.com/Runick93/xdir/issues/new/choose).

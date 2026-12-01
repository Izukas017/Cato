# Cato

App de notch. Windows en WPF .NET 10 (raíz), Linux en Avalonia (`linux/Cato.Linux`).
Comparten `Logic.cs`, `Store.cs`, `Activity.cs` y `Antigravity.cs`.

Responde en español, con acentos.

## Se trabaja solo en la nube

Todo vive en GitHub. No hay PC local: compilar y publicar lo hace GitHub Actions (`.github/workflows/build.yml`).

- Cada push a `main` y cada PR compila instalador de Windows, tar.gz y Flatpak (quedan como artefactos de la ejecución).
- Publicar: subir la versión y empujar la etiqueta `vX.Y.Z`; el workflow crea la release con los SHA-256.
- En un contenedor Linux solo compila el port: `dotnet build linux/Cato.Linux/Cato.Linux.csproj`. La app de Windows (WPF) se comprueba en Actions.
- Versión en: `Cato.csproj`, `installer/Cato.iss`, csproj de Linux, `linux/Cato.Linux/NotchWindow.Pages.cs`, `MainWindow.Music.cs`, `.yml` y `metainfo.xml` de Flatpak, `make-tarball.sh`, `README.md`.

## Depuración

Opciones del exe Debug: `--show=N` (0 Home ... 8 Claude, 9 Antigravity, `game`), `--widgets=a,b`, `--editwidgets`, `--limits=23,91`. Solo Linux Debug: `--snap=archivo.png`.

## Sin verificar (necesita un escritorio real)

- Windows: clics dentro de Home, barra de volumen, escribir en la nota.
- Linux: clics, volumen, nota, foto y modo juego transparente (WSLg no mostraba la ventana).
- Antigravity no deja leer sus límites.

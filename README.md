# Csar-17

Desarrollo utilidades ligeras y portables para Windows en Rust, además de proyectos backend, web y herramientas de línea de comandos.

## Suite de utilidades portables en Rust (Windows)

Herramientas minimalistas, portables y **sin publicidad ni telemetría**, enfocadas en bajo tamaño y consumo mínimo en reposo.

| Herramienta | Release | Renderizado | Tamaño `.exe` | RAM en reposo | CPU en reposo | Descripción |
| :--- | :---: | :--- | ---: | ---: | ---: | :--- |
| [**fastview**](https://github.com/Csar-17/fastview) | ![fastview release](https://img.shields.io/github/v/release/Csar-17/fastview?style=flat-square&color=2aa198) | `eframe` (`glow`) | 8,99 MiB | 121,34 MiB | 0 ms (~3 s) | Visor de imágenes ligero con animaciones, ordenamiento y zoom/edición básica (`--edit`). |
| [**fastshot**](https://github.com/Csar-17/fastshot) | ![fastshot release](https://img.shields.io/github/v/release/Csar-17/fastshot?style=flat-square&color=2aa198) | Win32 GDI nativo | ~0,98 MiB | 15,29 MiB | 0 ms (3 s) | Capturas nativas con *Pin to screen*, limpieza temporal e integración con `fastview --edit`. |
| [**cleanboot**](https://github.com/Csar-17/cleanboot) | ![cleanboot release](https://img.shields.io/github/v/release/Csar-17/cleanboot?style=flat-square&color=2aa198) | `eframe` (`glow`) | 8,04 MiB | 85,71 MiB | 0 ms (3 s) | Gestor reversible de inicio, tareas programadas y servicios con respaldos automáticos y asistente de sugerencias. |
| [**linkpull**](https://github.com/Csar-17/linkpull) | ![linkpull release](https://img.shields.io/github/v/release/Csar-17/linkpull?style=flat-square&color=2aa198) | `eframe` (`glow`) | 7,98 MiB | 104,23 MiB | 0 ms (~3 s) | Descargador visual de vídeo y audio apoyado en `yt-dlp` y `ffmpeg` externos, cola y presets. |
| [**logpeek**](https://github.com/Csar-17/logpeek) | ![logpeek release](https://img.shields.io/github/v/release/Csar-17/logpeek?style=flat-square&color=64748b) | `eframe` (`wgpu`) | 13,82 MiB | 170,55 MiB* | 0 ms (~2,7 s) | Visor de archivos de log pesados *(en pausa en `v0.1.0`)*. |

*\*Valores de referencia en Windows 11; pueden variar según equipo y versión. En `logpeek` incluye un archivo de log de 256 MiB cargado.*

> **Notas de uso:** los ejecutables de *Releases* no llevan firma digital comercial, por lo que Windows SmartScreen puede mostrar una advertencia la primera vez (*Más información → Ejecutar de todas formas*). `linkpull` no incrusta ni descarga automáticamente `yt-dlp.exe` ni `ffmpeg.exe`; puedes instalarlos con `winget install yt-dlp.yt-dlp` (suele incluir `ffmpeg`) o colocarlos junto a `linkpull.exe`.

## Tecnologías

`Rust (eframe/glow, Win32)` · `Go` · `TypeScript` · `Python` · `SQL` · `Docker` · `GitHub Actions`

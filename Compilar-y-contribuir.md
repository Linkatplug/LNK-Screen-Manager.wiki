# Compilar y contribuir

## Compilar
Sin Visual Studio, sin SDK, sin NuGet: el proyecto se compila con el compilador de C# que trae Windows (.NET Framework 4).

```
git clone https://git.linkatplug.be/linkatplug/LNK-Screen-Manager.git
cd LNK-Screen-Manager
build.bat
```
`build.bat` compila una primera vez, genera el icono y el logo en `assets\` y luego produce `LNK Screen Manager.exe` con el icono integrado.

> El compilador es C# 5: no uses sintaxis más reciente (interpolación `$"..."`, `?.`, miembros `=>`, `nameof`, etc.).

## Estructura del proyecto
| Archivo | Función |
|---|---|
| `src\Core.cs` | API de pantalla de Windows (CCD): lista de pantallas, encendido, HDR, disposición guardada, perfiles, nombres, carpeta de datos |
| `src\Games.cs` | Detección de juegos (Steam, Epic, Windows), consulta a PCGamingWiki, vigilancia del HDR automático, «Jugar en HDR» |
| `src\App.cs` | Icono junto al reloj, acciones, ajustes, inicio, línea de comandos, punto de entrada |
| `src\Pages.cs` | Ventana principal, menú lateral, páginas Pantallas / Juegos / Ajustes |
| `src\Ui.cs` | Tema (oscuro / claro), animaciones, logo, controles, menús, diálogos |
| `src\Lang.cs` | Traducciones |

## Añadir o corregir un idioma
Todos los textos están en `src\Lang.cs`. El texto francés es la clave; cada línea contiene las versiones en inglés, alemán, español, italiano y portugués:
```csharp
{ "Écrans", R("Screens", "Bildschirme", "Pantallas", "Schermi", "Telas") },
```
Para añadir un idioma: añade su código y nombre arriba (`Codes`, `Native`), una columna a `R(...)` y rellénala.

## Principios
- **0 % de CPU en reposo**: ni temporizadores ni consultas mientras no pasa nada (el temporizador de animación solo funciona durante un movimiento).
- **La ventana solo existe mientras está abierta**; al cerrarla se destruye y la memoria se devuelve a Windows.
- **Sin dependencias**, un único exe pequeño.

## Informar de un error
Abre una incidencia en el repositorio con tu versión de Windows, tus monitores (modelo, con HDR o no) y lo que esperabas.

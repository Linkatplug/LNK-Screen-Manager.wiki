# Primeros pasos

## Requisitos
- Windows 10 o Windows 11 (64 o 32 bits).
- Nada que instalar: la app usa .NET Framework 4, incluido en Windows.
- No necesita permisos de administrador.

## Instalación
1. Descarga `LNK-Screen-Manager-x.y.zip` en **Releases** del repositorio.
2. Descomprímelo donde quieras (p. ej. `Documentos\Herramientas`).
3. Ejecuta `LNK Screen Manager.exe`.

### «Windows protegió su PC» (SmartScreen)
El exe no está firmado (los certificados de firma son de pago y este proyecto es gratuito). En el primer inicio, Windows puede mostrar este aviso:
haz clic en **Más información** y luego en **Ejecutar de todas formas**. Solo ocurre una vez por archivo.

Para comprobar que el archivo es auténtico, compara su hash SHA-256 con el indicado en la publicación:
```powershell
Get-FileHash "LNK Screen Manager.exe"
```
También puedes [compilarlo tú mismo](Compilar-y-contribuir).

## Primer inicio
- La ventana se abre en la página **Pantallas**, con todos tus monitores detectados.
- El idioma y el tema siguen a Windows automáticamente (se cambian en [Ajustes](Ajustes)).
- Al cerrar la ventana (X), la app queda como **icono junto al reloj**. Clic derecho: perfiles, pantallas y HDR; clic izquierdo: volver a abrir la ventana.

## Iniciar con Windows
[Ajustes](Ajustes) → *Iniciar con Windows*: la app se inicia discretamente junto al reloj, lista para tus perfiles y el HDR automático.

## Desinstalar
1. Clic derecho en el icono junto al reloj → **Salir**.
2. Si está activo, desactiva antes *Iniciar con Windows* (o quita «LNK Screen Manager» en Administrador de tareas → Aplicaciones de arranque).
3. Borra el exe, y, para eliminar tus perfiles y ajustes, la carpeta de datos (`%APPDATA%\LNK Screen Manager`, o la elegida en Ajustes) y la clave de registro `HKCU\Software\LNK Screen Manager` si existe.

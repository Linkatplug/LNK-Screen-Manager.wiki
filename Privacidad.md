# Privacidad

## Qué se guarda y dónde
Todo se queda en tu PC. Por defecto, la carpeta de datos es `%APPDATA%\LNK Screen Manager` (es decir `C:\Users\<tú>\AppData\Roaming\LNK Screen Manager`):

| Archivo | Contenido |
|---|---|
| `settings.ini` | Ajustes de la app |
| `profiles.txt` | Tus perfiles (pantallas encendidas, pantallas con HDR) |
| `names.txt` | Nombres propios de las pantallas |
| `layout.txt` | Posición, resolución y frecuencia guardadas de cada pantalla |
| `games.txt` | Tus elecciones por juego y la información HDR en caché |
| `hdr-auto.log` | Registro del HDR automático: juegos detectados, HDR activado / desactivado, búsqueda de información HDR |
| `hdr-sessions.txt` | Juegos en curso (temporal, para desactivar el HDR incluso tras un reinicio) |

### Cambiar la ubicación
*Ajustes → Acciones → Carpeta de datos → Gestionar*:
- **Abrir la carpeta** abre la carpeta de datos actual.
- **Cambiar ubicación…** mueve todos los archivos a la carpeta elegida (se crea dentro una subcarpeta `LNK Screen Manager`, salvo si la carpeta ya se llama así). Los archivos se copian, se verifican y luego se eliminan de la carpeta anterior.
- **Volver a la ubicación predeterminada** los devuelve a `%APPDATA%\LNK Screen Manager`.

Si la carpeta elegida no está disponible (unidad desconectada), la app usa mientras tanto la ubicación predeterminada.

### Registro
La app solo escribe dos valores en el registro, ambos en tu cuenta de usuario (`HKCU`):
- `HKCU\Software\LNK Screen Manager` → `DataFolder`: la carpeta de datos elegida, solo si la cambiaste;
- la entrada de inicio de Windows `HKCU\...\Run`, solo si *Iniciar con Windows* está activado.

## Red
La app solo hace **un tipo** de petición de red, y solo si *Información HDR en línea* está activado (Ajustes → HDR de juegos):
- para cada juego aún no consultado, envía a `pcgamingwiki.com` el **ID público de Steam** (juegos de Steam) o su **título** (otras tiendas), y lee el campo «HDR» de su página;
- cada juego se consulta **una sola vez**, y el resultado se guarda en `games.txt`.

Sin cuenta, sin estadísticas, sin telemetría, sin comprobación de actualizaciones. Desactiva *Información HDR en línea* y la app nunca se conecta a Internet.

## Juegos
La app lee qué programas están instalados (datos de las tiendas: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; lista de juegos conocidos de Windows) y qué ventana está en primer plano, solo para cambiar el HDR. Nunca lee la memoria de los juegos ni inyecta nada en ellos.

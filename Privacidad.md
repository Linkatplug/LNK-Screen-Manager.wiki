# Privacidad

## Qué se guarda y dónde
Todo se queda en tu PC, en `%APPDATA%\LNK Screen Manager`:

| Archivo | Contenido |
|---|---|
| `profiles.txt` | Tus perfiles (pantallas encendidas, pantallas con HDR) |
| `names.txt` | Nombres propios de las pantallas |
| `layout.txt` | Posición, resolución y frecuencia guardadas de cada pantalla |
| `games.txt` | Tus elecciones por juego y la información HDR en caché |
| `settings.ini` | Ajustes de la app |

Lo único más que se escribe es la entrada de inicio de Windows (`HKCU\...\Run`), y solo si *Iniciar con Windows* está activado.

## Red
La app solo hace **un tipo** de petición de red, y solo si *Información HDR en línea* está activado (Ajustes → HDR de juegos):
- para cada juego aún no consultado, envía a `pcgamingwiki.com` el **ID público de Steam** (juegos de Steam) o su **título** (otras tiendas), y lee el campo «HDR» de su página;
- cada juego se consulta **una sola vez**, y el resultado se guarda en `games.txt`.

Sin cuenta, sin estadísticas, sin telemetría, sin comprobación de actualizaciones. Desactiva *Información HDR en línea* y la app nunca se conecta a Internet.

## Juegos
La app lee qué programas están instalados (datos de las tiendas: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; lista de juegos conocidos de Windows) y qué ventana está en primer plano, solo para cambiar el HDR. Nunca lee la memoria de los juegos ni inyecta nada en ellos.

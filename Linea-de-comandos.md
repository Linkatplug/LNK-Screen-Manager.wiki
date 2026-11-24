# Línea de comandos

Todas las opciones funcionan desde un acceso directo, un script, un botón de Stream Deck, una tarea programada, etc.

| Comando | Efecto |
|---|---|
| `"LNK Screen Manager.exe"` | Abre la ventana (o trae al frente la que ya está abierta). |
| `"LNK Screen Manager.exe" --tray` | Se inicia minimizada junto al reloj (lo usa *Iniciar con Windows*). |
| `"LNK Screen Manager.exe" --profile "Juego"` | Aplica un perfil sin abrir la ventana. |
| `"LNK Screen Manager.exe" --play "steam:1091500"` | Activa el HDR, inicia el juego y desactiva el HDR al cerrarlo. |
| `"LNK Screen Manager.exe" --all-on` | Vuelve a encender todas las pantallas. |
| `"LNK Screen Manager.exe" --list > pantallas.txt` | Escribe las pantallas y su estado en un archivo (para scripts). |

## Notas
- Los nombres de perfil no distinguen mayúsculas y minúsculas.
- Las claves de juego para `--play` tienen la forma `steam:<appid>`, `epic:<AppName>` o `exe:<ruta>`. Lo más fácil: clic derecho en un juego → **acceso directo «Jugar en HDR»**, y mira el destino del acceso directo.
- Si la app ya está junto al reloj, se actualiza tras un comando.
- Si una pantalla queda en mal estado: **Win + P → Extender** vuelve a encender todas las pantallas.

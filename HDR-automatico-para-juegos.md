# HDR automático para juegos

Cuando se inicia un juego compatible con HDR, su pantalla pasa a HDR automáticamente. Al cerrar el juego, el HDR vuelve a su estado anterior.

## Cómo funciona
1. **Los juegos se detectan** automáticamente:
   - tus bibliotecas de **Steam** (todos los discos),
   - los juegos de **Epic Games**, **GOG**, **Xbox / PC Game Pass**, **EA app**, **Ubisoft Connect**, **Battle.net**, **Amazon Games** y **Riot**,
   - los juegos que **Windows ya reconoce** (Game Bar),
   - los juegos que **añades tú** (*Añadir un juego* → elegir el juego mientras se ejecuta, o su `.exe`).
2. La **información HDR** de cada juego se lee una sola vez en [PCGamingWiki](https://www.pcgamingwiki.com) — por ID en Steam, por título exacto en las demás tiendas (*HDR nativo*, *HDR (limitado)*, *sin HDR*, *HDR desconocido*). Los juegos con HDR se activan por defecto.
3. Cuando la **ventana del juego pasa al primer plano**, LNK activa el HDR en la pantalla donde se muestra.
4. Cuando el juego **se cierra**, el HDR se desactiva — solo si LNK lo había activado. Si lo activaste tú, no lo toca.

Los lanzadores están contemplados: si un lanzador inicia el juego real y luego se cierra, el HDR sigue activo hasta que se cierra el propio juego (LNK espera unos segundos y sigue al nuevo proceso).

## La página «Juegos»
- Interruptor **HDR automático** (arriba a la derecha): activa o desactiva toda la función.
- **Filtros**: *Todos*, *HDR auto* (juegos que cambiarán), *Por revisar* (juegos sin información HDR — decide tú).
- Cada juego tiene su interruptor. Cambiarlo marca el juego como *manual* (tu elección prevalece sobre PCGamingWiki).
- **Clic derecho** en un juego: acceso directo «Jugar en HDR», abrir la carpeta del juego, volver a seguir PCGamingWiki, quitar de la lista (juegos añadidos a mano).
- Botón **Actualizar**: busca juegos recién instalados.

## ¿Qué pantalla?
[Ajustes](Ajustes) → *Pantalla que pasa a HDR*:
- **Pantalla del juego** (por defecto): la pantalla donde aparece la ventana del juego,
- o una **pantalla fija** (p. ej. siempre tu monitor principal de juego).

## Acceso directo «Jugar en HDR»
Algunos juegos solo comprueban el HDR al iniciarse: si el HDR se activa después de que aparezca su ventana, se quedan en SDR hasta el siguiente inicio. Para esos juegos, usa el **acceso directo «Jugar en HDR»** (clic derecho en el juego). Activa el HDR **primero**, luego inicia el juego (a través de Steam / Epic si hace falta) y desactiva el HDR al cerrarlo.

## Conviene saber
- Sin consultas continuas: Windows avisa a la app cuando una ventana pasa al primer plano, así que el HDR automático consume **0 % de CPU** mientras no pasa nada.
- **Seguro con los anti-trampas**: la app no inyecta nada en los juegos ni lee su memoria; solo cambia el ajuste de pantalla de Windows.
- El cambio de HDR tarda aproximadamente medio segundo.
- PCGamingWiki es comunitario: los juegos pequeños suelen aparecer como «desconocido». Actívalos tú mismo si admiten HDR.

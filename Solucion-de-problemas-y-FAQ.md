# Solución de problemas y FAQ

## Una pantalla no ha vuelto / la disposición es incorrecta
Pulsa **Win + P → Extender**: Windows vuelve a encender todas las pantallas. Después usa *Encender todas* en la app para que vuelva a recordar la disposición.

## El HDR sigue activo después de salir de un juego
Abre `hdr-auto.log` en la carpeta de datos (*Ajustes → Carpeta de datos → Gestionar → Abrir la carpeta*; por defecto `%APPDATA%\LNK Screen Manager`): cada inicio, cierre y cambio de HDR queda registrado (p. ej. «HDR ya activo al iniciar, se deja igual»). Desde la versión 1.4.2, si la app se reinició durante un juego, retoma el juego o desactiva el HDR al iniciarse.

## El HDR no se activa
- El monitor debe admitir HDR (un guion — en la columna HDR significa que no).
- La pantalla debe estar encendida.
- Actualiza el controlador gráfico; algunos monitores necesitan activar el HDR en su propio menú.
- En versiones antiguas de Windows 10, la app usa automáticamente el método HDR antiguo.

## Un juego se queda en SDR con el HDR automático
Algunos juegos solo comprueban el HDR al iniciarse. Usa el **acceso directo «Jugar en HDR»** (clic derecho en el juego en la página Juegos): el HDR se activa antes de iniciar el juego.

## Falta un juego en la página Juegos
Haz clic en **Actualizar** en la página Juegos, o añádelo con **Añadir un juego** (elige su `.exe`).

## Un juego indica «HDR desconocido»
PCGamingWiki aún no tiene información. Si el juego admite HDR, activa su interruptor.

## Aviso de seguridad (SmartScreen / antivirus)
El exe no está firmado. Ver [Primeros pasos](Primeros-pasos). Puedes comprobar el hash SHA-256 o [compilarlo tú mismo](Compilar-y-contribuir).

## La app no se inicia con Windows
Comprueba [Ajustes](Ajustes) → *Iniciar con Windows*, y en Administrador de tareas → *Aplicaciones de arranque* «LNK Screen Manager» debe estar habilitado. Si moviste el exe, ábrelo una vez: la ruta de inicio se actualiza sola.

## Restablecerlo todo
Cierra la app (clic derecho en el icono junto al reloj → Salir) y borra la carpeta de datos (`%APPDATA%\LNK Screen Manager`, o la elegida en Ajustes) y la clave de registro `HKCU\Software\LNK Screen Manager` si existe.

## FAQ
**¿Es seguro con los anti-trampas?** Sí. La app nunca toca los procesos de los juegos; solo cambia el ajuste de pantalla de Windows, igual que la app Configuración.

**¿Consume recursos en segundo plano?** Unos 2-4 MB de RAM y 0 % de CPU en reposo. Sin consultas continuas: Windows la avisa.

**¿Portátiles, varias tarjetas gráficas, bases USB?** Sí — usa la API de pantalla estándar de Windows, la misma que la app Configuración.

**¿Windows 7 / 8?** No, solo Windows 10 u 11.

**¿Dónde están mis datos?** Ver [Privacidad](Privacidad).

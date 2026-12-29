# Historial del TV RCA

Registro de lo que se le hizo al TV, por qué, qué falló y cómo deshacerlo.

> No incluye cuentas, contraseñas, enlaces personales de plugins ni identificadores del equipo. No agregarlos aquí: este repositorio está en GitHub.

## Estado actual (29 dic 2026)

- YouTube funciona con SmartTube. El usuario confirmó que todo funciona correctamente.
- La pantalla de inicio es FLauncher, con la imagen `FondoTV` como fondo fijo.
- Se mantiene el Android 11 de fábrica. No se modificaron el sistema ni las particiones.

## Especificaciones

| Dato | Valor |
|---|---|
| Marca / plataforma | RCA, plataforma "Ateko" / Toptech |
| Chip | Realtek RTD2851A, 4 núcleos Cortex-A55 a 1,3 GHz, en modo de 32 bits (`armeabi-v7a`) |
| Gráficos | Mali-G31 (OpenGL ES 3.2) |
| RAM | 1 GB, más 600 MB de zram |
| Almacenamiento para apps | 3,4 GB, unos 1,7 GB libres |
| Resolución de la interfaz | 1280×720 |
| Sistema | Android 11 (SDK 30), compilación `userdebug` del 4 sep 2023, kernel 4.14.187 |
| Parche de seguridad | 5 sep 2020 |
| Bootloader | Bloqueado (`flash.locked=1`, desbloqueo OEM no permitido) |
| Root | Sí, por ADB con `su 0 <comando>` |
| Conexión | ADB por WiFi en `192.168.1.11:5555` (la IP puede cambiar) |

## Qué se usa en el TV

YouTube, Stremio, navegador (Chrome 78), explorador de archivos (ES) y `tv-cast` para transmitir la pantalla del PC. Todo lo demás se consideró prescindible.

## Decisión: no cambiar el sistema operativo

- No se encontró ninguna ROM para el RTD2851A.
- El bootloader está bloqueado; un fallo podría inutilizar el TV o hacer perder imagen, control o HDMI.
- El cuello de botella es la RAM, y un Android más nuevo no lo arregla.

## Cambios realizados

### Apps instaladas

| App | Versión | Paquete | Origen |
|---|---|---|---|
| SmartTube | 32.99 estable | `org.smarttube.stable` | GitHub `yuliskov/SmartTube` |
| Stremio para Android TV | 1.10.4 | `com.stremio.one` | `dl.strem.io` |
| FLauncher (inicio actual) | 2025.07.001 | `me.efesser.flauncher` | GitHub `osrosal/flauncher` |
| Projectivy (respaldo, oculto) | 4.74 | `com.spocky.projengmenu` | GitHub `spocky/miproja1` |

Siempre la variante `armeabi-v7a`. Las sumas SHA-256 de SmartTube, FLauncher y Projectivy se compararon con las de GitHub. Para Stremio no se encontró una suma publicada.

### Apps desactivadas (`pm disable-user --user 0`)

- `com.netflix.mediaclient`, `tv.pluto.android`, `org.jellyfin.androidtv`, `com.finalwire.aida64`
- `com.ecloud.eshare.server`

### Apps de fábrica quitadas solo para el usuario (`pm uninstall -k --user 0`)

- `com.ecloud.emedia`
- `com.toptech.systemupdate` (el TV ya no busca actualizaciones de fábrica)
- `com.ashd.bluetoothpairhint`

El instalador sigue en el sistema y se recuperan con `cmd package install-existing --user 0 <paquete>`.

### Ajustes

- Animaciones de 1.0 a 0.5.
- Pantalla de inicio: FLauncher. La original (`com.zeasn.whale.saas`) sigue instalada.
- Iconos visibles: SmartTube, Stremio, Chrome, ES File Explorer, iMirror, YouTube, Play Store y Ajustes. El resto está oculto, no desinstalado.
- Fondo: `FondoTV` recortado a 1280×720 y guardado en `/sdcard/Pictures/FondoTV.jpg`.

### Stremio

- Usa una **cuenta aparte** de la del PC. Los plugins van ligados a la cuenta: con la misma, quitar uno en el TV lo quitaría también en el PC.
- De los 34 plugins del PC se pasaron 15. Con los que trae la cuenta quedaron 21.
- Instalados: Streaming Catalogs, Anime Kitsu, AnimeStream, SubSense, Auto-Subs, Peerflix, Spanish Streams, Nuve+, Addon Latam, AnimeSub+, Torrentio, TorrentsDB, AIOStreams, OmniStream y Magnetar.
- Excluidos: contenido para adultos, los caídos (All IPTV, ThePirateBay+, un OmniStream y LTAN), OpenSubtitles antiguo, y NoTorrent, Raghav Sources, Lataku y Christmas Movies por aportar poco.
- Nuve+ tiene límite en la cuenta gratis, compartido entre el PC y el TV.
- Magnetar y Addon Latam son los más lentos (9 a 14 s). Si las búsquedas tardan, quitar esos primero.

### Se dejó como estaba

- YouTube original (5.30.340): detenido, sin procesos en memoria; solo ocupa unos 77 MB de almacenamiento.
- `com.ecloud.eairplay` (iMirror) y Chrome: **no desactivar**, `tv-cast` los usa.

## Resultados medidos

| Prueba | Resultado |
|---|---|
| Memoria disponible transmitiendo, antes de los cambios | unos 225 MB |
| Memoria disponible tras arrancar, ya optimizado | unos 330 MB |
| Memoria disponible con Stremio reproduciendo | unos 130 MB |
| Arranque del TV | unos 30 s |
| SmartTube | 1080p VP9, unos 58 cuadros por segundo, decodificador por hardware |
| Stremio | Abre en 7 a 9 s; un video de prueba arrancó tras unos 20 s, con hardware |

Las dos primeras filas no son comparables del todo: una es transmitiendo y la otra en reposo.

## Problemas y soluciones

1. **Las instalaciones fallaban o tardaban minutos.** El TV estaba transmitiendo mientras Play Store actualizaba los servicios de Google. Projectivy dio un error de firma aunque el archivo era correcto.
   - Solución: copiar el APK con `adb push`, comprobar su SHA-256 en el TV e instalar con `pm install`. Mejor sin transmitir.
2. **Apps desactivadas que seguían arrancando.** Este Android ignora `disable-user` en las apps marcadas como `PERSISTENT`.
   - Solución: `pm uninstall -k --user 0`.
3. **Apps que se reactivaron solas (error del proceso).** Se reinició justo después de desactivarlas. La causa más probable es que Android guarda esos cambios con unos segundos de retraso y se perdieron.
   - Solución: esperar unos 15 s y reiniciar con `svc power reboot`.
4. **La conexión ADB se caía** cuando el TV estaba saturado.
   - Solución: `adb connect` de nuevo y hacer las tareas de una en una.
5. **Projectivy cobra por usar una imagen propia de fondo.**
   - Solución: cambiar a FLauncher, que es gratuito.
6. **La ficha de un plugin de Stremio salía en blanco** al abrir una sobre otra.
   - Solución: volver a la lista de plugins antes de abrir la siguiente.
7. **Las capturas salen negras al reproducir video.** Es normal: el video va por una capa aparte del chip. Para comprobarlo se usan `dumpsys media_session` y `dumpsys media.metrics`.

## Pendiente o a tener en cuenta

- **Seguridad:** ADB está abierto en la red local, el TV tiene root y su parche es de 2020. No exponer el puerto 5555 a Internet ni conectar el TV a redes ajenas.
- **SmartTube:** a finales de 2025 se distribuyeron versiones infectadas. Actualizar solo desde su GitHub oficial o desde la propia app.
- FLauncher no muestra las entradas HDMI; se usa el botón de fuente del control. No se ha probado el icono oculto "TV" para eso.
- El inicio original (`com.zeasn.whale.saas`) sigue arrancando un proceso en segundo plano. No se quitó para conservarlo como respaldo.
- En Stremio conviene elegir 1080p o menos y archivos pequeños.
- Si todo sigue bien, se puede desinstalar Projectivy.

## Cómo deshacer todo

En el PC:

```bash
~/Proyectos/tv-cast/respaldo-tv-2026-12-29/revertir.sh
```

Reactiva las apps, restaura las animaciones y devuelve el inicio original. No desinstala las apps nuevas; los comandos están dentro del script. En esa carpeta está también la lista de paquetes y ajustes de antes de los cambios.

## Comandos útiles

```bash
adb connect 192.168.1.11:5555
adb shell pm list packages -d                      # apps desactivadas
adb shell pm enable <paquete>                      # reactivar una app
adb shell grep MemAvailable /proc/meminfo          # memoria disponible
adb exec-out screencap -p > captura.png            # captura de pantalla
adb shell cmd package set-home-activity me.efesser.flauncher/.MainActivity
```

La herramienta de transmisión está documentada en `~/Proyectos/tv-cast/README.md`.

# TV-002 · Origen Full fuera de línea y HLS sin reproducción

**Fecha:** 23 de diciembre de 2026. Horas locales UTC−06:00.
**Estado:** emergencia abierta; causa del origen Full confirmada, causa interna del reproductor HLS pendiente.

## Intake

- **Esperado:** con la laptop apagada, Core mantiene reproducibles los canales Live; con la laptop encendida, Full ofrece Sagas y 24/7. El preview de Biblioteca debe poder probar una señal.
- **Observado:** no reproduce TV 24/7 en Full ni canales Live en Core; el usuario también reportó que los previews de Biblioteca no reproducen.
- **Impacto:** quedan inutilizables tanto el contenido local servido por Full como la reproducción de canales en la APK. El rótulo Full no demuestra que el origen de video responda.
- **Antecedente relacionado:** TV-001 documentó una espera larga al arrancar y discrepancias entre estados. No se debe repetir su corrección de escaneo sin medir: esta vez falta el origen HTTP local y, aparte, el reproductor nativo queda sin reproducir una señal HLS accesible.

## Pruebas y resultados

1. **Origen de la laptop:** `http://127.0.0.1:3000/api/health` y `/api/sections` fallaron inmediatamente (HTTP 000; sin conexión). No había listener local en el puerto 3000. `https://app.tvenados.uk/api/public-config`, `/api/sections`, `/api/channels` y `/media/video/test` devolvieron HTTP 502 en aproximadamente 0.2 s. `D:\TVenados` sí existe y conserva carpetas de Sagas y 24/7.
2. **Panel de Biblioteca:** el código del preview envía la prueba a `https://app.tvenados.uk/api/core/probe-signal`. Por tanto, el 502 del origen Full explica que ese preview no pueda completarse. No se ejecutó una acción autenticada de escritura en el panel.
3. **Core:** `https://core.tvenados.uk/health` devolvió HTTP 200; `/fallback/live` devolvió HTTP 200 con seis secciones y 2,554 canales. El estado del dispositivo consultado devolvió activo. El respaldo se fechó el 23 de diciembre, 19:52 UTC−06:00.
4. **Origen de dos señales Core:** Canal Once devolvió manifiesto HLS y segmento (HTTP 206/206). Azteca Deportes devolvió manifiesto, variante y segmento (HTTP 200/200/200). En la Fire Stick terminaron solicitudes WebView de manifiestos y segmentos; al ser `no-cors`, Chromium los informa como respuestas opacas y esto **no** equivale a reproducción validada.
5. **Recorrido real de APK en Fire Stick:** en LAB.55, al seleccionar Canal Once y Azteca Uno desde la lista, la interfaz siguió cargando y el diagnóstico nativo permaneció `isPlaying=false` después de esperar. El resultado distingue la falla del reproductor de la mera existencia de la lista, pero no revela aún el error HTTP/Media3 concreto.
6. **Aplicación estable:** está instalada TVenados 1.5.55. La pantalla de consola de actualización estaba abierta durante el intento que se hizo sobre ese paquete, así que esa toma no cuenta como una reproducción estable válida de producción. La prueba de selección descrita arriba corresponde a LAB.55.

## Diagnóstico actual

Hay dos rutas afectadas, no una sola:

- **Full, Biblioteca preview, Sagas y 24/7:** el servidor local configurado en el túnel está ausente o no responde en `localhost:3000`; el dominio `app.tvenados.uk` devuelve 502. Eso está confirmado. No se encontró una petición Full satisfactoria en esta comprobación, aunque una pantalla o reporte previo diga Full.
- **Live/IPTV desde Core:** Core y el catálogo responden; las señales probadas entregan manifiesto y segmentos desde la laptop, y la Stick pudo iniciar solicitudes de red a esas direcciones. Aun así, Media3 no informó reproducción (`isPlaying=false`) en LAB.55. La falla está después de obtener el catálogo y antes de que el reproductor llegue a estado activo. **No se puede afirmar todavía** si es un rechazo HTTP propio de ExoPlayer, encabezados/redirects, parseo del HLS o decodificación.

La caída de Full no explica por sí sola el fallo de Live en modo Core. Tampoco se atribuye a que OneFlow haya borrado canales: el snapshot Core está presente y dos HLS conservan segmentos accesibles.

## Cambios realizados

Ninguno sobre la APK, listas OneFlow/Core, biblioteca ni datos. Se hicieron sólo lecturas y pruebas de señal/reproducción; no se reinició ni sincronizó un catálogo. No se debe publicar una nueva APK ni reemplazar listas como primer intento.

## Siguiente diagnóstico y cierre

1. Restaurar el servicio Full existente y confirmar, desde localhost y por `app.tvenados.uk`, salud, secciones y acceso al primer fragmento de un video; después probar un preview de Biblioteca, una saga y un canal 24/7.
2. En LAB, obtener y mostrar el evento nativo `onPlayerError` de Media3 y el HTTP/status de la petición HLS en Fire Stick. Repetir con un canal Core cuyo segmento ya se confirmó accesible; no cambiar el enlace ni el catálogo durante esa prueba.
3. Sólo cerrar cuando una señal Core produzca imagen en movimiento en la APK física y se haya probado el camino Full por separado. Un HTTP 200 de catálogo, el icono Full o un manifiesto HLS no bastan.

**Evidencia local:** `diagnostics/incident-playback-20261223/` conserva capturas de la lista atascada y resultados resumidos de las comprobaciones. No contiene URLs de señales ni credenciales.

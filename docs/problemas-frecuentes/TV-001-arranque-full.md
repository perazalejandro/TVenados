# TV-001 · Arranque parcial: Full anunciado, biblioteca no disponible

**Fecha:** 25 de noviembre de 2026. Horas de los registros: UTC−06:00.
**Estado:** servidor local, presencia en Core y catálogo público verificados; validación de modo y reproducción en la APK pendiente.

## Intake

- **Esperado:** después de encender la laptop y abrir **Prender TVenados**, el panel local completa la carga, el panel online confirma presencia y la APK entra en **Full** con Sagas y 24/7.
- **Observado:** tras un apagado por batería, el panel local abrió pero quedó en **Pendiente / Revisando**. El online llegó a decir **FULL** mientras la LAB mostraba **Core / 0 videos**. También se reportó el síntoma en el Fire Stick con la productiva.
- **Impacto:** la APK podía mostrar la interfaz y el catálogo de respaldo, pero no daba acceso a Sagas ni a 24/7. También se reportó que los canales de IPTV no reproducían en Core: esa ruta es aparte y este incidente no explica, por sí solo, un fallo de las señales.
- **Pistas iniciales:** acceso directo e instancia local, lectura de biblioteca, presencia publicada, túnel y comportamiento de la APK. El apagado marca cuándo empezó el incidente; no demuestra qué causó la lentitud.

## Pruebas en orden y resultados

1. **Trazar el acceso directo y el proceso.** El ícono sí ejecutaba el lanzador esperado y Node escuchaba en el puerto 3000. El ping local devolvió HTTP 200. A las **19:38:30** el registro de presencia señaló que se agotó el tiempo para confirmar Full en Core. El error estaba después de levantar Node.
2. **Medir biblioteca y secciones desde la propia laptop.** Salud local y rutas de catálogo no respondían a tiempo. Una consulta local a secciones agotó 26 s; el acceso público a la biblioteca también agotó 26 s. La lectura aislada encontró 2,685 videos y el recorrido completo de secciones tomó unos 27 s. Un ping correcto no comprueba que ese recorrido termine.
3. **Comparar lo que significa Full en cada pantalla.** El panel online usa el reporte firmado reciente de la laptop (vigencia máxima de cinco minutos). El panel local espera su API de salud. La LAB necesita recibir biblioteca y secciones, con 20 s por petición Full en esa versión. Por eso las tres pantallas podían discrepar.
4. **Corregir y repetir con el servicio levantado.** El servidor pasó a compartir el escaneo de secciones entre peticiones simultáneas y a leer una sola vez el catálogo base de AM/PM durante ese escaneo, con lectura de metadatos por lotes acotados. No se cambiaron los horarios, las listas, el desfase ni las APK. La prueba local aislada terminó biblioteca y secciones en **11.4 s**: 2,685 videos y 42 canales por cada variante 24/7. Al iniciar con el acceso directo, el lanzador confirmó Full en Core a las **20:05:53**. Una medición posterior obtuvo secciones públicas HTTP 200 en **3.0 s**, biblioteca pública HTTP 200 en **7.4 s** y salud local HTTP 200 en **13.3 s**, reportando Full. En otra medición después del arranque, biblioteca local tardó **22 s** y salud no respondió en **24 s**: la recuperación puede ser irregular al principio.
5. **Verificar en una APK, no sólo en los paneles.** Abrir LAB en la laptop, entrar a Cuenta y comprobar **Modo: Full** con conteo de videos. Para validar reproducción, abrir una película de Sagas y un 24/7. Si Full funciona pero falla IPTV, abrir un diagnóstico aparte: entrega del catálogo de Core → URL elegida → host y redirecciones → manifiesto o flujo → reproductor.

## Diagnóstico y qué repetir

El lanzador levantaba el servidor, pero el arranque podía quedarse a medias:
la generación del catálogo hacía recorridos repetidos en la ruta que comprueba
y sirve Full. Se comprobó el retraso incluso en localhost, sin depender del
túnel. No fue necesario cambiar el puente, editar la APK ni restaurar un backup;
no se aisló un efecto específico del apagado sobre los tiempos.

Ante la misma combinación de señales, vuelve a medir ping, salud, secciones y
biblioteca. Si reaparece la lentitud local, confirma que corre el servidor con
la corrección anterior antes de tocar el túnel o reinstalar. Si salud se queda
en Pendiente mientras el catálogo público ya responde, mide de nuevo bajo carga
normal y registra cuánto tarda. No des la falla por cerrada con un solo 200 ni
con el rótulo FULL del panel online.

**Dónde revisar:** `panel-current.log` y `panel-current.err.log` comprueban el
arranque de Node; `core-presence-current.log` distingue confirmación de Full de
un tiempo de espera. En el servidor privado, `scanSections` debe compartir el
trabajo en curso; al recorrer AM y PM debe reutilizar la carga base de
`loadCustom247Channels`, sin cambiar el reloj ni el cálculo del desfase.
No uses la respuesta de `/api/ping` como sustituto de `/api/health`,
`/api/sections` o `/api/library`.

**Cierre:** confirmación de Full en la APK y, cuando se autorice, prueba de reproducción en Sagas y 24/7. No extender la conclusión a IPTV en Core ni a un dispositivo no probado.

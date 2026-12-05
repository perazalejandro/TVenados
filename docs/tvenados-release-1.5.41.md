# TVenados 1.5.41 — carrusel con precarga visible

Fecha de promoción: 2026-12-05.

## Identidad verificable

- Paquete: `com.tvenados.app`
- Etiqueta Android: `TVenados`
- Versión: `1.5.41` / `versionCode 10594`
- APK pública: `https://tvenados.uk/TVenados.apk`
- SHA-256: `84F58C7F39D436CC9B261B5016B5DBF05900DE7AC8AAD96AD3FE83FD6EFA3C1C`

## Cambio promovido desde LAB .41

- El carrusel conserva cinco espacios fijos (`-2`, `-1`, centro, `+1`, `+2`).
- La tarjeta central mantiene el mismo índice, escala y posición.
- Al renderizar, la app inicia la decodificación de las cinco posiciones visibles.
- La operación es asíncrona: no bloquea la pantalla ni altera la centralidad.
- Las posiciones lejanas continúan calentándose en segundo plano.
- Se evita que la Fire Stick tenga que decodificar una imagen justo cuando entra al espacio visible.

## Verificación

- LAB `.41` comprobada en emulador y Fire Stick.
- Productiva `1.5.41` compilada, publicada y verificada por SHA-256 desde el enlace canónico.
- Productiva instalada en Fire Stick y abierta con título `TVenados`.
- No se modificó la lógica de selección central ni el número de espacios visibles.

## Rollback

Conservar la APK productiva `1.5.40` y su hash en el Recovery Pack antes de revertir.

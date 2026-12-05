# TVenados — mapa de recuperación

Este GitHub público es únicamente el **mapa de emergencia**. El código privado, la firma Android, la copia de Core y los scripts viven en el Recovery Pack privado de Cloudflare. Los videos viven en la USB/disco.

## Descarga oficial para Fire Stick

[Descargar TVenados 1.5.41](https://tvenados.uk/TVenados.apk) · `com.tvenados.app` · versionCode `10594`.

El carrusel principal debe decir **TVenados**, sin «LAB». LAB es sólo para pruebas locales en PC; no se distribuye en este enlace. Usa este enlace y no los APK históricos del repositorio.

SHA-256: `84F58C7F39D436CC9B261B5016B5DBF05900DE7AC8AAD96AD3FE83FD6EFA3C1C`

## Release actual

- [Notas de TVenados 1.5.41](docs/tvenados-release-1.5.41.md)
- Cambio principal: precarga y decodificación asíncrona de las cinco posiciones visibles del carrusel.
- La centralidad, el índice y los cinco espacios visuales no cambiaron.

## Si se pierde la laptop

1. En una laptop Windows nueva inicia sesión en Gmail, Cloudflare, ChatGPT/Codex y GitHub.
2. Abre https://admin.tvenados.uk → **Backup / Restore**.
3. Confirma **LISTO**, **INTEGRIDAD SHA-256 COMPROBADA** y APK **1.5.41**.
4. Descarga **Recovery Pack**; el Backup JSON por sí solo no basta.
5. Extrae el ZIP y abre su raíz en Codex. Lee `AGENTS.md`, `CODEX_SUMMARY.md`, `README_RESTORE.md` y `RECOVERY_MANIFEST.json`.
6. Conecta la USB y restaura `D:\TVenados`. Nunca borres ni reorganices multimedia durante la recuperación.
7. Dile a Codex: “Restaura TVenados siguiendo README_RESTORE.md. No borres media. Verifica Core, Full, túnel, Sagas, 24/7 y APK”.
8. Reautoriza Cloudflare desde la cuenta del propietario.
9. No importes una copia sobre un Core sano: Core/D1 es la autoridad.
10. Termina solo al comprobar localhost, app, admin, core, APK Full y fallback Core.

## Respaldos

- **Backup JSON:** estado operativo de Core.
- **Recovery Pack privado:** estado, fuentes, scripts, documentación, APK y firma Android.
- **USB/disco:** multimedia de `D:\TVenados`.
- **GitHub:** instrucciones públicas para encontrar y usar esas piezas.

Sitios: https://tvenados.uk · https://app.tvenados.uk · https://admin.tvenados.uk · https://core.tvenados.uk

## Problemas frecuentes

[Abrir índice de incidentes y guías de diagnóstico](docs/problemas-frecuentes/README.md).
En una emergencia, compara primero síntomas y señales. Si coinciden, sigue la comprobación y corrección documentadas; si no, abre un diagnóstico nuevo.

## Seguridad

Nunca publiques aquí el Recovery ZIP, firma Android, tokens, secretos, credenciales, archivos `.env`, datos familiares ni videos.

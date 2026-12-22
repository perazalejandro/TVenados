# TVenados 1.5.55 — promoción de LAB.55

Fecha: 2026-12-22.

## Identidad verificada

- Paquete: `com.tvenados.app`; etiqueta y título principal: `TVenados`.
- Versión: `1.5.55`; versionCode: `10610`. Sin LAB en la identidad visible.
- Descarga: https://tvenados.uk/TVenados.apk
- APK: 6,193,850 bytes.
- SHA-256: `3DDD5F070F6FE2604BEC9E8B39C7A0E16A6197471DB8C0A55972FFDB69424858`.
- Certificado SHA-256, igual a la productiva anterior:
  `187792bc096954e011a5d2399e5e7e4fdcbea5f5a37faab1ef68d7c0364dbcc9`.
- Worker estático existente: `super-night-1847`.
- Despliegue: `65471380-83b7-4bdd-b0d2-bf9bb0f8f9ed`.

## Cambios aceptados

- Carrusel persistente: mantiene la centralidad y los dos laterales por lado.
- Dibujo de cada ícono principal: lado mayor de referencia de 342 px en un
  lienzo de 344, sin deformar ni añadir un fondo opaco.
- Etiqueta `TV Satelital`, con S mayúscula, en menú y guía.
- En la guía completa, izquierda/derecha cambian de página (seis filas en TV,
  cuatro en pantallas bajas), sin bucle. Arriba/abajo siguen moviendo una fila.
- Apertura con el primer canal seleccionado; mini-guía y reproducción existentes
  conservadas. La detección/adaptación móvil de LAB se conserva, sin declarar
  certificación nativa Android móvil completa.

## Verificación física

- Productiva instalada sobre la anterior, sin desinstalar ni borrar la cuenta.
- Título `TVenados`, versión `1.5.55` y modo Full comprobados.
- Azteca 7 → derecha → E! Entertainment → izquierda → Azteca 7.
- Azteca Uno reproducido dentro de TV Satelital, con dos capturas de video
  avanzando; no es una afirmación de disponibilidad de todos los proveedores.
- 71 pruebas automatizadas aprobadas en la base LAB.
- LAB.55 conservada como `com.tvenados.app.lab`, separada de la productiva.
- APK descargada de la URL pública: mismo hash, identidad y certificado.

## Configuración privada de TV Satelital

En la Fire Stick del propietario se copiaron y verificaron los archivos privados
de guía y señales desde LAB a productiva: 150 canales con identificadores exactos.
No se incrustaron credenciales del proveedor en el APK ni se publicaron en GitHub.
Una instalación nueva requiere su aprovisionamiento privado; este release no
introduce distribución automática de esos datos por Core.

## Recuperación y rollback

La referencia anterior es 1.5.41, code 10594, SHA-256
`84F58C7F39D436CC9B261B5016B5DBF05900DE7AC8AAD96AD3FE83FD6EFA3C1C`.
Se conserva copia local de la APK anterior y de los encabezados de descarga.
La fuente oficial local es `familia-tv-android/`; el árbol de construcción
verificado se conserva también en `familia-tv-android-production-55/`.
El Recovery Pack privado no se ha regenerado ni subido en esta promoción:
verificar su versión real antes de usarlo, aunque la APK pública sea más nueva.


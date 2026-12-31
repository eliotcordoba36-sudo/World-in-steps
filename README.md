# World in Steps

Proyecto listo para compilar una APK Android desde GitHub Actions.

## Publicar en GitHub
Extrae este ZIP y sube TODO su contenido a la raíz de un repositorio llamado `world-in-steps`.
Asegúrate de incluir la carpeta oculta `.github/workflows`.

## Generar la APK
Abre la pestaña Actions. El flujo `Build World in Steps APK` se ejecuta al hacer push a `main`.
También puedes abrirlo y pulsar `Run workflow`.
Al finalizar, descarga el artefacto `World-in-Steps-APK`. Dentro estará `app-debug.apk`.

La APK generada es una compilación debug para instalación manual y pruebas.

## Controles
- Flechas izquierda/derecha: moverse.
- A: saltar.
- B: correr más rápido.
En teclado: flechas o A/D para moverse, espacio/flecha arriba para saltar y Shift/X para correr.

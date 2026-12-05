# Suprema Alabanza Himnario

Proyecto inicial para editar desde GitHub en iPad y compilar el APK con GitHub Actions.

## Crear el repositorio desde GitHub
1. En GitHub, crea un repositorio nuevo.
2. Sube todos los archivos y carpetas de este ZIP (incluida `.github/workflows/build-apk.yml`).
3. En la pestaña **Actions**, habilita los workflows si GitHub lo solicita.
4. Abre **Crear APK Android** y pulsa **Run workflow**. También se ejecuta al hacer push a `main` o `master`.
5. Cuando termine correctamente, abre la ejecución y descarga el artefacto **Suprema-Alabanza-Himnario-APK**. Dentro estará `app-debug.apk`.

## Contenido incluido
- Pantalla de bienvenida, marca y contacto.
- Selección numérica y búsqueda por nombre (cuando se agregue el catálogo).
- Favoritos con máximo de 30.
- Ajustes de tipografía, tamaño, color y fondo.
- Ayuda/sugerencias, contacto y donaciones por correo.
- Descarga individual como archivo TXT en el navegador.

## Pendiente antes de publicar
`www/hymns.json` contiene los 537 títulos del índice y las letras extraídas del PDF fuente. Cinco entradas (243, 244, 291 y 292, además de revisar cualquier título sin texto) no aparecen con letra identificable en el PDF; permanecen sin letra en lugar de inventarla. Revisa el archivo antes de publicar.

La descarga actual usa la descarga estándar del navegador. Para garantizar guardar directamente en Descargas en Android, se debe añadir integración nativa de Android/MediaStore.

El logo enviado está incluido como `www/assets/app-icon-source.jpeg`; todavía se recomienda preparar los recursos de icono Android en tamaños requeridos.

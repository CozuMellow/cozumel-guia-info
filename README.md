# Cozumel Like a Local: guía publicada

Copia pública de la guía **Cozumel Like a Local** (CozuMellow) que descarga la app de Android para
actualizarse sola, sin reinstalar.

- `index.html`: la guía.
- `version.json`: número de versión y huella SHA-256 de `index.html`.

Al abrirse, la app revisa `version.json`. Si hay una versión más nueva que la que tiene, descarga
`index.html`, comprueba que su SHA-256 coincida y la muestra la siguiente vez que se abre.

No edites estos archivos a mano: se publican desde el repositorio privado de la app con
`herramientas/publicar_guia.py`.

## App instalable desde Chrome (GitHub Pages)

Este repositorio también se publica en GitHub Pages: **https://cozumellow.github.io/cozumel-guia-info/**.
Desde ahí la guía se instala como app desde Chrome (o "Agregar a inicio" en iPhone), sin APK ni advertencias.

- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: nombre e ícono de la app.
- `sw.js`: permite instalarla y abrirla sin internet (red primero; si no hay, la última copia guardada).
- Las alarmas propias de la app solo existen en la APK; en la versión web no aparece el botón ⏰.

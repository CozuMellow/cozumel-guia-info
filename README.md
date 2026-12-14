# Cozumel Like a Local: guía publicada

Copia pública de la guía **Cozumel Like a Local** (CozuMellow) que descarga la app de Android para
actualizarse sola, sin reinstalar.

- `index.html`: la guía.
- `version.json`: número de versión y huella SHA-256 de `index.html`.

Al abrirse, la app revisa `version.json`. Si hay una versión más nueva que la que tiene, descarga
`index.html`, comprueba que su SHA-256 coincida y la muestra la siguiente vez que se abre.

No edites estos archivos a mano: se publican desde el repositorio privado de la app con
`herramientas/publicar_guia.py`.

La versión instalable desde el navegador (app web) está en el repositorio
[`likealocal`](https://github.com/CozuMellow/likealocal): https://cozumellow.github.io/likealocal/

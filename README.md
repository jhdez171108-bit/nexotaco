# NEXOTACO — publicación GitHub Pages

Este repositorio contiene una página estática y un manifiesto público de NEXOTACO.

## Archivos
- `index.html`: página informativa.
- `manifest.json`: manifiesto compatible con el formato de addons Stremio.
- `.nojekyll`: evita el procesamiento Jekyll de GitHub Pages.

## Activar GitHub Pages
En GitHub, abre **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/(root)`, y guarda.

Direcciones esperadas:
- Página: https://jhdez171108-bit.github.io/nexotaco/
- Manifiesto: https://jhdez171108-bit.github.io/nexotaco/manifest.json

## Estado funcional
GitHub Pages solo aloja archivos estáticos. El manifiesto declara los recursos `catalog`, `meta`, `stream` y `subtitles`, pero no implementa los endpoints de esos recursos. Por ello, la publicación no hace que el addon sea funcional por sí sola. Se necesita un backend compatible y autorizado para responder esas solicitudes.

Los IDs internos `nexora_*` se conservan para evitar romper correspondencias potenciales con el servicio existente. No se deben cambiar sin adaptar también el backend.

## Procedencia y derechos
Esta plantilla reestructura la identidad visible de un manifiesto facilitado por el usuario. Antes de distribuirla, confirma que tienes autorización para reutilizar identificadores, catálogos, endpoints y servicios asociados. No se debe atribuir como propio un backend de terceros.

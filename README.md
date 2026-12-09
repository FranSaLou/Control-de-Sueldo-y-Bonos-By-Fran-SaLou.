# DÍAS DE CAMPO · by Fran SaLou (v3 Clean)

Aplicación web progresiva (PWA) 100% offline para el control de días de campo, jornales, bonos BDA y simulación de liquidaciones.

## Archivos incluidos
- `index.html`: Aplicación principal sin sintaxis moderna que falle en WebViews antiguos, con manejo seguro de `localStorage` y captura visible de errores.
- `manifest.json`: Configuración de instalación nativa en Android / iOS / Desktop.
- `sw.js`: Service Worker (`ddc-fransalou-v3`) para caché offline.
- `icon.svg`: Ícono vectorial de la aplicación.

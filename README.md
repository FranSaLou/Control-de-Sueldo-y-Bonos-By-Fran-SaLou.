# DÍAS DE CAMPO · by Fran SaLou (v4.6)

Aplicación web progresiva (PWA) 100% offline para el control de días de campo, jornales, bonos BDA y simulación de liquidaciones.

## Solución y mejoras en v4.6
- **Diagnóstico de bloqueo:** El Service Worker anterior (`cache-first` estricto) y la regeneración dinámica del `<select>` podían dejar la app congelada o atrapada en una versión vieja en Android/Chrome.
- **Solución aplicada:**
  1. Desplegable nativo estático de años (`2024` a `2035`, incluyendo **2027**) junto al botón **Todos**, construido directamente sobre la base estable original sin regenerar nodos DOM en cada cambio.
  2. Estrategia **Network-First** en `sw.js` (`ddc-fransalou-v4-6`) para `index.html`, asegurando que las actualizaciones de GitHub Pages se carguen de inmediato sin quedar trabadas en caché, manteniendo el modo 100% offline sin señal.
  3. Botón **⚡ Actualizar App (Limpiar Caché)** dentro de **Ajustes & Datos** para destrabar cualquier caché vieja con un toque sin borrar tus registros guardados.

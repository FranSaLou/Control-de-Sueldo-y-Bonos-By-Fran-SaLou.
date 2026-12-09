# DÍAS DE CAMPO · by Fran SaLou (v4)

Aplicación web progresiva (PWA) 100% offline para el control de días de campo, jornales, bonos BDA y simulación de liquidaciones.

## Novedades de la v4
- Botón **Configuración** en el encabezado que abre un menú desplegable rápido con **Idioma**, **Moneda** (con tipo de cambio cuando no es ARS) y **Tema Visual**.
- Sincronización en tiempo real entre el menú desplegable y la pestaña **Ajustes & Datos**, con guardado persistente en `localStorage` y actualización inmediata de importes, KPIs, tablas, simulador y textos.
- Service Worker (`ddc-fransalou-v4`) actualizado para evitar cachés anteriores.

# DÍAS DE CAMPO & COMISIONES · by Fran SaLou (v5.1)

Aplicación web progresiva (PWA) 100% offline para el control de días de campo, jornales, bonos BDA, simulación paritaria y registro de comisiones por trabajo (2027+).

## Novedades en v5.1 (Corrección integral de sintaxis y estabilidad)
- **Sintaxis JS 100% válida:** Se corrigieron los escapes en `exportCSV()` y `copyWhatsApp()` (`\n` y `\uFEFF`) y las comillas dentro de cadenas HTML generadas en JavaScript (`\"`) para eliminar cualquier `SyntaxError` o bloqueo al abrir la app.
- **Nueva solapa `💼 Comisiones (2027+)`:** Registro de comisiones por trabajo con año, mes de cobro, cliente, trabajo/N.I., fecha, monto base, porcentaje, modalidad (*En Recibo -17%* o *Directo / Neto en mano*), estado, observaciones y vista previa en vivo.
- **Ícono vectorial (`icon.svg`):** Calendario con medalla de liquidación y símbolo `$` en curvas vectoriales.
- **Orden cronológico, validación de fechas y respaldo completo:** Incluye comisiones en KPIs, CSV, WhatsApp y Backup JSON.

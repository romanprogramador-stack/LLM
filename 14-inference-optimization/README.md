# Optimización de inferencia

La inferencia ejecuta un modelo ya entrenado. La optimización intenta reducir latencia, memoria o coste manteniendo calidad aceptable.

- **KV cache:** conserva claves y valores de atención ya calculados.
- **Batching:** agrupa solicitudes para aprovechar el hardware.
- **Cuantización:** usa menor precisión numérica para reducir memoria y, según el hardware, acelerar operaciones.
- **Optimización de kernels:** mejora operaciones matemáticas frecuentes.

Cada técnica tiene compromisos de calidad, memoria y compatibilidad.
# Arquitectura del modelo

Una arquitectura generativa habitual contiene una tabla de embeddings, información posicional, una pila de bloques Transformer, normalización final y una proyección al vocabulario.

Los modelos decoder-only usan atención causal: cada posición atiende al contexto anterior y a sí misma. La configuración incluye número de capas, dimensión oculta, cabezas de atención y tamaño del vocabulario. Más parámetros no garantizan automáticamente mejores resultados.
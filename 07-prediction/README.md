# Predicción: logits y probabilidades

La última capa produce **logits**, puntuaciones sin normalizar para cada token del vocabulario. Softmax puede convertirlas en una distribución:

`P(token_i) = exp(logit_i) / Σ_j exp(logit_j)`

En generación causal se suele usar la distribución de la última posición para decidir qué token añadir a la secuencia.
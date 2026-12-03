# Fundamentos de los LLM

Un Large Language Model es una red neuronal entrenada para modelar secuencias de tokens. Aprende patrones y relaciones a partir de datos.

- **Parámetros:** números aprendidos durante el entrenamiento.
- **Contexto:** tokens disponibles para condicionar una predicción.
- **Token:** unidad de texto procesada por el modelo.
- **Entrenamiento:** ajuste de parámetros mediante ejemplos.
- **Inferencia:** ejecución del modelo ya entrenado.

En un LLM generativo típico, el modelo calcula una distribución para el siguiente token. Un algoritmo selecciona un token y el proceso se repite. Puede cometer errores, reflejar sesgos o carecer de información actualizada.
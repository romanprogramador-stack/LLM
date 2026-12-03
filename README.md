# LLM — Documentación en español

Guía del funcionamiento de un modelo de lenguaje grande, desde el mensaje de entrada hasta la respuesta.

## Flujo de inferencia

`Entrada → preprocesamiento → tokenizador → IDs → embeddings → Transformer → logits → decodificación → generación autoregresiva → detokenización → salida`.

## Etapas

1. `00-fundamentals`: conceptos básicos.
2. `01-user-input`: mensajes, roles y contexto.
3. `02-preprocessing`: preparación de entradas.
4. `03-tokenizer`: tokens, vocabulario, BPE e IDs.
5. `04-embeddings`: vectores e información posicional.
6. `05-transformer`: atención, Q/K/V y bloques.
7. `06-model-architecture`: estructura de la red.
8. `07-prediction`: logits y probabilidades.
9. `08-decoding`: greedy, temperatura, top-k y top-p.
10. `09-text-generation`: generación token a token.
11. `10-output`: detokenización y respuesta.
12. `11-training`: entrenamiento y pérdida.
13. `12-fine-tuning`: ajuste fino.
14. `13-evaluation`: evaluación y pruebas.
15. `14-inference-optimization`: KV cache y cuantización.
16. `15-deployment`: publicación y monitorización.
17. `16-glossary`: glosario.

**Entrenamiento** aprende los parámetros; **inferencia** utiliza esos parámetros para generar resultados. La fluidez de una respuesta no garantiza que sea correcta.
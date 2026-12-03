# Generación autoregresiva

En generación autoregresiva el modelo predice un token, lo añade al contexto y vuelve a ejecutarse para predecir el siguiente.

`contexto → modelo → logits → decodificador → token → contexto actualizado`

El proceso termina al generar un token de parada, alcanzar el máximo configurado o cumplir una condición de la aplicación. Cada token generado condiciona los siguientes.
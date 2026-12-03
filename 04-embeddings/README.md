# Embeddings y posiciones

Una matriz de embeddings transforma cada ID de token en un vector numérico. Si el vocabulario tiene V elementos y la dimensión oculta es d, la matriz puede tener forma V × d.

El modelo también necesita información sobre el orden. Puede usar embeddings posicionales, codificaciones rotatorias u otros métodos. El resultado es una secuencia de vectores que procesan las capas Transformer.
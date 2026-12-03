# Tokenizador

El tokenizador convierte texto en tokens y cada token en un ID entero. El vocabulario es el conjunto de tokens que reconoce.

Una palabra puede ser un token o dividirse en fragmentos; espacios y signos también pueden formar parte de ellos. BPE (Byte Pair Encoding) construye unidades frecuentes combinando fragmentos. Otros modelos usan variantes distintas.

Los tokens especiales pueden marcar inicio, fin o separación. Cada tokenizador tiene IDs propios: los números de un ejemplo no se pueden trasladar a otro modelo. La tokenización afecta al coste y al límite de contexto.
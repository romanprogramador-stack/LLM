# Decodificación

La decodificación selecciona el siguiente token a partir de los logits o probabilidades.

- **Greedy:** elige la puntuación más alta.
- **Temperature:** baja concentra la distribución; alta la hace más dispersa.
- **Top-k:** limita candidatos a los k más probables.
- **Top-p:** conserva el conjunto mínimo cuya probabilidad acumulada alcanza p.

Estos métodos cambian la variabilidad, no el conocimiento aprendido. Más aleatoriedad no significa más exactitud.
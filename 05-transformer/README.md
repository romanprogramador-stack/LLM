# Transformer y atención

El Transformer combina mecanismos de atención y redes feed-forward.

En atención se calculan proyecciones:
- **Query (Q):** información que una posición busca.
- **Key (K):** información que ofrece cada posición.
- **Value (V):** contenido que se combina.

Fórmula habitual: `Attention(Q,K,V) = softmax(QKᵀ / √dₖ)V`.

La atención multi-cabeza ejecuta varias proyecciones en paralelo. Los bloques suelen incluir atención, conexiones residuales, normalización y una red feed-forward. En modelos causales se enmascaran posiciones futuras.
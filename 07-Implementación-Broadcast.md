# 7. Implementación Broadcast

## Concepto
Broadcast distribuye un mismo mensaje a varios destinatarios interesados. En UniNotify se utilizará un exchange RabbitMQ de tipo Fanout.

## Configuración propuesta

| Elemento | Nombre |
|---|---|
| Exchange | `uninotify.exchange` |
| Tipo | `fanout` |
| Cola 1 | `uninotify.queue.consumer1` |
| Cola 2 | `uninotify.queue.consumer2` |
| Consumidor 1 | `consumer-1` |
| Consumidor 2 | `consumer-2` |

## Funcionamiento
1. El servidor publica un evento en `uninotify.exchange`.
2. RabbitMQ distribuye una copia a cada cola vinculada.
3. El consumidor 1 procesa el mensaje de su cola.
4. El consumidor 2 procesa el mensaje de su cola.
5. Cada consumidor registra la recepción.

## ¿Por qué dos colas?
Si dos consumidores comparten una misma cola, los mensajes pueden repartirse entre ellos. Para demostrar que ambos reciben cada evento, cada consumidor debe tener una cola independiente vinculada al mismo exchange Fanout.

## Evidencia esperada
Al publicar un único evento con identificador único, la consulta de recepciones deberá mostrar el mismo identificador asociado a `consumer-1` y `consumer-2`.

## Tratamiento de fallos
Se definirán confirmaciones de publicación, acknowledgements de consumidores, reintentos y registro de errores. La configuración concreta se validará durante la implementación.

# 11. Pruebas y evidencias

## Estado
Las pruebas están planificadas, pero no se reportan resultados hasta que se ejecuten sobre una versión funcional.

## Pruebas CQRS
- Crear un comunicado mediante Command.
- Consultar mediante Query.
- Actualizar y eliminar un registro.
- Comprobar que las Queries no modifican datos.

## Pruebas Broadcast
- Publicar un evento único.
- Comprobar que el consumidor 1 lo recibe.
- Comprobar que el consumidor 2 recibe el mismo identificador.
- Consultar los registros de recepción.

## Pruebas de integración
- Cliente conectado al servidor.
- Servidor conectado a PostgreSQL.
- Servidor conectado a RabbitMQ.
- Consumidores conectados al broker.
- Flujo completo desde la creación hasta la recepción.

## Evidencias que se recopilarán
- Capturas de la interfaz.
- Registros de las terminales de ambos consumidores.
- Respuestas HTTP.
- Panel de RabbitMQ.
- Consultas SQL de eventos y recepciones.

No se deben incluir capturas simuladas ni afirmar que una prueba fue exitosa sin ejecutarla.

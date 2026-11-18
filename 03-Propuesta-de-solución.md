# 3. Propuesta de solución

## Caso de uso
Sistema de notificaciones institucionales para administrar comunicados sobre actividades académicas, eventos, cambios de horario y avisos de mantenimiento.

## Funcionamiento
1. El administrador registra o modifica un comunicado desde Java Swing.
2. El cliente envía una solicitud HTTP al servidor.
3. El servidor valida la información y procesa un Command.
4. PostgreSQL almacena la información.
5. Una vez confirmada la operación, el servidor publica el evento en RabbitMQ.
6. RabbitMQ distribuye el mensaje mediante Fanout a dos colas.
7. Los consumidores procesan el evento de forma independiente.
8. El cliente consulta el historial mediante una Query.

## Beneficios esperados
- Administración centralizada de comunicados.
- Separación de lectura y escritura.
- Desacoplamiento entre productor y consumidores.
- Distribución de eventos a múltiples procesos.
- Evidencia verificable de recepción por consumidor.

## Alcance inicial
No se incluyen aplicaciones móviles, correo, SMS, roles avanzados ni microservicios complejos.

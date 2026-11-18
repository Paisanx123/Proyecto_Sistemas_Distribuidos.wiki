# 12. Conclusiones

El diseño de UniNotify propone una solución académica para administrar comunicados institucionales y distribuir eventos a múltiples consumidores.

La separación CQRS permitirá distinguir las operaciones de escritura de las consultas. RabbitMQ, mediante un exchange Fanout y colas independientes, permitirá demostrar la distribución de un mismo evento a dos consumidores.

La utilización de PostgreSQL y RabbitMQ como servicios cloud reduce la instalación de infraestructura local en los equipos del laboratorio. Los programas Java se ejecutarán como procesos independientes en un computador Windows 11.

La propuesta establece la base para continuar con el diseño detallado, la implementación y las pruebas. El cumplimiento de los requerimientos deberá demostrarse mediante evidencias reales.

## Limitaciones identificadas
- Dependencia de Internet y disponibilidad de proveedores.
- Límites de los planes cloud.
- La publicación en RabbitMQ no forma parte de la misma transacción PostgreSQL.
- Se requiere implementar mecanismos de recuperación y control de duplicados.

## Mejoras futuras
- Patrón Transactional Outbox.
- Autenticación y autorización.
- Más tipos de consumidores.
- Filtros y búsqueda avanzada.
- Métricas y monitoreo.

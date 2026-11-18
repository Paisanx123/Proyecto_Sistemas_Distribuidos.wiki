# 4. Selección tecnológica

| Tecnología | Función | Justificación |
|---|---|---|
| Java 17 | Lenguaje principal | Versión LTS y base común de los programas. |
| Spring Boot 3.x | Servidor | Facilita API REST e integración con persistencia y mensajería. |
| Java Swing | Cliente | Interfaz de escritorio. |
| RabbitMQ | Broker | Intermediario de mensajes. |
| Exchange Fanout | Broadcast | Distribuye mensajes a todas las colas vinculadas. |
| PostgreSQL | Base de datos | Persistencia relacional. |
| Neon | PostgreSQL cloud | Servicio administrado en la nube. |
| CloudAMQP | RabbitMQ cloud | Broker administrado, sin instalación local de Erlang/RabbitMQ. |
| Maven | Dependencias | Compilación y administración de módulos. |
| Git/GitHub | Versionamiento | Control de cambios y publicación del código. |
| GitHub Wiki | Documentación | Manual técnico y de usuario. |

## Decisiones de despliegue
Cliente, servidor y dos consumidores se ejecutarán como procesos independientes en un mismo computador Windows 11. PostgreSQL y RabbitMQ estarán alojados en la nube.

Los planes, límites, regiones y protocolos disponibles deberán verificarse al crear las cuentas. No se asume que un plan gratuito tenga disponibilidad o cuotas permanentes.

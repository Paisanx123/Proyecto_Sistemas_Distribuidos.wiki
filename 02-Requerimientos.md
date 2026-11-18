# 2. Requerimientos

## Requerimientos funcionales

| ID | Descripción |
|---|---|
| RF-01 | Registrar comunicados con título, contenido y categoría. |
| RF-02 | Consultar todos los comunicados. |
| RF-03 | Consultar un comunicado por identificador. |
| RF-04 | Actualizar un comunicado existente. |
| RF-05 | Eliminar o desactivar un comunicado según la regla definida. |
| RF-06 | Generar eventos cuando una operación definida finalice correctamente. |
| RF-07 | Publicar eventos en un exchange Fanout. |
| RF-08 | Distribuir eventos a todas las colas vinculadas. |
| RF-09 | Disponer de al menos dos consumidores independientes. |
| RF-10 | Procesar y registrar recepciones por consumidor. |
| RF-11 | Consultar historial de eventos y notificaciones. |
| RF-12 | Informar estado de conexión y errores en el cliente. |

## Requerimientos no funcionales

- RNF-01: compatibilidad con Windows 11.
- RNF-02: Java 17 como versión base.
- RNF-03: cliente y servidor independientes.
- RNF-04: comunicación cliente-servidor mediante HTTP/REST.
- RNF-05: PostgreSQL alojado en la nube.
- RNF-06: RabbitMQ alojado en la nube.
- RNF-07: credenciales fuera del repositorio.
- RNF-08: código modular y comprensible.
- RNF-09: no depender obligatoriamente de Docker ni WSL.
- RNF-10: registrar errores relevantes.

## Requerimientos técnicos
JDK 17, Maven Wrapper, Git, conexión a Internet, credenciales cloud y acceso de red a los servicios configurados.

## Actores
Administrador, servidor UniNotify, RabbitMQ, PostgreSQL, consumidor 1 y consumidor 2.

**Estado:** requerimientos propuestos, sujetos a validación durante las pruebas.

# 5. Arquitectura

## Componentes
- **Cliente Swing:** interfaz de administración; consume la API REST.
- **Servidor Spring Boot:** API, validaciones, lógica de negocio, CQRS, acceso a PostgreSQL y publicación de eventos.
- **Consumidor 1:** proceso Java independiente conectado a su propia cola.
- **Consumidor 2:** proceso Java independiente conectado a su propia cola.
- **PostgreSQL en Neon:** almacena comunicados, eventos y recepciones.
- **RabbitMQ en CloudAMQP:** recibe y distribuye eventos.

## Vista lógica

```text
[Cliente Swing]
      |
   HTTP/REST
      |
[Servidor Spring Boot] ---- JDBC ---- [PostgreSQL cloud]
      |
   AMQPS
      |
[Exchange Fanout RabbitMQ]
      |                    |
[Cola consumidor 1]   [Cola consumidor 2]
      |                    |
[Consumidor 1]        [Consumidor 2]
      |                    |
      +---- registra ------+
            recepciones
```

## Despliegue
Los cuatro programas Java se ejecutarán localmente en Windows 11, aunque serán procesos independientes. La base de datos y el broker estarán en la nube.

## Endpoints propuestos

| Método | Ruta | Operación |
|---|---|---|
| POST | `/api/comunicados` | Crear |
| GET | `/api/comunicados` | Listar |
| GET | `/api/comunicados/{id}` | Consultar por ID |
| PUT | `/api/comunicados/{id}` | Actualizar |
| DELETE | `/api/comunicados/{id}` | Eliminar/desactivar |
| GET | `/api/eventos` | Consultar eventos |
| GET | `/api/notificaciones` | Consultar notificaciones |
| GET | `/api/recepciones/{eventoId}` | Consultar recepciones |

Los endpoints son parte del diseño y deberán implementarse y probarse.

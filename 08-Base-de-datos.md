# 8. Base de datos

## Motor y proveedor
Se utilizará PostgreSQL alojado en Neon. La base de datos no será exclusivamente local.

## Modelo inicial

### Tabla `comunicados`
- `id BIGSERIAL PRIMARY KEY`
- `titulo VARCHAR(150) NOT NULL`
- `contenido TEXT NOT NULL`
- `categoria VARCHAR(50) NOT NULL`
- `estado BOOLEAN NOT NULL`
- `fecha_creacion TIMESTAMP`
- `fecha_actualizacion TIMESTAMP`

### Tabla `eventos`
- `id BIGSERIAL PRIMARY KEY`
- `comunicado_id BIGINT`
- `tipo_evento VARCHAR(50) NOT NULL`
- `mensaje TEXT`
- `fecha_evento TIMESTAMP`

### Tabla `recepciones`
- `id BIGSERIAL PRIMARY KEY`
- `evento_id BIGINT NOT NULL`
- `consumidor VARCHAR(50) NOT NULL`
- `fecha_recepcion TIMESTAMP`
- `estado VARCHAR(30) NOT NULL`

## Relaciones
Un comunicado puede originar varios eventos. Un evento puede tener varias recepciones, una por consumidor.

## Restricciones previstas
- Claves primarias.
- Claves foráneas.
- Restricción única compuesta (`evento_id`, `consumidor`).
- Índices según las consultas de historial.

## Conexión
La cadena JDBC, usuario y contraseña se configurarán mediante variables de entorno. No se publicarán credenciales en GitHub.

**Pendiente:** elaborar el script SQL definitivo y comprobar la conexión real.

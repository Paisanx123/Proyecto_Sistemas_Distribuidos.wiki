# 6. Implementación CQRS

CQRS (Command Query Responsibility Segregation) separa las operaciones que modifican el estado de aquellas que consultan información.

## Commands
- CrearComunicado.
- ActualizarComunicado.
- EliminarComunicado.

Los Commands validan la solicitud y modifican el estado persistido. Cuando corresponda, generan un evento después de confirmar la transacción de escritura.

## Queries
- ListarComunicados.
- BuscarComunicadoPorId.
- ConsultarEventos.
- ConsultarNotificaciones.
- ConsultarRecepcionesPorEvento.

Las Queries consultan información y no deben modificar registros ni producir efectos secundarios.

## Separación
La separación se implementará mediante controladores, servicios y DTO diferenciados. Se utilizará una sola instancia PostgreSQL, con separación lógica de lectura y escritura.

## Consistencia
No se utilizarán dos bases de datos independientes. La separación será de responsabilidades y no de almacenamiento físico.

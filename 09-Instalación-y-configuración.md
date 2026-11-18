# 9. Instalación y configuración

## Entorno objetivo
Windows 11, Java 17 y Maven Wrapper. No se requiere instalar PostgreSQL ni RabbitMQ localmente porque ambos servicios se alojarán en la nube.

## Requisitos
- JDK 17.
- Git.
- Conexión a Internet.
- Credenciales de Neon y CloudAMQP.
- Permiso de red para las conexiones salientes requeridas.

## Preparación
1. Verificar Java con `java -version`.
2. Clonar el repositorio.
3. Configurar variables de entorno.
4. Compilar los módulos mediante `mvnw.cmd`.
5. Iniciar el servidor.
6. Iniciar consumidor 1.
7. Iniciar consumidor 2.
8. Iniciar el cliente Swing.
9. Ejecutar el flujo de prueba.

## Variables previstas
- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`
- `RABBITMQ_HOST`
- `RABBITMQ_PORT`
- `RABBITMQ_USERNAME`
- `RABBITMQ_PASSWORD`
- `RABBITMQ_VHOST`
- `SERVER_PORT`

Los valores reales no deben incluirse en esta Wiki ni en el repositorio.

## Nota
Los comandos definitivos se documentarán después de fijar la estructura Maven y comprobar la configuración real de cada proveedor.

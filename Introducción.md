# 1. Introducción

## Integrantes
- Daniel Alejandro Marulanda Quintero
- Jose Miguel Rodriguez Bohorquez

## Nombre
**UniNotify – Sistema de distribución de notificaciones institucionales mediante CQRS y Broadcast.**

## Descripción
UniNotify se plantea como una aplicación de escritorio para registrar, consultar, actualizar y eliminar comunicados institucionales. Cuando una operación genere un evento, el servidor lo publicará en RabbitMQ para que sea distribuido a múltiples consumidores.

## Problema identificado
La administración dispersa de comunicados puede dificultar la consulta centralizada de información y la distribución de actualizaciones a distintos componentes. Desde el punto de vista técnico, se requiere distribuir un mismo evento sin acoplar al emisor con cada consumidor.

## Justificación
El proyecto permite aplicar programación Java, arquitectura cliente-servidor, persistencia relacional, CQRS y mensajería asíncrona. El caso institucional permite demostrar estos conceptos mediante un flujo concreto.

## Objetivo general
Diseñar e implementar un sistema de distribución de notificaciones institucionales que utilice CQRS para separar escritura y lectura, y RabbitMQ con exchange Fanout para distribuir eventos a múltiples consumidores independientes.

## Objetivos específicos
- Identificar los requerimientos funcionales, no funcionales y técnicos.
- Diseñar una arquitectura cliente-servidor con cliente Swing y API REST.
- Separar Commands y Queries.
- Diseñar el modelo de datos en PostgreSQL.
- Configurar RabbitMQ con exchange Fanout y colas independientes.
- Desarrollar dos consumidores independientes.
- Preparar instalación, ejecución, pruebas y documentación para Windows 11.

## Alcance
La primera versión contempla gestión de comunicados, generación y publicación de eventos, dos consumidores, registro de recepciones y consulta de historial.

## Limitaciones
La solución depende de Internet y de la disponibilidad y límites de los servicios cloud. No contempla inicialmente aplicación móvil, correo/SMS, autenticación empresarial ni infraestructura con Docker o Kubernetes.

**Estado:** documento de diseño; implementación pendiente.

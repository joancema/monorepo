# Proyecto Backend Modular con NestJS

Este monorepo contiene tres proyectos independientes que reutilizan un módulo `domain` con el modelo y la lógica de negocio compartida.

## Estructura

- `domain/`: Módulo compartido con entidades, DTOs y servicios.
- `rest-app/`: Proyecto NestJS con interfaz REST.
- `graphql-app/`: Proyecto NestJS con interfaz GraphQL.
- `websocket-app/`: Proyecto NestJS con WebSocket Gateway.

Cada proyecto debe importar el módulo `domain` para garantizar una arquitectura modular, limpia y reutilizable.

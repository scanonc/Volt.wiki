# Objetivos y Alcance

## Objetivo General

Desarrollar una plataforma web de comercio electrónico para la gestión de productos, inventario, carritos y pedidos, aplicando buenas prácticas de desarrollo de software, principios SOLID, patrones de diseño y una arquitectura que facilite su evolución.

## Objetivos Específicos

- Implementar un catálogo organizado de productos y categorías.
- Gestionar el inventario disponible.
- Administrar carritos de compra.
- Permitir la creación de pedidos a partir del carrito.
- Gestionar direcciones asociadas a los usuarios.
- Exponer las funcionalidades principales mediante una API REST.
- Separar la lógica de negocio de la capa de presentación.
- Implementar un Service Layer para la orquestación de los procesos principales.
- Aplicar los patrones creacionales Builder y Factory.
- Implementar validaciones relacionadas con las reglas del dominio.
- Realizar pruebas automatizadas.
- Diseñar una arquitectura preparada para incorporar funcionalidades de Inteligencia Artificial.

## Alcance actual

La primera entrega contempla:

- 7 clases principales de dominio.
- API REST para catálogo y pedidos.
- Service Layer.
- Patrón Builder.
- Patrón Factory.
- Validaciones de dominio.
- Manejo de errores HTTP.
- Control de inventario.
- Sistema básico de notificaciones.
- Pruebas automatizadas.
- Documentación técnica.

## Funcionalidades implementadas

- Categorías.
- Productos.
- Carritos.
- Elementos del carrito.
- Direcciones como entidad de dominio.
- Pedidos.
- Elementos de pedidos.
- Control de stock.
- Notificaciones de confirmación.
- Panel administrativo de Django.

## Funcionalidades proyectadas

- Endpoint para gestión de direcciones.
- Favoritos.
- Reseñas.
- Asesor virtual.
- Historial de conversaciones.
- Embeddings.
- Búsqueda semántica.
- Ranking de productos.
- Integración con un LLM.

## Limitaciones actuales

La API implementada en esta entrega no expone todavía endpoints para todas las entidades del dominio.

Por ejemplo, `AddressSerializer` ya existe, pero el endpoint para crear y listar direcciones todavía se encuentra pendiente.

De igual manera, el asesor virtual se encuentra en etapa de diseño y no forma parte todavía de la implementación actual.
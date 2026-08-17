# Contexto del Proyecto

## Descripción

Volt es una plataforma web de comercio electrónico orientada a la venta de ropa. Su propósito es proporcionar una experiencia de compra organizada mediante un catálogo de productos, gestión de carritos y creación de pedidos.

El sistema está desarrollado con Django y Django REST Framework y cuenta con una arquitectura que separa las responsabilidades entre la presentación, la lógica de aplicación, el dominio y la infraestructura.

## Problema

Las plataformas de comercio electrónico requieren mecanismos que permitan gestionar de manera organizada productos, categorías, inventario y pedidos.

Además de permitir la compra de productos, existe la oportunidad de mejorar la experiencia del usuario mediante mecanismos que faciliten la búsqueda de prendas según necesidades expresadas en lenguaje natural.

Por esta razón, Volt plantea una arquitectura que permita incorporar posteriormente un asesor virtual de moda basado en Inteligencia Artificial.

## Justificación

El proyecto permite aplicar conceptos de Arquitectura de Software y desarrollo backend, incluyendo:

- Arquitectura por capas.
- Separación de responsabilidades.
- Principios SOLID.
- Service Layer.
- Patrones creacionales.
- Desarrollo de APIs REST.
- Validaciones de dominio.
- Manejo de transacciones.
- Pruebas automatizadas.

Además, la arquitectura permite evolucionar el sistema hacia una solución que incorpore Inteligencia Artificial.

## Propuesta de solución

Volt proporciona un núcleo de comercio electrónico encargado de administrar:

- Categorías.
- Productos.
- Inventario.
- Carritos.
- Elementos del carrito.
- Direcciones.
- Pedidos.
- Elementos de pedidos.
- Notificaciones.

Sobre este núcleo se plantea integrar posteriormente un asesor virtual que utilice un modelo de lenguaje y búsqueda semántica para recomendar productos del catálogo.

## Factor diferencial

El principal factor diferencial proyectado es el asesor virtual de moda.

El usuario podrá expresar necesidades como:

> "Busco una prenda para una ocasión elegante y que no supere determinado precio."

El sistema podrá interpretar la intención de la consulta y buscar productos que cumplan las características solicitadas.

La IA no debe inventar productos. El catálogo de Volt será la fuente de información para obtener datos como nombre, precio, disponibilidad y características del producto.

## Estado actual

En la versión actual se encuentra implementado el núcleo de negocio y la API REST.

El asesor virtual y la búsqueda semántica forman parte de la evolución propuesta del proyecto y todavía no están implementados en el código actual.
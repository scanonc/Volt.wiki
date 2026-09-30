<html>
<body>
<!--StartFragment--><html><head></head><body><h2>1. Matriz de decisión y selección</h2><p>Se utiliza una escala de 1 a 5, donde:</p><p>1 = Bajo<br>2 = Medio-bajo<br>3 = Medio<br>4 = Medio-alto<br>5 = Alto</p>
<img width="901" height="245" alt="image" src="https://github.com/user-attachments/assets/c62442b9-6e91-4f5f-a6e8-711b0e29a7fe" />

<br>

**Productos:**
No requiere modificaciones constantes. Sus operaciones son principalmente consultas y gestión de información. Tiene **alto acoplamiento** con carrito, pedidos e inventario.

**Categorías:**
Su comportamiento es relativamente estable y sus operaciones requieren pocos recursos. Está relacionada directamente con los productos.

**Carrito:**
Puede recibir cambios conforme evolucionen las funcionalidades de compra. Tiene una relación estrecha con productos y pedidos.

**Pedidos:**
Tiene una mayor carga de procesamiento, ya que intervienen productos, carrito, disponibilidad, inventario y dirección. Presenta **alto acoplamiento**.

**Inventario:**
Se actualiza cuando se realizan pedidos y depende directamente de los productos y de las operaciones de compra.

**Direcciones:**
Es una funcionalidad relativamente estable y de bajo consumo de recursos. Está relacionada con los usuarios y los pedidos.

**Notificaciones:**
Puede evolucionar con nuevos tipos de avisos y canales. Su procesamiento puede realizarse de manera independiente y presenta **menor dependencia** de las operaciones centrales de la base de datos.

### 2. Separación técnica

La separación técnica se realizó aplicando el patrón **Strangler**, manteniendo el monolito principal desarrollado en Django y extrayendo la funcionalidad de **Notificaciones** a un microservicio independiente desarrollado en **Flask**.

El sistema principal continúa gestionando las funcionalidades de productos, categorías, carrito, pedidos, inventario y direcciones. La funcionalidad de notificaciones se desacopló para que pueda ejecutarse y evolucionar de manera independiente.

El microservicio de notificaciones se ejecuta en un contenedor independiente mediante **Docker** y expone sus propios endpoints para recibir y procesar las solicitudes relacionadas con las notificaciones.

La comunicación entre Django y el microservicio se realiza mediante solicitudes HTTP. Cuando el monolito necesita generar una notificación, envía la solicitud al servicio de Flask, que se encarga de procesarla.

Finalmente, **Nginx** actúa como punto de entrada y permite enrutar las solicitudes hacia el servicio correspondiente, manteniendo el funcionamiento del monolito mientras la nueva funcionalidad opera como un servicio independiente.

De esta manera, la funcionalidad de Notificaciones queda separada técnicamente del monolito, permitiendo realizar cambios en este módulo sin modificar directamente el núcleo de la aplicación Django.

###3. Nueva arquitectura

<img width="548" height="925" alt="image" src="https://github.com/user-attachments/assets/720bfc3d-69bb-439b-a423-ac412d1c8ed4" />


La nueva arquitectura mantiene el monolito desarrollado en Django y agrega un microservicio independiente desarrollado en Flask para gestionar la funcionalidad de **Notificaciones**.

**Nginx** funciona como punto de entrada y se encarga de enrutar las solicitudes según la ruta solicitada. Las rutas existentes bajo `/api/v1/` continúan siendo atendidas por Django, mientras que la ruta `/api/v2/notifications/` es dirigida al nuevo microservicio Flask.

Django mantiene las funcionalidades principales del sistema, como productos, categorías, carrito, pedidos, inventario y direcciones. Por su parte, Flask se encarga de procesar las solicitudes relacionadas con las notificaciones.

Esta configuración permite que ambos frameworks coexistan dentro de la misma arquitectura y representa la aplicación del **Strangler Pattern**, ya que una funcionalidad del monolito se extrae progresivamente hacia un servicio independiente sin reemplazar todo el sistema de una sola vez.





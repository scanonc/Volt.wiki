# Implementación del Patrón Creacional

## Módulo

**Procesamiento de Pedidos**

---

# Problema

La creación de un pedido implica varias responsabilidades: obtener el carrito del usuario, validar que existan productos, construir el pedido, almacenar la información en la base de datos y enviar una notificación de confirmación.

Si toda esta lógica se implementa directamente en la vista, el código queda altamente acoplado, difícil de mantener y complicado de extender o probar.

Para solucionar este problema se implementó una arquitectura por capas utilizando **Service Layer**, **Builder** y **Factory**, permitiendo separar claramente las responsabilidades del sistema.

---

# Solución Arquitectónica

La solución se divide en cuatro componentes principales.

## View (CreateOrderView)

**Responsabilidades**

- Recibir la petición HTTP.
- Obtener el usuario autenticado.
- Invocar el servicio correspondiente.
- Retornar la respuesta al cliente.

La vista no contiene lógica de negocio; únicamente delega el procesamiento al servicio.

---

## Service Layer (OrderService)

Es el encargado de coordinar todo el flujo de creación del pedido.

**Responsabilidades**

- Obtener el carrito del cliente.
- Validar que existan productos disponibles.
- Construir el pedido utilizando el Builder.
- Registrar los detalles del pedido.
- Guardar la información en la base de datos.
- Vaciar el carrito después de completar la compra.
- Solicitar el envío de una notificación mediante la Factory.

Toda la lógica de negocio reside en esta capa.

---

## Builder (OrderBuilder)

El patrón Builder permite construir un objeto `Order` de manera gradual y asegurando que sea válido antes de persistirlo.

**Responsabilidades**

- Asignar el cliente.
- Calcular el total del pedido.
- Definir el estado inicial.
- Validar la información requerida.
- Retornar un objeto `Order` completamente construido.

Este patrón evita la creación de objetos incompletos o inconsistentes.

---

## Factory (NotificationFactory)

Su responsabilidad es decidir qué implementación de notificación utilizar según el entorno de ejecución.

Por ejemplo:

- **Desarrollo** → `ConsoleNotification`
- **Producción** → `EmailNotification`

De esta forma, el servicio de pedidos no depende de una implementación concreta.

---

# Diagrama de Clases

```mermaid
classDiagram

class User{
    -id
    -email
    -password
    -lastLogin
    +getSession()
}

class Customer{
    -name
    -billingAddress
    -shippingAddress
    +signUp()
    +login()
}

class ShoppingCart{
    -id
    +addProduct()
    +removeProduct()
    +checkout()
}

class Order{
    -id
    -status
    -total
    -createdAt
}

class OrderDetail{
    -shippingAddress
    -billingAddress
    -shippingType
    -shippingCost
}

class CreateOrderView{
    +post(request)
}

class OrderService{
    +createOrder(user)
}

class OrderBuilder{
    +setCustomer()
    +setTotal()
    +setStatus()
    +build()
}

class NotificationFactory{
    +getNotification()
}

class Notification{
<<interface>>
    +sendConfirmation(order)
}

class ConsoleNotification

class EmailNotification

User <|-- Customer

Customer "1" *-- "0..*" ShoppingCart
Customer "1" *-- "0..*" Order
Order "1" *-- "1" OrderDetail

CreateOrderView --> OrderService : uses
OrderService --> OrderBuilder : uses
OrderService --> NotificationFactory : uses

OrderBuilder --> Order : builds

NotificationFactory --> Notification : creates

Notification <|.. ConsoleNotification
Notification <|.. EmailNotification
```

---

# Flujo de la Arquitectura

```text
Usuario
    │
    ▼
CreateOrderView
    │
    ▼
OrderService
    │
 ┌──┴───────────────┐
 ▼                  ▼
OrderBuilder   NotificationFactory
     │                  │
     ▼                  ▼
   Order          Notification
     │
     ▼
Base de Datos
```

---

# Justificación de las decisiones de diseño

## Arquitectura por capas

Se implementó una arquitectura por capas para desacoplar la lógica del procesamiento de pedidos.

La vista únicamente recibe la solicitud HTTP y delega toda la lógica de negocio al servicio correspondiente, mientras que las demás capas se encargan de construir el pedido, administrar las reglas del negocio y gestionar las dependencias externas.

Esta organización mejora la mantenibilidad del sistema y facilita futuras extensiones.

---

## Service Layer

Se creó la clase `OrderService` como responsable de coordinar todo el caso de uso relacionado con la creación de pedidos.

Esta capa concentra toda la lógica de negocio, incluyendo las validaciones, la construcción del pedido, el almacenamiento de la información y el envío de la notificación.

### Beneficios

- Bajo acoplamiento.
- Mayor reutilización del código.
- Separación entre presentación y lógica del negocio.
- Facilita las pruebas unitarias.
- Mayor facilidad de mantenimiento.

---

## Builder

Se implementó `OrderBuilder` para construir el objeto `Order` paso a paso antes de almacenarlo.

Este patrón permite garantizar que el pedido siempre contenga toda la información requerida antes de ser persistido.

### Beneficios

- Evita crear objetos inválidos.
- Facilita agregar nuevos atributos al pedido.
- Reduce la complejidad del servicio.
- Implementa una construcción progresiva mediante Fluent Interface.

---

## Factory

Se implementó `NotificationFactory` con el objetivo de desacoplar el mecanismo de notificaciones del resto de la aplicación.

La Factory decide automáticamente qué implementación utilizar según el entorno de ejecución, evitando dependencias directas dentro del servicio.

### Beneficios

- Fácil incorporación de nuevos canales de notificación.
- Bajo acoplamiento entre componentes.
- Mayor flexibilidad para cambiar implementaciones.
- Mejor mantenibilidad.

---

## Aplicación de SOLID

### Single Responsibility Principle (SRP)

Cada clase posee una única responsabilidad.

- **CreateOrderView** recibe la petición HTTP.
- **OrderService** coordina el flujo del negocio.
- **OrderBuilder** construye el pedido.
- **NotificationFactory** crea el notificador adecuado.
- **Notification** envía la confirmación correspondiente.

---

### Open/Closed Principle (OCP)

El diseño permite agregar nuevos mecanismos de notificación sin modificar la implementación de `OrderService`.

Únicamente es necesario crear una nueva implementación de `Notification` y actualizar la Factory.

---

### Dependency Inversion Principle (DIP)

`OrderService` depende de la abstracción `Notification` y no de implementaciones concretas como `ConsoleNotification` o `EmailNotification`.

Esto reduce el acoplamiento entre componentes y facilita las pruebas del sistema.

---

# Organización de la solución

```text
store/
│
├── views.py                 # Capa de Presentación
├── services.py              # Capa de Aplicación
│
├── domain/
│   └── builders.py          # Builder
│
└── infra/
    ├── factory.py           # NotificationFactory
    └── notifications.py     # Implementaciones de Notification
```

Cada capa posee una única responsabilidad y depende únicamente de la capa inmediatamente inferior.

---

# Beneficios obtenidos

- Arquitectura desacoplada.
- Separación clara entre presentación, aplicación, dominio e infraestructura.
- Código más mantenible y reutilizable.
- Mayor facilidad para agregar nuevas funcionalidades.
- Construcción segura de objetos mediante Builder.
- Desacoplamiento de las notificaciones utilizando Factory.
- Mejor soporte para pruebas unitarias.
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

### 3. Nueva arquitectura

<img width="548" height="925" alt="image" src="https://github.com/user-attachments/assets/720bfc3d-69bb-439b-a423-ac412d1c8ed4" />


## Orquestación del tráfico con Nginx

Nginx se utiliza como punto de entrada de la aplicación y se encarga de enrutar las solicitudes hacia el servicio correspondiente. Las rutas existentes de la API (`/api/v1/`) continúan siendo atendidas por Django, mientras que la nueva ruta `/api/v2/notifications/` es dirigida al microservicio de notificaciones desarrollado en Flask.

La configuración utilizada es la siguiente:

```nginx
events {}

http {
    include /etc/nginx/mime.types;

    server {
        listen 80;
        client_max_body_size 1m;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        location = /api/v2/notifications {
            return 308 /api/v2/notifications/;
        }

        location /api/v2/notifications/ {
            proxy_pass http://notifications:5000;
        }

        location /api/v1/ {
            proxy_pass http://django:8000;
        }

        location /static/ {
            alias /static/;
        }

        location / {
            proxy_pass http://django:8000;
        }
    }
}
```

Con esta configuración, Nginx permite que ambos frameworks coexistan dentro de la misma arquitectura:

* `/api/v1/` → Django.
* `/api/v2/notifications/` → Flask.
* `/static/` → Archivos estáticos.
* Las demás rutas → Django.

### Captura del MicroServicio

<img width="1033" height="576" alt="image" src="https://github.com/user-attachments/assets/2c3f3fb9-b24c-4303-81ba-7c742048c6c4" />






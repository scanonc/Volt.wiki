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

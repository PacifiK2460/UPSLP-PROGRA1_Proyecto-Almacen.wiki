# Manual de Usuario

* Objetivo
* Definiciones
* Requerimientos del Sistema
  * Pantalla Principal
  * Consulta de Almacén
    * Sumado de Existentes
    * Establecimiento de Existentes
    * Agregado de Producto
  * Actualización de Almacén
  * Registro de Pedidos
  * Consulta de Peddidos
  * Registro de Entregas
  * Modificación de estado de Entrega
  * Salida del Sistema
* Creditos

***
## Objetivo
Que el alumno aplique los conocimientos básicos de programación estructurada para el desarrollo de una aplicación que solucione una situación real.

## Requerimientos del Sistema
Sistema Operativo GNU / Linux, (La versión para MS Windows esta en desarrollo).

## Pantalla Principal
![Pantalla Principal](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/pantalla_principal.png)

![Pantalla Principal](https://github.com/PacifiK2460/UPSLP-PROGRA1_Proyecto-Almacen/blob/master/docs/imgs/main-final.svg)

Despues de avanzar de la _splash screen_ (usando cualquier tecla), el usuario es recibido con un menu cuyas iteraciones son descritas bajo el concepto de la opción. En cada faceta, en la parte superior el usuario va a encontrar la ruta de la opción, en la parte inferior va a encontrar indicación / _hints_ que podrá usar con el teclado, ademas de demas información util.

El movimiento entre este menu es intuitivo, como es descrito en la parte inferior, el usuario usará las teclas _flechas_ para seleccionar la opción y tendra que precionar _enter_ para ejecutar la orden. La opción actual se ve resaltada con un color distinto al resto.

## Consulta de Almacén

![Pantalla Principal](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/consulta_de_almacen.png)

En este aparte el usuario encontrará un listado de todos los productos almacenados en memoria en una tabla, al precionar cualquier tecla, el usuario es regresado a la pantalla principal.

### Sumado de Existentes
En esta sección, le es mostrado un listado de los productos de manera compacta, misma que el usuario usara como guía para la selección del producto a mostrar:

![Tabla compacta de Productos](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/sumado_de_existentes1.png)

En la siguiente faceta el usuario es preuntado el ID del producto a seleccionar:

![Input](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/sumado_de_existentes2.png)

Y consecutivamente se le preuntará la cantidad a sumar:

![Input](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/sumado_de_existentes3.png)

### Establecimiento de Existentes
En esta sección, le es mostrado un listado de los productos de manera compacta, misma que el usuario usara como guía para la selección del producto a mostrar:

![Tabla compacta de Productos](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/sumado_de_existentes1.png)

En la siguiente faceta el usuario es preuntado el ID del producto a seleccionar:

![Input](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/sumado_de_existentes2.png)

Y consecutivamente se le preuntará la cantidad a establecer:

![Input](https://github.com/PacifiK2460/PROYECTO/blob/beta/docs/imgs/sumado_de_existentes3.png)

### Agregado de Productos
En esta sección el usuario tendra que escribir el nombre de un producto nuevo, asi como su precío, existencia inicial en almacen y estante.

## Registro de Pedidos
En esta sección, el usuario es preguntado la siguiente información acerca del cliente a registrar:
1. Nombre del Cliente
2. Numero de Telefono del Cliente
3. Correo electronico del Cliente

E indefinidamente (a menos que el usuario decida terminar):

4. ID del producto a Agregar a la cesta del Cliente
5. Cantidad del producto seleccionado a agregar.

## Consulta de Peddidos
Se mostrará un lista de todos los Pedidos, se mostrara conforme se fueron agregando.

## Registro de Entregas
Se le pedira al usuario el ID del pedido a procesar, este pedido se marcara como entregado y las cantidades respectivas de la cesta del Cliente seran restadas de la existencia actual del Almacen de Productos.

## Modificación de estado de Entrega
Se le pedirá al usuario el ID del pedido de procesar, donde este pedido cambiará a Cancelado si esta Activo y viceversa, si esta Entregado no se hara ningun cambio.

## Salida del Sistema
Cierra todas las bases de datos y finaliza la sesión
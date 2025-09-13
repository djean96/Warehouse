# Historias de usuario

Este documento contiene las historias técnicas del sistema de bodegas **hello-warehouse-api** desde la perspectiva de un desarrollador que interactúa con ella mediante solicitudes HTTP. Las historias se han simplificado para centrarse en escenarios básicos, con ejemplos de entrada y salida esperada.


## **TS01: Consultar stock mediante solicitud GET**  

**Como desarrollador**, quiero consultar el stock actual de un producto proporcionando un identificador único, para poder conocer la cantidad disponible en bodega.

###  Criterios de aceptación

- **Escenario 1: Producto existente**
	- **Dado que** un producto con ID 123 existe en la base de datos con cantidad 50,  
	- **Cuando** el desarrollador solicita el stock a través de GET, 
	- **Luego** recibe una respuesta con el ID del producto y la cantidad 50.

- **Escenario 2: Producto inexistente**
	- **Dado que** el producto con ID 999 no existe,  
	- **Cuando** el desarrollador solicita el stock a través de GET,  
	- **Luego** recibe una respuesta con mensaje "Producto no encontrado".
	
________________________________________
## **TS02: Registrar entrada de productos mediante solicitud POST**

Como desarrollador, quiero registrar la entrada de un producto especificando ID y cantidad, para mantener actualizado el inventario de bodega.

###  Criterios de aceptación
- **Escenario 1: Entrada válida**
	- **Dado que** el producto con ID 123 existe,
	- **Cuando** el desarrollador envía una entrada de 20 unidades,
	- **Luego** recibe una confirmación con el nuevo stock actualizado (70).
- **Escenario 2: Producto inexistente**
	- **Dado que** el producto con ID 999 no existe,
	- **Cuando** el desarrollador intenta registrar la entrada,
	- **Luego** recibe una respuesta con mensaje "Producto no encontrado".
________________________________________
## **TS03: Registrar salida de productos mediante solicitud POST**
Como desarrollador, quiero registrar la salida de un producto especificando ID y cantidad, para poder reflejar las ventas o consumos en la bodega.

### Criterios de aceptación
- **Escenario 1: Salida válida**
	- **Dado que** el producto con ID 123 existe con stock 70,
	- **Cuando** el desarrollador solicita una salida de 10 unidades,
	- **Luego** recibe confirmación con el nuevo stock (60).
- **Escenario 2: Stock insuficiente**
	- **Dado que** el producto con ID 123 existe con stock 5,
	- **Cuando** el desarrollador solicita una salida de 10 unidades,
	- **Luego** recibe respuesta con mensaje "Stock insuficiente".
________________________________________
## **TS04: Consultar historial de movimientos mediante solicitud GET**
Como desarrollador, quiero obtener un historial de entradas y salidas de un producto, para poder auditar los movimientos en la bodega.

### Criterios de aceptación
- **Escenario 1: Producto con movimientos registrados**
	- **Dado que** el producto con ID 123 tiene entradas y salidas,
	- **Cuando** el desarrollador solicita el historial,
	- **Luego** recibe una lista con las fechas, tipo de movimiento (entrada/salida) y cantidades.
- **Escenario 2: Producto sin movimientos**
	- **Dado que** el producto con ID 456 existe, pero sin movimientos,
	- **Cuando** el desarrollador solicita el historial,
	- **Luego** recibe una lista vacía con mensaje "Sin movimientos registrados".
________________________________________

## **TS05: Registrar entrada de productos nuevos mediante solicitud POST**
Como desarrollador, quiero registrar la entrada de un producto especificando ID y cantidad, para mantener actualizado el inventario de bodega.

### Criterios de aceptación
- **Escenario 1: Producto inexistente**
	- **Dado que** el producto con ID 999 no existe,
	- **Cuando** el desarrollador intenta registrar la entrada,
	- **Luego** recibe una respuesta con mensaje "Registrar nuevo producto".
- **Escenario 2: Producto existente**
	- **Dado que** el producto con ID 123 existe,
	- **Cuando** el desarrollador intenta registrar la entrada,
	- **Luego** recibe una respuesta con mensaje "Producto existente. Quieres duplicar entrada".


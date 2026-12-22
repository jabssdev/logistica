# Mapa de dominios

Un dominio es un área del negocio con sus propios datos y reglas. Este mapa define quién es dueño de cada cosa y cómo se comunican las áreas. Desarrolla el [ADR 0001](../adr/0001-monolito-modular.md).

## Dominios

| Dominio       | Es dueño de                                                      |
| ------------- | ---------------------------------------------------------------- |
| **Identity**  | Usuarios, roles y permisos                                       |
| **Sales**     | Clientes, rutas, tarifas, cotizaciones, órdenes y CRM            |
| **Shipping**  | Envíos, seguimiento, despachos, pruebas de entrega e incidencias |
| **Fleet**     | Vehículos, conductores, mantenimiento y combustible              |
| **Warehouse** | Almacenes, inventario y recepciones                              |
| **Finance**   | Facturas, cobros, proveedores y gastos                           |

Reportes, auditoría, documentos, datos de la empresa y asistente de IA dan soporte a varios dominios. Se diseñarán en su fase correspondiente.

## Qué significa ser dueño

Solo el dueño crea y modifica sus datos y decide sus reglas. Los demás dominios pueden guardar una referencia, como `customer_id`, y consultar lo que necesiten.

Por ejemplo, Sales es dueño de los clientes porque allí se registran y se acuerdan sus condiciones comerciales. Shipping, Warehouse y Finance los usan, pero no los modifican.

## Dependencias

La flecha significa «conoce a». No debe haber ciclos: si dos dominios se conocen mutuamente, no se pueden entender ni cambiar por separado.

```mermaid
flowchart LR
    Shipping --> Sales
    Shipping --> Fleet
    Warehouse --> Sales
    Warehouse --> Shipping
    Finance --> Sales
    Finance --> Shipping
    Finance --> Fleet
```

Todos pueden conocer a Identity, que no depende de ningún otro.

## Comunicación

- **Llamada directa a una Action:** cuando quien llama necesita la respuesta o la operación puede ser rechazada.
- **Evento:** cuando algo ya ocurrió y otros dominios pueden reaccionar.

| Situación            | Mecanismo                              | Resultado                                                                      |
| -------------------- | -------------------------------------- | ------------------------------------------------------------------------------ |
| Se aprueba una orden | Evento `OrderApproved` de Sales        | Shipping crea el envío                                                         |
| Sale un despacho     | Shipping llama a una Action de Fleet   | Fleet asigna vehículo y conductor, o rechaza la salida si no están disponibles |
| Termina un despacho  | Evento `DispatchCompleted` de Shipping | Fleet libera el vehículo y el conductor                                        |
| Se entrega un envío  | Evento `ShipmentDelivered` de Shipping | Finance permite facturarlo                                                     |

## Reglas acordadas

1. **Un envío solo se entrega con una prueba:** el nombre de quien recibe y una firma o una foto. Existe un único caso de uso para marcarlo como entregado.
2. **Solo se factura un envío entregado.** Cada envío tiene como máximo una factura vigente. El cobro anticipado queda fuera del alcance.
3. **La disponibilidad del vehículo y del conductor depende del despacho, no de cada envío.** Un vehículo transporta varios envíos, y entregar uno no lo libera.

## Pendiente de definir

- Los estados de cada envío y despacho, y las transiciones permitidas.
- Cuándo termina un despacho si algún envío no se pudo entregar.
- La estructura de carpetas, que tendrá su propio ADR.

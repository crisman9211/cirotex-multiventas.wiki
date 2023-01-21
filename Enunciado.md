
# PRUEBA TÉCNICA MULTIVENTAS

Una importante empresa multinacional de ventas desea realizar una tienda virtual interna para sus
empleados, con una usabilidad muy intuitiva para ellos, ya que no quieren gastar tiempo en
capacitar a los empleados de cómo se debe utilizar la página. Los criterios de aceptación que
solicita la empresa son los siguientes:
- CA0: Cada producto debe tener 1 imagen, una descripción breve del producto y la cantidad que se
encuentra disponible en el stock.
- CA1: Se debe listar N cantidad de productos que se encuentren disponibles en el stock.
- CA2: Se debe restar al total del producto la cantidad que el usuario que desea comprar.
- CA3: Se debe permitir la eliminación de los productos que tiene el usuario adicionado.

> Para los casos 0,1,2 y 3 solo podrán ser vistos por el Administrador, por lo que se pide asegurar la
> API y la pagina para que ninguna persona pueda acceder a esta información.

- CA4: debe existir una página donde los usuarios podrán realizar la compra de los productos, estos
deben registrarse antes de realizar la compra.
- CA5: una vez se realice la compra debe presentarle al usuario la factura de la compra, con la fecha
y productos comprados con sus totales y valor total de la compra.

## Restricciones para el desarrollo:

1. FrontEnd = React

2. Backend = Node.Js y base de datos (MongoDB)

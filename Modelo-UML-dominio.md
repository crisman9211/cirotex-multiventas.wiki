# Modelo de negocio

![modelo negocio](https://github.com/crisman9211/cirotex-multiventas/blob/main/media/multiventas-domain%20model%20(1).jpg)

## Glosario de conceptos

| Concepto     | Descripción       | Observaciones      |
|------------- |-------------------|--------------------|
| User | Representa las actividades sobre las cuales se generan gastos. | Permite identificar una actividad con los viajeros que participan de ella y los gastos generados. |
| UserAdmin | Representa un usuario de tipo Admin en la plataforma. | Persona encargada de administrar el stock, los  productos y los usuarios de la plataforma|
| UserClient | Representa un usuario de tipo cliente en la plataforma. | Empleado interno la multinacional que va utilizar la tienda virtual |
| Product | Representa un producto a ofrecer en la tienda virtual | Contiene un nombre imagen y descripción del producto |
| Order | Representa una orden de compra de un producto | Contiene la cantidad de productos a comprar y el usuario que realiza la compra |
| Stock | Representa el stock de un producto | Contiene la cantidad de productos disponibles en un conjunto de StockProducts |
| StockProduct | Representa el stock de un producto | Contiene la cantidad de productos disponibles y el producto al que pertenece |
| ProductItem | Representa un conjunto de productos que se agregan al carrito de compra | Relaciona el carrito de compras con el producto, calcula el precio y contabiliza el número de ítem seleccionados por producto|
| ShoppingCart | Representa el carrito de compras de un usuario | Contiene los ProductItems que se agregan al carrito de compras de un UserClient|

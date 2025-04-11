# Modelo Conceptual

El sistema se compone de las siguientes entidades principales:

- **Usuario**: Cliente o administrador, identificados por documento y correo.
- **Rol**: Define si un usuario es cliente o administrador.
- **Producto**: Contiene información como nombre, categoría, precio, etc.
- **Inventario**: Controla cantidades por talla, almacén y estado.
- **Categoría**: Agrupa productos similares.
- **Carrito** y **Pedido**: Controlan la compra del usuario.
- **Factura_Pago**: Une el proceso de facturación con el estado de pago.
- **Almacén**: Lugares físicos o virtuales donde se almacenan productos.

Las relaciones se implementan con claves foráneas y constraints en PostgreSQL.
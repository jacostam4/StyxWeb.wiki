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



# Diagrama de clases

![Diagrama de Clases](https://github.com/user-attachments/assets/9cb2aea4-63e3-40e9-8b54-7cc59c4ead6f)

# Diagrama Entidad Relación

![ModeloEntidadRelacionStyx](https://github.com/user-attachments/assets/e2432a64-eead-4a22-88c8-5edac9e42874)

# Diagrama de despliegue

![Diagrama de Despliegue](https://github.com/user-attachments/assets/51464bff-eb42-4425-b353-639e435444cb)


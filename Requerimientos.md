# 📋 Requerimientos Funcionales

## 1. Registro y Autenticación de Usuarios
| **ID**   | **Funcionalidad**                 | **Descripción**                                                                                       | **Prioridad** | **Validación**                                                                                      |
|----------|-----------------------------------|--------------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------|
| RF-001   | Registro de usuarios              | El sistema debe permitir registrar un nuevo usuario con sus datos personales y rol.                   | Alta          | Se valida que los campos obligatorios estén completos y que el correo y número de documento no estén duplicados. |
| RF-002   | Autenticación JWT                 | El sistema debe permitir a los usuarios autenticarse y recibir un token JWT.                          | Alta          | El usuario debe enviar correo y contraseña válidos. Si son correctos, recibe un token JWT válido.     |

## 2. Gestión de Productos
| **ID**   | **Funcionalidad**                 | **Descripción**                                                                                       | **Prioridad** | **Validación**                                                                                      |
|----------|-----------------------------------|--------------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------|
| RF-003   | Listado de productos              | El sistema debe permitir visualizar todos los productos disponibles sin autenticación.                | Alta          | El listado debe incluir nombre, precio, imagen y categoría.                                           |
| RF-004   | Creación de productos             | El administrador debe poder registrar nuevos productos en el sistema.                                 | Alta          | El producto debe tener nombre, referencia única, precio y categoría asignada.                         |
| RF-005   | Imágenes de productos             | El sistema debe almacenar las URLs de las imágenes asociadas a un producto.                           | Media         | Las imágenes deben almacenarse en orden y ser visibles en el detalle del producto.                   |

## 3. Gestión del Carrito y Pedidos
| **ID**   | **Funcionalidad**                 | **Descripción**                                                                                       | **Prioridad** | **Validación**                                                                                      |
|----------|-----------------------------------|--------------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------|
| RF-006   | Agregar al carrito                | El usuario debe poder agregar productos al carrito indicando la cantidad y talla.                     | Alta          | La cantidad agregada debe estar disponible en inventario.                                             |
| RF-007   | Crear pedido                      | El sistema debe generar un pedido desde el contenido del carrito.                                     | Alta          | Se genera un nuevo registro en `pedido` con sus respectivos `items_pedido`.                          |

## 4. Gestión de Inventario y Facturación
| **ID**   | **Funcionalidad**                 | **Descripción**                                                                                       | **Prioridad** | **Validación**                                                                                      |
|----------|-----------------------------------|--------------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------|
| RF-008   | Control de inventario             | El sistema debe manejar el inventario por talla, almacén y estado.                                    | Alta          | El inventario se actualiza con cada pedido y debe reflejar cantidades reservadas y disponibles.       |
| RF-009   | Generación de factura y pago      | El sistema debe generar una factura con su respectivo estado de pago.                                 | Alta          | Se crea un registro en `factura_pago` con el método de pago, monto y estado (`Pendiente`, `Pagado`). |

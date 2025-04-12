# 🗓️ Daily Standup - Sprint 1

### 📅 Fecha:
**2025-04-11**

### 👨‍💻 Equipo:
| Nombre                          | Rol           |
|---------------------------------|----------------|
| Juan Camilo Acosta Mahecha      | Desarrollador  |

---

## ✅ Avances

- Finalización del backend:
  - Registro y autenticación de usuarios con Spring Security y JWT.
  - Gestión de productos, categorías, usuarios y roles.
  - Implementación del carrito de compras, pedidos y facturación.
  - Integración con base de datos PostgreSQL.
  - Pruebas exitosas vía Postman.

- Inicio del frontend (Flutter):
  - Construcción de la pantalla de login.
  - Conexión al endpoint `/api/usuario/auth`.
  - Validación básica del formulario y recuperación del token JWT.

---

## 🔄 En curso

- Desarrollo del formulario de registro en Flutter.
- Manejo de errores y feedback en login.
- Navegación a la pantalla principal tras autenticación.

---

## ⚠️ Bloqueos

- Pendiente almacenar el token JWT en `SharedPreferences`.
- Ajustes de red para consumir la API desde el emulador Android (problemas con `localhost`).

---

## 🎯 Objetivo siguiente

- Terminar formulario de registro de usuarios.
- Construir pantalla de catálogo de productos.
- Proteger rutas usando JWT desde el cliente Flutter.


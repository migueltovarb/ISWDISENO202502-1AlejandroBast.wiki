<h1 align="center">SuitYa! – Sistema de Reservas para un Hotel</h1>

<p align="center">
  <img width="400" height="400" alt="hoteles" src="https://github.com/user-attachments/assets/2b1e0b9e-2c87-40ad-91e5-0f5500b90153" />
</p>

## 1. Visión general del proyecto

<p align="justify">
SuitYa! es una aplicación web que permite a un hotel gestionar sus reservas de forma sencilla y online. Los clientes pueden buscar habitaciones por fecha, ver precios y características, y crear sus reservas desde la web. El hotel, por su parte, dispone de un panel para administrar habitaciones, controlar disponibilidad y gestionar reservas, todo apoyado en un frontend en React+TypeScript, un backend en Java y una base de datos en MongoDB Atlas.
</p>






## 2. Objetivos principales

- **Digitalizar las reservas** del hotel (nada de papeles ni Excel).
- **Facilitar la reserva** a clientes desde cualquier dispositivo.
- **Centralizar la información** de habitaciones, clientes y reservas.
- **Ofrecer una base técnica sencilla pero escalable** para añadir más funciones en el futuro.

---

## 3. Características y funcionalidades clave

### 3.1. Para clientes

- **Registro e inicio de sesión**
  - Crear cuenta con email y contraseña.
  - Iniciar sesión para ver y gestionar reservas.

- **Búsqueda de habitaciones**
  - Seleccionar fechas de entrada y salida.
  - Indicar número de huéspedes.
  - Ver solo las habitaciones disponibles.

- **Listado y detalle de habitaciones**
  - Ver nombre, tipo, precio por noche y capacidad.
  - Ver una breve descripción y servicios principales.

- **Reserva**
  - Elegir habitación.
  - Confirmar fechas.
  - Ver precio total estimado.
  - Crear reserva (estado inicial: “Pendiente” o “Confirmada”).

- **Área de usuario**
  - Ver mis reservas.
  - Ver detalle de cada reserva.
  - Cancelar reserva (si la política lo permite).

---

### 3.2. Gestión de habitaciones (lógica del sistema)

- **Definición de habitaciones**
  - Nombre (ej.: “Habitación 101”).
  - Tipo (Individual, Doble, Suite, etc.).
  - Capacidad.
  - Precio por noche.
  - Estado (Activa, Inactiva, Mantenimiento).

- **Disponibilidad**
  - Comprobar si una habitación está libre entre dos fechas.
  - Relacionar reservas con habitaciones para evitar solapamientos.

---

### 3.3. Para administradores (panel interno)

- **Gestión de habitaciones**
  - Crear, editar y eliminar habitaciones.
  - Cambiar estado (Activa / Inactiva / Mantenimiento).

- **Gestión de reservas**
  - Ver listado de reservas.
  - Filtrar por fecha, estado o habitación.
  - Cambiar estado de la reserva (Confirmar, Cancelar, Completar).

- **Gestión básica de usuarios**
  - Ver listado de clientes.
  - (Opcional) Diferenciar rol **ADMIN** y **CLIENTE**.

---

## 4. Arquitectura del sistema (simple)

### 4.1. Frontend – React + TypeScript

- Aplicación SPA con React.
- Rutas principales:
  - `/` – página de inicio y búsqueda.
  - `/rooms` – listado de habitaciones disponibles.
  - `/rooms/:id` – detalle de una habitación.
  - `/login` y `/register` – autenticación.
  - `/profile` – reservas del cliente.
  - `/admin` – panel de administración.
- Consume la API REST del backend usando JSON.
- Manejo de sesión con token (por ejemplo, JWT) almacenado en el navegador.

---

### 4.2. Backend – Java (API REST)

- Servicios REST para:
  - **Auth:** `/api/auth/login`, `/api/auth/register`
  - **Habitaciones:** `/api/rooms` (GET/POST/PUT/DELETE)
  - **Reservas:** `/api/reservations`
  - **Usuarios/Admin:** `/api/users`, `/api/admin/...`
- Capa de negocio simple:
  - Comprobar disponibilidad.
  - Calcular precio total.
  - Validar roles (cliente vs admin).
- Seguridad básica:
  - Rutas públicas (ej.: login, registro, listado público de habitaciones).
  - Rutas protegidas para clientes y admins (reservas, panel admin).

---


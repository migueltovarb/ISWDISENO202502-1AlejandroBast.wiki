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

<p align="justify">
Para los clientes, SuitYa! ofrece un conjunto de funcionalidades orientadas a facilitar todo el proceso de reserva. Los usuarios pueden registrarse y crear una cuenta utilizando su correo electrónico y una contraseña, para luego iniciar sesión y gestionar sus reservas desde un área personal. A través de la aplicación, es posible buscar habitaciones indicando las fechas de entrada y salida, el número de huéspedes y otros criterios básicos, obteniendo como resultado solo las habitaciones disponibles. Además, cada habitación se presenta con su nombre, tipo, precio por noche, capacidad y una breve descripción de los servicios principales. Una vez elegida la habitación, el cliente puede confirmar las fechas, visualizar el precio total estimado y crear la reserva, que quedará registrada con un estado inicial como “Pendiente” o “Confirmada”. Desde su perfil, el cliente también podrá consultar el historial de reservas, ver el detalle de cada una y cancelarlas en caso de que la política del hotel lo permita.
</p>

---

### 3.2. Gestión de habitaciones (lógica del sistema)

<p align="justify">
En cuanto a la gestión de habitaciones, SuitYa! permite definir y administrar la información básica de cada una de ellas. Para cada habitación se especifican datos como el nombre o número (por ejemplo, “Habitación 101”), el tipo (Individual, Doble, Suite, etc.), la capacidad máxima de huéspedes, el precio por noche y su estado actual, que puede ser Activa, Inactiva o en Mantenimiento. La lógica del sistema se encarga de relacionar las habitaciones con las reservas, de manera que se eviten solapamientos y se pueda comprobar, de forma sencilla, si una habitación está disponible en un rango de fechas determinado. Así, el sistema mantiene actualizada la disponibilidad y garantiza que solo se ofrezcan habitaciones libres a los clientes durante el proceso de búsqueda y reserva.
</p>

---

### 3.3. Para administradores (panel interno)

<p align="justify">
Para los administradores y el personal del hotel, SuitYa! incluye un panel interno desde el cual se pueden gestionar las principales operaciones del negocio. Desde este panel es posible crear, editar y eliminar habitaciones, así como cambiar su estado entre Activa, Inactiva o Mantenimiento según las necesidades del hotel. Además, el sistema ofrece una vista general de las reservas, permitiendo listar, filtrar y revisar cada una por fecha, estado o habitación, y modificar su estado a Confirmada, Cancelada o Completada. De forma complementaria, se puede acceder a un listado básico de usuarios clientes, lo que facilita la consulta rápida de sus datos y reservas asociadas, y opcionalmente distinguir entre roles como ADMIN y CLIENTE para controlar los permisos y el acceso a las diferentes secciones del sistema.
</p>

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


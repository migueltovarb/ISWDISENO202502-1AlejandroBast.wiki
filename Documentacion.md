# 1. Levantamiento de Requisitos SuitYa!

## 1.1 Requisitos Funcionales
| ID    | Nombre | Descripción                                                                                          |
|-------|---------------------------------------|------------------------------------------------------------------------------------------------------|
| RF01  | Registro de cliente                   | El sistema debe permitir que un usuario se registre proporcionando, como mínimo, nombre, email y contraseña. |
| RF02  | Inicio de sesión                      | El sistema debe permitir que un usuario registrado inicie sesión con su email y contraseña.         |
| RF03  | Cierre de sesión                      | El sistema debe permitir que un usuario autenticado cierre sesión de forma segura.                  |
| RF04  | Búsqueda de habitaciones              | El sistema debe permitir buscar habitaciones indicando fechas de entrada y salida y número de huéspedes. |
| RF05  | Listado de habitaciones disponibles   | El sistema debe mostrar un listado de habitaciones disponibles según los filtros de búsqueda.       |
| RF06  | Detalle de habitación                 | El sistema debe mostrar la información detallada de una habitación (tipo, capacidad, precio, descripción, servicios). |
| RF07  | Creación de reserva                   | El sistema debe permitir que un cliente cree una reserva seleccionando habitación, fechas y número de huéspedes. |
| RF08  | Cálculo de precio total               | El sistema debe calcular y mostrar el precio total de la reserva en función de la habitación y las noches reservadas. |
| RF09  | Consulta de reservas del cliente      | El sistema debe permitir que un cliente autenticado consulte el listado de sus reservas.           |
| RF10  | Detalle de reserva                    | El sistema debe permitir ver el detalle de una reserva específica (fechas, habitación, estado, importe). |
| RF11  | Cancelación de reserva                | El sistema debe permitir que un cliente cancele una reserva siempre que se cumplan las políticas definidas. |
| RF12  | Gestión de habitaciones (admin)       | El sistema debe permitir a un administrador crear, editar y eliminar habitaciones.                 |
| RF13  | Estado de habitación (admin)          | El sistema debe permitir a un administrador cambiar el estado de una habitación (Activa, Inactiva, Mantenimiento). |
| RF14  | Gestión de reservas (admin)           | El sistema debe permitir a un administrador consultar, filtrar y actualizar el estado de las reservas (Pendiente, Confirmada, Cancelada, Completada). |
| RF15  | Gestión básica de usuarios (admin)    | El sistema debe permitir a un administrador consultar el listado de usuarios clientes y sus datos básicos. |
| RF16  | Control de roles                      | El sistema debe diferenciar roles de usuario (por ejemplo, CLIENTE y ADMIN) para restringir el acceso a las funciones de administración. |

## 1.2 Requisitos No Funcionales
| ID     | Nombre corto                      | Descripción                                                                                                      |
|--------|-----------------------------------|------------------------------------------------------------------------------------------------------------------|
| RNF01  | Disponibilidad del sistema        | El sistema debe estar disponible al menos el 99% del tiempo, salvo ventanas de mantenimiento planificadas.      |
| RNF02  | Tiempo de respuesta               | El sistema debe responder a las solicitudes de los usuarios en menos de 3 segundos en condiciones normales.     |
| RNF04  | Protección de datos               | El sistema debe garantizar la confidencialidad de los datos personales de los usuarios y no exponer información sensible. |
| RNF05  | Integridad de la información      | El sistema debe asegurar que los datos de usuarios, habitaciones y reservas no se pierdan ni corrompan.         |
| RNF08  | Compatibilidad de navegador       | El sistema debe ser accesible desde los navegadores más utilizados (Chrome, Firefox, Edge) en versiones recientes. |
| RNF09  | Usabilidad                        | La interfaz debe ser sencilla e intuitiva, permitiendo que un usuario nuevo pueda realizar una reserva sin necesidad de capacitación. |
| RNF10  | Mantenibilidad                    | El código del sistema debe estar organizado en capas (frontend, backend, base de datos) y seguir buenas prácticas para facilitar su mantenimiento y evolución. |
| RNF11  | Registro de actividades (logs)    | El sistema debe registrar eventos relevantes (errores, intentos de acceso, operaciones críticas) para auditoría y diagnóstico. |


# 2. Historias de Usuario
### HU001 – Autenticación y roles

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU001                                                                                                                                        |
| Título               | Autenticación y roles                                                                                                                        |
| Descripción          | Como usuario o administrador, quiero iniciar sesión con mi correo y contraseña para acceder al sistema de forma segura.                      |
| Criterios de aceptación | - El sistema permite login con correo y contraseña. <br> - Solo usuarios registrados pueden acceder. <br> - Muestra mensaje de error si las credenciales son incorrectas. <br> - El sistema mantiene la sesión activa mientras el usuario navega por la aplicación. |
| Mockup               | HU001                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU002 – Registro de cliente

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU002                                                                                                                                        |
| Título               | Registro de cliente                                                                                                                          |
| Descripción          | Como cliente, quiero registrarme en el sistema proporcionando mis datos básicos para poder realizar y gestionar mis reservas.                |
| Criterios de aceptación | - El sistema solicita al menos nombre, correo y contraseña. <br> - El sistema valida que el correo no esté ya registrado. <br> - La contraseña se guarda de forma segura (no en texto plano). <br> - Tras registrarme, puedo iniciar sesión con las nuevas credenciales. |
| Mockup               | HU002                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU003 – Búsqueda de habitaciones disponibles

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU003                                                                                                                                        |
| Título               | Búsqueda de habitaciones                                                                                                                     |
| Descripción          | Como cliente, quiero buscar habitaciones indicando fechas y número de huéspedes para ver solo las opciones disponibles para mi estancia.     |
| Criterios de aceptación | - El sistema permite introducir fecha de entrada, fecha de salida y número de huéspedes. <br> - Solo se muestran habitaciones disponibles en ese rango de fechas. <br> - Si no hay disponibilidad, el sistema muestra un mensaje informativo. <br> - El sistema permite modificar los filtros sin recargar toda la página. |
| Mockup               | HU003                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU004 – Visualizar detalle de habitación

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU004                                                                                                                                        |
| Título               | Detalle de habitación                                                                                                                        |
| Descripción          | Como cliente, quiero ver el detalle de una habitación seleccionada para conocer sus características antes de reservar.                       |
| Criterios de aceptación | - El sistema muestra nombre/tipo de habitación, precio por noche, capacidad y descripción. <br> - Se visualizan los servicios principales (wifi, desayuno, etc.). <br> - Se muestra el rango de fechas seleccionado y el número de noches. <br> - Desde esta vista puedo iniciar el proceso de reserva de la habitación. |
| Mockup               | HU004                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU005 – Crear reserva

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU005                                                                                                                                        |
| Título               | Crear reserva                                                                                                                                |
| Descripción          | Como cliente autenticado, quiero crear una reserva seleccionando habitación y fechas para asegurar mi estancia en el hotel.                 |
| Criterios de aceptación | - Solo usuarios autenticados pueden completar una reserva. <br> - El sistema valida disponibilidad antes de confirmar la reserva. <br> - Se calcula y muestra el precio total de la reserva antes de confirmar. <br> - Tras confirmar, la reserva queda registrada con estado “Pendiente” o “Confirmada” y se muestra un resumen al usuario. |
| Mockup               | HU005                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU006 – Gestionar mis reservas

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU006                                                                                                                                        |
| Título               | Gestión de reservas del cliente                                                                                                              |
| Descripción          | Como cliente autenticado, quiero ver y gestionar mis reservas para conocer su estado y cancelarlas si es necesario.                         |
| Criterios de aceptación | - El sistema muestra un listado de las reservas del cliente actual. <br> - Cada reserva muestra fechas, habitación, importe y estado. <br> - El cliente puede acceder al detalle de una reserva. <br> - El cliente puede cancelar reservas que cumplan la política definida, cambiando su estado a “Cancelada”. |
| Mockup               | HU006                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU007 – Administración de habitaciones (admin)

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU007                                                                                                                                        |
| Título               | Administración de habitaciones                                                                                                               |
| Descripción          | Como administrador, quiero crear y actualizar habitaciones para mantener la información del catálogo del hotel al día.                      |
| Criterios de aceptación | - El sistema permite crear nuevas habitaciones con nombre, tipo, capacidad, precio y descripción. <br> - El administrador puede editar los datos de una habitación existente. <br> - El administrador puede cambiar el estado de la habitación (Activa, Inactiva, Mantenimiento). <br> - El sistema valida que una habitación no se elimine si tiene reservas futuras asociadas (se puede marcar como Inactiva). |
| Mockup               | HU007                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |

---

### HU008 – Administración de reservas (admin)

| Campo                | Detalle                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Identificador        | HU008                                                                                                                                        |
| Título               | Administración de reservas                                                                                                                   |
| Descripción          | Como administrador, quiero consultar y actualizar las reservas para mantener el control operativo del hotel.                                |
| Criterios de aceptación | - El sistema muestra un listado de todas las reservas con filtros por fecha, estado y habitación. <br> - El administrador puede cambiar el estado de una reserva a Confirmada, Cancelada o Completada. <br> - El sistema registra la fecha y usuario que realizan el cambio de estado. <br> - No se permite marcar como Completada una reserva cuya fecha de salida aún no haya ocurrido. |
| Mockup               | HU008                                                                                                                                        |
| Autor                | AlejandroBast                                                                                                                                |


# 3. Escenarios de Calidad










# 4. Mockups - Historias de Usuario
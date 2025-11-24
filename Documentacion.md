# 1. Levantamiento de Requisitos SuitYa!

### Requisitos Funcionales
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

### Requisitos No Funcionales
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
### EC01 – Disponibilidad

| ID: EC01 | Calidad: Disponibilidad | Versión: 1.0 |
|----------|-------------------------|--------------|
| **Fuente**            | Usuario o sistema externo                                                                                         | |
| **Estímulo**          | Intento de acceso al sistema durante horario no laboral o en ventana de mantenimiento programado.                 | |
| **Artefacto**         | Servidor de aplicación / API de SuitYa!                                                                           | |
| **Ambiente**          | Operación normal o mantenimiento programado.                                                                      | |
| **Respuesta**         | Mostrar mensaje de mantenimiento e indicar tiempo estimado de restablecimiento; restaurar el servicio automáticamente al finalizar. | |
| **Medida de Respuesta** | 99.5% de disponibilidad mensual medida mediante monitoreo del sistema.                                          | |


### EC02 – Rendimiento

| ID: EC02 | Calidad: Rendimiento | Versión: 1.0 |
|----------|----------------------|--------------|
| **Fuente**            | Múltiples clientes concurrentes (usuarios finales y administradores).                                             | |
| **Estímulo**          | Búsqueda de habitaciones disponibles y consulta de reservas de forma simultánea por varios usuarios.             | |
| **Artefacto**         | API REST de SuitYa! y base de datos MongoDB Atlas.                                                                | |
| **Ambiente**          | Carga normal de operación (hasta N usuarios concurrentes según capacidad definida del sistema).                   | |
| **Respuesta**         | El sistema procesa las solicitudes y devuelve la información solicitada (listado de habitaciones, reservas, etc.). | |
| **Medida de Respuesta** | El 95% de las peticiones HTTP se atienden en ≤ 3 segundos bajo carga normal.                                     | |


### EC03 – Seguridad / Protección de datos

| ID: EC03 | Calidad: Seguridad | Versión: 1.0 |
|----------|--------------------|--------------|
| **Fuente**            | Usuario legítimo o atacante externo.                                                                              | |
| **Estímulo**          | Intento de inicio de sesión y acceso a recursos protegidos (reservas, datos de clientes, panel admin).           | |
| **Artefacto**         | Módulo de autenticación y autorización de SuitYa!                                                                 | |
| **Ambiente**          | Operación normal, tráfico a través de la web pública.                                                             | |
| **Respuesta**         | Solo usuarios autenticados pueden acceder a recursos privados; se restringe el acceso según rol (CLIENTE/ADMIN) y se bloquea el acceso con credenciales inválidas. | |
| **Medida de Respuesta** | 0 accesos no autorizados registrados a recursos protegidos; 100% de contraseñas almacenadas como hash seguro. | |


### EC04 – Usabilidad

| ID: EC04 | Calidad: Usabilidad | Versión: 1.0 |
|----------|---------------------|--------------|
| **Fuente**            | Nuevo cliente sin capacitación previa.                                                                           | |
| **Estímulo**          | Acceso a la aplicación para realizar una reserva por primera vez.                                                | |
| **Artefacto**         | Interfaz web de SuitYa! (frontend React).                                                                        | |
| **Ambiente**          | Navegador web de escritorio o móvil, operación normal.                                                            | |
| **Respuesta**         | El usuario puede registrarse, buscar una habitación, ver detalles y crear una reserva siguiendo el flujo guiado de la interfaz. | |
| **Medida de Respuesta** | Al menos el 80% de usuarios de prueba logra completar una reserva sin ayuda adicional en menos de 5 minutos.   | |


### EC05 – Registro de actividades (Logs)

| ID: EC05 | Calidad: Mantenibilidad / Auditoría | Versión: 1.0 |
|----------|--------------------------------------|--------------|
| **Fuente**            | Sistema interno, administrador o desarrollador.                                                                  | |
| **Estímulo**          | Ocurre un error en el sistema o se realiza una operación crítica (login, cambio de estado de reserva, etc.).    | |
| **Artefacto**         | Módulo de logging y monitoreo de SuitYa!                                                                         | |
| **Ambiente**          | Operación normal o situación de fallo controlado.                                                                | |
| **Respuesta**         | El sistema registra el evento con fecha, usuario implicado (si aplica), tipo de operación y descripción del error/acción. | |
| **Medida de Respuesta** | El 100% de los errores críticos y cambios de estado de reservas quedan registrados en los logs del sistema.    | |


### EC06 – Mantenibilidad

| ID: EC06 | Calidad: Mantenibilidad | Versión: 1.0 |
|----------|-------------------------|--------------|
| **Fuente**            | Desarrollador del sistema.                                                                                       | |
| **Estímulo**          | Solicitud de cambio en una regla de negocio (por ejemplo, cambio en la política de cancelación).                | |
| **Artefacto**         | Código del backend (servicios y controladores de SuitYa!).                                                       | |
| **Ambiente**          | Entorno de desarrollo y pruebas.                                                                                 | |
| **Respuesta**         | El desarrollador puede localizar y modificar la lógica correspondiente en una o pocas clases, desplegar la nueva versión y mantener el resto del sistema sin cambios. | |
| **Medida de Respuesta** | El tiempo medio para implementar y desplegar cambios menores en reglas de negocio es ≤ 1 jornada de trabajo.  | |


# 4. Mockups - Historias de Usuario
### HU001
<img width="553" height="554" alt="image" src="https://github.com/user-attachments/assets/09fd89ed-30f9-4e22-a55e-42d44a7c8e6e" />

### HU002
<img width="553" height="554" alt="image" src="https://github.com/user-attachments/assets/afb75f09-5fee-46ee-ae6d-8d7496b6d17b" />

### HU003
<img width="1808" height="840" alt="image" src="https://github.com/user-attachments/assets/73000cc5-9251-490e-8995-c191684ad4f6" />


### HU004
<img width="334" height="487" alt="image" src="https://github.com/user-attachments/assets/444566c1-eda2-4fdb-9a74-357961e68551" />

### HU005
<img width="1791" height="697" alt="image" src="https://github.com/user-attachments/assets/617905f9-43bb-41e1-8364-07c6a531bcdf" />

### HU006
### HU007
### HU008
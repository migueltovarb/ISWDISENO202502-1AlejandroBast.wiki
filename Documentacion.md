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


# Historias de Usuario


# Escenarios de Calidad


# Mockups - Historias de Usuario

# Especificación de Estándares

En el sistema **RESERVA** se ha definido un estándar para los Requerimientos Funcionales, No Funcionales y para los Casos de uso que se presentan de la siguiente manera: 

## Requerimientos Funcionales: 

El formato para identificar los requerimientos funcionales es el siguiente: **RES_RF_(FO-BO)_NM_NR**

**RES:** Sistema Reserva

**RF:** Requerimiento Funcional

**(BO - FO):** BackOffice o FrontOffice, según aplique

**NM:** Número de Módulo

**NR:** Número de Requerimiento Funcional

## Requerimientos No Funcionales:

Para identificar los requerimientos no funcionales es el siguiente: **RES_RNF_NR**

**RES:** Sistema Reserva

**RNF:** Requerimiento No Funcional

**NR:** Número de Requerimiento No Funcional


## Casos de Uso:

El formato para identificar los casos de usos  es el siguiente: **CU_(FO-BO)_NM_NCU**

**CU:** Caso de uso

**(BO - FO):** BackOffice o FrontOffice

**NM:** Número de Módulo

**NCU:** Número Caso de Uso


# Requerimientos Funcionales

A continuación se describen los requerimientos Funcionales, divididos por Módulos.

### BackOffice 

####Módulo 1 Módulo de ingreso, seguridad y landing page. 

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_01_01 | El sistema deberá permitir el inicio de sesión, a traves de un nombre de usuario y una contraseña |Alta|
| RES_RF_BO_01_02 | El sistema deberá permitir el cierre de la sesión de un usuario |Alta|
| RES_RF_BO_01_03 | El sistema deberá encriptar las contraseñas de los usuarios |Alta|
| RES_RF_BO_01_04 | El sistema debe permitir la recuperacion de la contraseña del usuario |Alta|
| RES_RF_BO_01_05 | El sistema deberá permitir una sesion activa por usuario unicamente |Alta|
| RES_RF_BO_01_06 | El sistema deberá redirigir al usuario tras el login a una pagina de inicio desde donde acceder a todos los módulos |Alta|

####Módulo 2 Módulo para la gestión de aviones y sus características. 

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_02_01 | El sistema deberá crear una revisión |Alta|
| RES_RF_BO_02_02 | El sistema deberá eliminar una revisión |Alta|
| RES_RF_BO_02_03 | El sistema deberá consultar una revisión |Alta|
| RES_RF_BO_02_04 | El sistema deberá permitir calificar las revisiones de otras personas |Alta|


####Módulo 3 Módulo para la gestión de rutas comerciales.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_03_01 | El sistema deberá permitir al usuario la creación de rutas comerciales. |Alta|
| RES_RF_BO_03_02 | El sistema deberá permitir al usuario la modificación de rutas comerciales. |Alta|
| RES_RF_BO_03_03 | El sistema deberá permitir al usuario la activación de rutas comerciales. |Alta|
| RES_RF_BO_03_04 | El sistema deberá permitir al usuario la inactivación de rutas comerciales. |Alta|
| RES_RF_BO_03_05 | El sistema deberá permitir la visualización de rutas comerciales. |Alta|

####Módulo 4 Módulo para la gestión de vuelos y sus características.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_04_01 | El sistema deberá El sistema deberá crear un vuelo. |Alta|
| RES_RF_BO_04_02 | El sistema deberá eliminar un vuelo. |Alta|
| RES_RF_BO_04_03 | El sistema deberá consultar un vuelo. |Alta|
| RES_RF_BO_04_04 | El sistema deberá modificar un vuelo. |Alta|
| RES_RF_BO_04_05 | El sistema deberá validar que un avión pueda recorrer la distancia de una ruta especificada. |Alta|
| RES_RF_BO_04_06 | El sistema deberá calcular la fecha de llegada en dd/mm/aaaa hh:mm de un vuelo a su destino |Alta|

####Módulo 5 Módulo para la venta de boletos y ejecución de check-in, incluye el equipaje.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_05_01 | El sistema deberá permitir al administrador la emisión de boletos aéreos. |Alta|
| RES_RF_BO_05_02 | El sistema deberá permitir la consulta del detalle de los boletos aéreos previamente emitidos. |Media|
| RES_RF_BO_05_03 | El sistema proporcionará la opción de eliminación de boletos aéreos previamente generados. |Alta|
| RES_RF_BO_05_04 | El sistema será capaz de aprobar la modificación de los datos de un boleto. |Media|
| RES_RF_BO_05_05 | El sistema deberá procesar el check-in de los pasajeros y validar el equipaje.  |Alta|

####Módulo 6 Módulo para la gestión de comida y bebida del vuelo. 

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_06_01 | El sistema deberá agregar platos por vuelo asignado. | Alta |
| RES_RF_BO_06_02 | El sistema deberá agregar bebidas por vuelo asignado. | Alta |
| RES_RF_BO_06_03 | El sistema deberá agregar un plato nuevo a la lista de platos. | Media |
| RES_RF_BO_06_04 | El sistema deberá agregar una bebida nueva a la lista de bebidas. | Media |
| RES_RF_BO_06_05 | El sistema deberá modificar el estatus de los platos. | Alta |
| RES_RF_BO_06_06 | El sistema deberá modificar el estatus de las bebidas. | Alta |
| RES_RF_BO_06_07 | El sistema deberá consultar los platos. | Media |
| RES_RF_BO_06_08 | El sistema deberá consultar las bebidas. | Media |
| RES_RF_BO_06_09 | El sistema deberá consultar las comidas asignadas por vuelo. | Media |
| RES_RF_BO_06_10 | El sistema deberá consultar los vuelos que no tienen asignada ninguna comida. | Media |

####Módulo 7 Módulo para la gestión de extravío de equipaje. 

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_07_01 | El sistema deberá permitir la creación de un extravío.|Alta|
| RES_RF_BO_07_02 | El sistema deberá permitir la eliminación de un extravío.|Alta|
| RES_RF_BO_07_03 | El sistema deberá permitir la consulta de un extravío.|Alta|
| RES_RF_BO_07_04 | El sistema deberá permitir la modificación de un extravío.|Alta|

####Módulo 8 Módulo para la gestión de automóviles por ciudad.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_08_01 | El sistema deberá permitir la creación de un Automóvil.|Alta|
| RES_RF_BO_08_02 | El sistema deberá permitir la modificación de un Automóvil.|Alta|
| RES_RF_BO_08_03 | El sistema deberá permitir la consulta de un Automóvil.|Alta|
| RES_RF_BO_08_04 | El sistema deberá permitir insertar reservas de automóviles por fecha.|Alta|
| RES_RF_BO_08_05 | El sistema deberá listar vehículos.|Media|
| RES_RF_BO_08_06 | El sistema deberá permitir la modificación de la disponibilidad del vehículo(activar).|Alta|
| RES_RF_BO_08_07 |El sistema deberá permitir la modificación de la disponibilidad de vehículo(desactivar).|Alta|


####Módulo 9 Módulo para la gestión de hoteles por ciudad.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_09_01 | El sistema deberá permitir registrar hoteles.|Alta|
| RES_RF_BO_09_02 | El sistema deberá permitir modificar hoteles.|Alta|
| RES_RF_BO_09_03 | El sistema deberá permitir consultar hoteles.|Alta|
| RES_RF_BO_09_04 | El sistema deberá permitir eliminar hoteles.|Alta|

####Módulo 10 Módulo para la gestión de restaurantes por ciudad.
| RES_RF_BO_10_01 | El sistema deberá permitir registrar restaurantes.|Alta|
| RES_RF_BO_10_02 | El sistema deberá permitir modificar restaurantes.|Alta|
| RES_RF_BO_10_03 | El sistema deberá permitir eliminar restaurantes.|Alta|
| RES_RF_BO_10_04 | El sistema deberá permitir consultar restaurantes.|Alta|

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|

####Módulo 11  Módulo para la gestión de ofertas y paquetes. 

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_11_01 | El sistema deberá permitir la creación de nuevos paquetes|Alta|
| RES_RF_BO_11_02 | El sistema deberá permitir la creación de nuevas ofertas|Alta|
| RES_RF_BO_11_03 | El sistema deberá permitir la consulta de los paquetes|Alta|
| RES_RF_BO_11_04 | El sistema deberá permitir la consulta de las ofertas|Alta|
| RES_RF_BO_11_05 | El sistema deberá permitir la modificación de los paquetes|Alta|
| RES_RF_BO_11_06 | El sistema deberá permitir la modificación de las ofertas|Alta|
| RES_RF_BO_11_07 | El sistema deberá permitir la activar y desactivar los paquetes|Alta|
| RES_RF_BO_11_08 | El sistema deberá permitir activar y desactivar las ofertas|Alta|


####Módulo 12  Módulo para la gestión de usuarios.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
|RES_RF_BO_12_01| El sistema debe poseer un apartado de registro de usuario |Alta|
|RES_RF_BO_12_02| El sistema debe poseer un apartado de modificación de datos de usuario |Alta|
|RES_RF_BO_12_03| El sistema debe verificar la existencia del nickname al momento del registro de un nuevo usuarios |Alta|
|RES_RF_BO_12_04| El sistema debe verificar que no se dejen campos Vacios |Alta|
|RES_RF_BO_12_05| El sistema debe almacenar la siguiente información al momento de registrar a un usuario: Nombre, Apellido, Nickname, Password, Rol, Correo, Estado (Inactivo, Activo) |Alta|
|RES_RF_BO_12_06| El sistema debe poseer un apartado para visualizar usuarios registrados y su información.  |Alta|
|RES_RF_BO_12_07| El sistema debe tener la capacidad de borrar un usuario existente. |Alta|


####Módulo 13 Módulo para la gestión de roles. 

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
|RES_RF_BO_13_01| El sistema deberá crear roles |Alta|
|RES_RF_BO_13_02| El sistema deberá eliminar roles |Alta|
|RES_RF_BO_13_03| El sistema deberá poder cambiar roles a los usuarios |Alta|
|RES_RF_BO_13_04| El sistema deberá consultar rol del usuario |Alta|
|RES_RF_BO_13_05| El sistema deberá crear privilegios |Alta|
|RES_RF_BO_13_06| El sistema deberá poder asignar privilegios a los roles |Alta|
|RES_RF_BO_13_07| El sistema deberá eliminar privilegios |Alta|
|RES_RF_BO_13_08| El sistema deberá consultar privilegios de los roles |Alta|
|RES_RF_BO_13_09| El sistema deberá modificar privilegios |Alta|
|RES_RF_BO_13_10| El sistema deberá permitir quitar privilegios a los roles |Alta|
|RES_RF_BO_13_11| El sistema deberá modificar roles |Alta|

####Módulo 14 Módulo para la gestión de cruceros.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_BO_14_01 | El sistema deberá permitir agregar cruceros | Alta | 
| RES_RF_BO_14_02 | El sistema deberá permitir actualizar cruceros | Alta | 
| RES_RF_BO_14_03 | El sistema deberá permitir eliminar cruceros | Alta | 
| RES_RF_BO_14_04 | El sistema deberá permitir consultar cruceros | Alta | 
| RES_RF_BO_14_05 | El sistema deberá permitir agregar cabinas| Alta | 
| RES_RF_BO_14_06 | El sistema deberá permitir actualizar cabinas| Alta | 
| RES_RF_BO_14_07 | El sistema deberá permitir eliminar cabinas| Alta | 
| RES_RF_BO_14_08 | El sistema deberá permitir consultar cabinas| Alta | 
| RES_RF_BO_14_09 | El sistema deberá permitir agregar camarotes| Media| 
| RES_RF_BO_14_10 | El sistema deberá permitir actualizar camarotes| Media| 
| RES_RF_BO_14_11 | El sistema deberá permitir eliminar camarotes| Media | 
| RES_RF_BO_14_12 | El sistema deberá permitir consultar camarotes| Media | 
| RES_RF_BO_14_09 | El sistema deberá permitir agregar itinerarios| Alta | 
| RES_RF_BO_14_10 | El sistema deberá permitir actualizar itinerarios| Alta | 
| RES_RF_BO_14_11 | El sistema deberá permitir eliminar itinerarios| Alta | 
| RES_RF_BO_14_12 | El sistema deberá permitir consultar itinerarios| Alta | 





### FrontOffice

####Módulo 1

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_1_01 | El sistema deberá registrar la información básica necesaria para la creación de las cuentas de usuarios, cargadores y probadores. | Alta |
| RES_RF_FO_1_02 | El usuario deberá de confirmar la creación de su cuenta a través de un link generado por el sistema. | Alta |
| RES_RF_FO_1_03 | El sistema deberá brindar el método de autenticación por contraseña. | Alta |
| RES_RF_FO_1_04 | El sistema deberá predefinir un formato para la creación de contraseñas de 128 bits. | Alta |
| RES_RF_FO_1_05 | El sistema deberá proporcionar un método de validación de usuarios contra bots. | Alta |
| RES_RF_FO_1_06 | El sistema deberá suministrar un método de recuperación de contraseña predefinido, basado en recuperación de contraseña vía email. | Alta |
| RES_RF_FO_1_07 | El sistema deberá permitir un método alterno de recuperación de contraseñas, basado en preguntas de seguridad. | Alta |

####Módulo 2

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_02_01 | El sistema deberá permitir la búsqueda de boletos de avión. | Alta | 
| RES_RF_FO_02_02 | El sistema podrá permitir el uso de parámetros de búsqueda (origen, destino, fecha de salida, fecha de llegada, escalas). | Alta | 
| RES_RF_FO_02_03 | El sistema podrá mostrar los boletos disponibles según los criterios de búsqueda. | Alta | 
| RES_RF_FO_02_04 | El sistema podrá permitir seleccionar cuántas unidades de boletos se desee. | Alta | 
| RES_RF_FO_02_05 | El sistema podrá mostrar una totalización de todos los boletos seleccionados. | Alta | 
| RES_RF_FO_02_06 | El sistema ajustará los precios según el tipo de pasajero (adulto, niño) asignado al boleto. | Media | 
| RES_RF_FO_02_07 | El sistema podrá mostrar toda la información del vuelo seleccionado antes de reservarse. | Alta | 
| RES_RF_FO_02_08 | El sistema podrá mostrar las escalas que tendrá el vuelo seleccionado antes de reservarse. | Media |
| RES_RF_FO_02_09 | El sistema permitirá reservar uno o más boletos seleccionados. | Media |
| RES_RF_FO_02_10 | El sistema asociará la reserva al autor que se encuentre realizándola. | Alta | 
| RES_RF_FO_02_11 | El sistema podrá mostrar un resumen de todos los boletos a reservarse mostrando cada boleto individualmente. | Media | 

####Módulo 3 Módulo para la Gestión de Reclamos

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_03_01 | El sistema deberá permitir la creación de un reclamo | Alta |
| RES_RF_FO_03_02 | El sistema deberá permitir el registro de todos los datos del usuario en el reclamo tales como : Datos Personales, Tipo de reclamo y Descripción de la situación | Alta |
| RES_RF_FO_03_03 | El sistema deberá generar un numero identificador del reclamo | Alta |
| RES_RF_FO_03_04 | El sistema deberá permitir al usuario la consulta del estado actual de su reclamo| Alta |
| RES_RF_FO_03_05 | El sistema deberá permitir al usuario ver un listado de sus reclamos| Alta |
| RES_RF_FO_03_06 | El sistema deberá permitir al usuario ver la respuesta de su reclamo| Alta |
| RES_RF_FO_03_07 | El sistema deberá permitir al usuario eliminar un reclamo que haya sido creado| Alta |
| RES_RF_FO_03_08 | El sistema deberá permitir al usuario modificar un reclamo que haya sido creado| Alta |
| RES_RF_BO_03_01 | El sistema deberá permitir el acceso a los reclamos generados| Alta |
| RES_RF_BO_03_02 | El sistema deberá permitir a los administradores acceder a los datos del usuario| Alta |
| RES_RF_BO_03_03 | El sistema deberá permitir a los administradores enviar respuesta a los reclamos realizados| Alta |
| RES_RF_BO_03_04 | El sistema deberá permitir cargar un listado con los reclamos pendientes| Alta |
| RES_RF_BO_03_05 | El sistema cambiara de forma automática el estado de un reclamo al ser gestionado | Alta |
| RES_RF_BO_03_06 | El sistema deberá permitir ver detalladamente todos los datos relacionados a un reclamo| Alta |

####Módulo 4

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_04_01 | El sistema deberá permitir al usuario agregar un itinerario a sus vacaciones | Alta | 
| RES_RF_FO_04_02 | El sistema deberá permitir al usuario consultar el itinerario de sus vacaciones | Alta | 
| RES_RF_FO_04_03 | El sistema deberá permitir al usuario modificar el itinerario de sus vacaciones | Alta | 
| RES_RF_FO_04_04 | El sistema deberá permitir descargar el itinerario a su vacación | Alta | 
| RES_RF_FO_04_05 | El sistema deberá permitir eliminar el itinerario de sus vacaciones | Alta | 

####Módulo 5

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_05_01 | El sistema deberá permitir la visualización del Diario de Viaje |Alta|
| RES_RF_FO_05_02 | El sistema deberá permitir la búsqueda de Diarios de Viaje por Rating |Alta|
| RES_RF_FO_05_03 | El sistema deberá permitir la búsqueda de Diarios de Viaje por Fecha |Alta|
| RES_RF_FO_05_04 | El sistema deberá permitir la búsqueda de Diarios de Viaje por Ubicación |Alta|
| RES_RF_FO_05_05 | El sistema deberá permitir la creación de Diarios de Viaje |Alta|
| RES_RF_FO_05_06 | El sistema deberá permitir la calificación de los Diarios de viaje |Alta|
| RES_RF_FO_05_07 | El sistema deberá permitir el feedback de otros usuarios por medio de “like” y “Dislike” |Alta|


####Módulo 6

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_06_01 | El sistema deberá permitir la reserva de un automóvil | Alta | 
| RES_RF_FO_06_02 | El sistema deberá permitir cancelar la reserva de automóvil del cliente | Alta | 
| RES_RF_FO_06_03 | El sistema deberá permitir modificar la reserva de automóvil del cliente | Alta | 
| RES_RF_FO_06_04 | El sistema deberá permitir la consulta de las reservas de automóviles del cliente | Alta | 
| RES_RF_FO_06_05 | El sistema deberá permitir la consulta de disponibilidad de automóviles | Alta |

####Módulo 7

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_07_01 | El sistema deberá permitir ver la lista de habitaciones por hotel | Alta |
| RES_RF_FO_07_02 | El sistema deberá permitir ver una clasificación o tipo de habitación para ver su detalle | Alta |
| RES_RF_FO_07_03 | El sistema deberá permitir realizar una reserva de habitación. | Alta |
| RES_RF_FO_07_04 | El sistema deberá permitir ver su historial de reservas. | Alta |
| RES_RF_FO_07_05 | El sistema deberá permitir modificar alguna reserva realizada. | Alta |
| RES_RF_FO_07_06 | El sistema deberá permitir desactivar alguna reserva realizada. | Alta |
| RES_RF_FO_07_07 | El sistema deberá permitir calificar alguna reserva realizada. | Alta |
| RES_RF_FO_07_08 | El sistema deberá permitir hacer alguna observación de alguna reserva realizada. | Alta |
| RES_RF_FO_07_09 | El sistema deberá permitir eliminar alguna reserva realizada. | Alta |
| RES_RF_FO_07_10 | El sistema deberá permitir ver los tipos de habitaciones. | Alta |
| RES_RF_FO_07_11 | El sistema deberá permitir crear tipos de habitaciones. | Alta |
| RES_RF_FO_07_12 | El sistema deberá permitir modificar tipos de habitaciones. | Alta |
| RES_RF_FO_07_13 | El sistema deberá permitir desactivar tipos de habitaciones. | Alta |
| RES_RF_FO_07_14 | El sistema deberá permitir eliminar tipos de habitaciones. | Alta |
| RES_RF_FO_07_15 | El sistema deberá permitir ver las habitaciones a un hotel. | Alta |
| RES_RF_FO_07_16 | El sistema deberá permitir crear habitaciones a un hotel. | Alta |
| RES_RF_FO_07_17 | El sistema deberá permitir modificar habitaciones a un hotel. | Alta |
| RES_RF_FO_07_18 | El sistema deberá permitir desactivar habitaciones a un hotel. | Alta |
| RES_RF_FO_07_19 | El sistema deberá permitir eliminar habitaciones a un hotel. | Alta |

####Módulo 8 Módulo para la gestión de reserva de restaurante

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_08_01 | El sistema deberá crear una reserva de restaurantes | Alta |
| RES_RF_FO_08_02 | El sistema deberá permitir la busqueda de restaurantes por ciudad y por nombre| Alta |
| RES_RF_FO_08_03 | El sistema deberá permitir la consulta de sus reservas pasadas y futuras | Alta |
| RES_RF_FO_08_04 | El sistema deberá permitir la modificación de los siguientes datos de su reserva: Fecha, Hora, cantidad de personas y a nombre de quién se hace la reserva | Media |
| RES_RF_FO_08_05 | El sistema deberá permitir la cancelación de una reserva | Media |

####Módulo 9

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_09_01 | El sistema deberá crear una reserva de cruceros | Alta |
| RES_RF_FO_09_02 | El sistema deberá consultar una reserva de cruceros | Alta |
| RES_RF_FO_09_03 | El sistema deberá modificar una reserva de cruceros | Alta |
| RES_RF_FO_09_04 | El sistema deberá eliminar una reserva de cruceros | Alta |
| RES_RF_FO_09_05 | El sistema deberá permitir consultar la disponibilidad actual existente de cruceros e itinerarios para el servicio de reservas | Alta |

####Módulo 10 Gestión de revisión (Review) de restaurante u hotel.

|  Identificador    |      Requerimiento      |     Prioridad     |
|:-----------------:|:-----------------------:|:-----------------:|
| RES_RF_FO_10_1 | El sistema deberá crear una revisión | Alta | 
| RES_RF_FO_10_2 | El sistema deberá eliminar una revisión | Alta | 
| RES_RF_FO_10_3 | El sistema deberá consultar una revisión | Alta | 
| RES_RF_FO_10_4 | El sistema deberá permitir calificar las revisiones de otros usuarios | Alta | 

###Perspectiva del Producto
====

**RESERVA** es un sistema que optimizará la gestión de reservas de vuelos, cruceros, habitaciones, y restaurante por medio de dos aplicaciones: El BackOffice, que se encargará de las funcionalidades administrativas de la parte de Línea Aérea, gestión de Cruceros y algunos rubros necesarios para los viajes como gestión de pérdida de equipaje, hoteles, automóviles, restaurantes y  paquetes turísticos; Y el FrontOffice que facilitará, a través de una página web, todo lo relacionado con reservas de vuelos y cruceros, un apartado para diarios de viajes, y las reservas pertinentes a hoteles, automóviles, restaurantes.


###Funciones del Producto
====



**BackOffice: sistema encargado de proporcionar apoyo a la gestión administrativa de una agencia de viajes.**

•	Módulo de ingreso, seguridad y landing page.

Este módulo se encargará del ingreso al BackOffice del sistema, así como de su
seguridad mediante técnicas de encriptamiento y un servicio de login.

•	Gestión de aviones y sus características.

En este módulo se podrán manejar acciones como agregar, editar y consultar aviones con sus respectivas características; aunque no se eliminarán en la opción editar se puede deshabilitar y posteriormente habilitar un avión. También se pueden guardar los fallos que ha presentado el avión y consultar su estadísticas. Para este módulo se tiene como actor principal el administrador y el operador del sistema. 

•	Gestión de rutas comerciales.

 Consiste en crear, modificar, activar e inactivar las rutas comerciales que cubrirán tanto los aviones como los cruceros, actúan dos roles, administrador (Crea, modifica, activa e inactiva) y colocador (Crea y modifica).

•	Gestión de vuelos y sus características.

Consiste en el manejo de la información referida a los vuelos, tales como: fecha y hora de despegue, fecha y hora de aterrizaje, código de vuelo y código de avión. Participaran 3 tipos diferentes de usuario que serán: administrador (agrega, modifica, consulta y elimina), operador (consulta) y cargador (crea, modifica y consulta). Para gestionar un vuelo correctamente, se deberá validar que el avión tenga capacidad de cubrir los km de distancia de una ruta en específica. 

•	Gestión de caja del restaurante.

•	Módulo para la venta de boletos y ejecución de check-in, incluye el equipaje.

El presente módulo se encarga del manejo de la venta de boletos aéreos. Su función principal es permitir la venta de boleto por medio de una búsqueda didáctica de los distintos vuelos disponibles según los parámetros solicitados, como por ejemplo, lugar de partida y destino, fechas, tipo de boleto, escalas, etc. Adicionalmente presenta la posibilidad de modificar alguna de las características del boleto ya comprado, así como su consulta. También se dispone de la función eliminar boleto, bajo el cual se revisa si hay posibilidad de reembolso al cliente. Por otro lado el módulo gestiona el check-in, por lo que crea el boarding pass del pasajero y lo asocia a cada una de las maletas que lleve, siempre y cuando no tenga sobrepeso; si éste es el caso deberá el cliente realizar el pago de la tarifa extra.

•	Gestión de comida y bebida del vuelo.

El presente módulo se encarga del manejo de las comidas y bebidas que se deben asignar por vuelo en base al tiempo del mismo, ya que dependiendo de cuál sea la duración de éste se determinará la cantidad exacta de platos y de bebidas que corresponden a ese vuelo, se tendrá que validar que exista dicho vuelo; además de agregar platos y bebidas nuevas a la base de datos y, cuando algún plato o bebida no esté disponible se deberá modificar su estatuas de habilitaron a inhabilitado y viceversa, además de consultar cuales son los vuelos que tienen asignados ya sus comidas y los que no tienen asignado todavía.

•	Gestión de extravío de equipaje.

En dicho módulo se podrán manejar distintas acciones tales como: crear, modificar, consultar y eliminar. Para la creación de un extravío, se usará un método para extraer los datos, llenados por el cliente previamente, a continuación, los datos serán insertados en una tabla. En relación a la consulta, bastará con seleccionar el reclamo deseado desde la tabla, para observarlo. En cuanto a la modificación de un extravío, los mismos se podrán seleccionar desde la tabla antes mencionada, y ser modificados, campo a campo como por ejemplo el estatus del extravío. Y para la eliminación, únicamente habrá que seleccionar el reclamo, y presionar en el botón indicado, para eliminar. El actor involucrado en ésta tarea será el Operador.

•	Gestión de automóviles por ciudad.

Este módulo se encargará de gestionar todas las operaciones referentes a los vehículos dentro del sistema por cada ciudad,permite agregar,editar,consultar,listar, toda la información principal de un vehículo.Los actores involucrados en este modulo son el Administrador. 

•	Gestión de hoteles por ciudad.

En este módulo se manejan las operaciones agregar (o registrar), consultar, modificar y eliminar hoteles. Para este módulo el actor principal es el administrador, el cual se encarga de llevar a cabo las 4 operaciones antes mencionadas, mientras que el operador solo puede realizar consultas de los hoteles. 

•	Gestión de restaurantes por ciudad.

Este módulo permite agregar, editar, consultar y eliminar la información básica de los restaurantes asociados por cada ciudad, y consiste en un submódulo de administración y de un submódulo para el webservice que ofrece esta información a los demás módulos. Los actores involucrados en este módulo son el Administrador, el Cargador y el Operador.

•	Gestión de ofertas y paquetes.

Este módulo se encarga de gestionar las ofertas y paquetes que serán ofrecidos. Es decir, permitirá la consulta, modificación, activación y desactivación de los mismos.

•	Gestión de usuarios.

Este módulo se encarga de crear, modificar, eliminar y consultar los usuarios del sistema. Adicionalmente permite activar e inactivar a un usuario, así como especificar su rol.

•	Gestión de roles.
Este modulo se encarga de la gestión de roles. Crear, modificar, eliminar, consultar y cambiar los roles de los usuarios, además de gestionar los privilegios agregando, modificando, eliminando, asignando y quitando los privilegios de los roles que tengan asignados los usuarios.

•	Gestión de cruceros.

Este módulo se encarga de crear, actualizar, eliminar y consultar (CRUD), tanto los cruceros como sus cabinas y camarotes. Además también se encarga de gestionar un itinerario de viaje que tendrá un crucero determinado, que incluye las rutas que ejecutará entre unas fechas determinadas. Los actores involucrados son el Administrador y el Cargador.

**FrontOffice: Aplicación Web por medio de la cual los clientes interactúan con los servicios ofrecidos por la empresa**

•	Registro de usuario, autentificación y recuperación de clave.

Este módulo se encargará de controlar el registro de los usuarios, así como de permitirles ingresar al portal con una sesión propia. Además podrá recuperar su contraseña, introduciendo su correo electrónico o respondiendo a su pregunta secreta. 

•	Modulo para la búsqueda y reserva de boletos.

Se encarga de realizar la búsqueda y reserva de boletos aéreos del cliente. Entre sus funcionalidades se encuentra: consultar la disponibilidad de boletos disponibles según la modalidad de viaje que el cliente prefiera, la recolección de datos de los boletos y seguimiento de los boletos reservados.

•	Modulo de gestión de reclamos.

Este módulo está conformado por dos áreas, la primera la del usuario que requiere realizar  diversas operaciones relacionadas con algún  reclamo o queja por cualquier  eventualidad anómala que se pudiese presentar con respecto   a los servicios que presta  el portal.

La otra área que abarca el módulo de  reclamos es la relacionada con la administración de los reclamos generados  por los usuarios y la respuesta que se le da a los mismos por parte de los administradores del sistema

•	Gestión de planificación de vacaciones.

Se encarga de realizar la planificación de las actividades a realizar por el viajero en sus vacaciones, mediante sus reservas realizadas seleccionando el destino de su vuelo o crucero. Entre sus funcionalidades se encuentran: agregar un itinerario por día de vacación, así como también modificar un itinerario ya existente, eliminarlo y descargarlo.

•	Gestión del diario del viaje.

Permite a los clientes cargar una historia de uno de sus viajes, con sus opiniones y recomendaciones, el usuario puede calificar su viaje de 0 a 5 estrellas, y además subir fotos al momento de la carga. Se pueden listar los diarios de viaje así como filtrarlos por usuario, calificación o por fecha. Los usuarios que visualicen diarios de viaje de otras personas pueden puntuarlos.

•	Gestión de reserva de automóviles.

Se encarga de realizar la reserva de automóviles durante la visita a la ciudad destino del cliente. Entre sus funcionalidades se encuentra: consultar la disponibilidad de automóviles,cancelar reserva, modificar algún dato de la reserva y consultar la(s) reserva(s) que tenga el cliente.

•	Gestión de reserva de habitación de hotel.

Este modulo posee 2 puntos de vista:

1. Permite a los clientes (usuarios) del sistema poder visualizar, crear, modificar o eliminar las reservas que esten asociadas a el.
2. Permite a los administradores gestionar tipos de habitacion (Penthouse - Regular) y las habitaciones por hotel.

•	Gestión de reserva de restaurante.

 Se encarga de realizar la gestion de todo lo relacionado a la creación de una reserva en un restaurante de su preferencia buscandolo por ciudad o por el nombre del mismo, esta reserva se realiza para un numero de personas, en un dia y hora especificada. Adicionalmente se manejan multiples reserva por lo que el usuario podra consultar sus reservas realizadas junto el estatus de la misma, Dandole adicionamente la opcion de modificar la misma o eliminarla si asi lo desea.

•	Gestión de reserva de cruceros.

Se encarga de realizar la gestión de todo lo relacionado a la creación de una reserva de un crucero de su preferencia buscándolo por cruceros o itinerarios propuestos, consultando la disponibilidad de los mismos en una fecha especificada. Luego de la creación de múltiples reservas el usuario podrá consultar sus reservas realizadas junto al estatus de las mismas y si lo requiere podrá modificar y/o eliminar dichas reservas.

•	Gestión de revisión de restaurante u hotel.

El usuario puede opinar y valorar su visita a un restaurant u hotel. Este módulo se encargará de la gestión de dichas revisiones. Una revisión está compuesta por un breve comentario del usuario sobre su experiencia en el sitio, y una puntuación del 1 al 5. Otros usuarios pueden valorar la revisión de un tercero, si les fue útil o no. El usuario autor de una revisión podrá editarla posteriormente o eliminarla.


###Características del Usuario
====



###Restricciones
====

El BackOffice y el FrontOffice, seran desarrollados bajo un entorno web.


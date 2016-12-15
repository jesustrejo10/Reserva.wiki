

# Intodrucción
====
> Este documento proporciona una descripción de la arquitectura usada en el sistema RESERVA, la cual es producto del análisis de los requerimientos del sistema y de la toma de decisiones pertinente, de modo que se puedan satisfacer con las tecnologías y características discutidas con los clientes y usuarios.

# Propósito
====
> Proveer los objetivos y restricciones de la arquitectura, la representación o modelado de los casos de usos para representar la funcionalidad del sistema, el esquema lógico para describir la implementación de los casos de usos, el proceso del sistema el cual define el proceso de ejecución de los casos de usos, las configuraciones necesarias del entorno para el funcionamiento de la aplicación, el proceso de implementación, el rendimiento y la calidad del sistema.

# Representación Arquitectónica
====
> Reserva consta de dos aplicaciones la cuales son (BackOffice) y (FrontOffice). Cada una de estas aplicaciones se desarrolló bajo el paradigma de Programación Orientada a Objetos (POO).

> El sistema como un conjunto de aplicaciones se desarrolló bajo una arquitectura de N capas ya que permite separar la lógica de Acceso a Datos (Capa de Datos) de la lógica del Negocio (Capa de Negocio) y a su vez de la lógica de Diseño (Capa de Presentación). Por lo tanto se define un sistema modular (Cada capa solicita un servicio de la capa inferior) que es mucho más legible y manejable, en donde cualquier capa puede ser modificada o reemplazada y el sistema debe seguir funcionando normalmente. De manera que se puede separar responsabilidades por lo cual se logra encontrar una solución óptima a un problema complejo dividiendo este en partes más simples.

[ ![Arquitectura] (http://i.imgur.com/oelRRip.png) ]( http://i.imgur.com/oelRRip.png)

 
### Metas de la Arquitectura y Restricciones
===
> * El diseño de cada componente se realizara utilizando el diagrama de clases y diagrama de secuencia en formato UML.
> * El diseño del sistema debe ser unificado (un solo diseño por aplicación).
> * Las aplicaciones serán desarrolladas utilizando el paradigma de programación orientada a objetos.
> * Se utilizara el servicio GitHub para el control de versiones del sistema.
> * Se desarrollaran pruebas unitarias de los procesos desarrollados.
> * La comunicación entre las aplicaciones BackOffice y FrontOffice será por medio de servicios Web.

> Ambas aplicaciones, tanto BO como FO serán implementadas con el lenguaje C# con el uso de .NET como Framework de desarrollo para elaborar un portal Web para la gestión del sistema Reserva que optimice los procesos del negocio.  
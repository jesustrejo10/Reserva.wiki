

# Intodrucción
====
> Este documento proporciona una descripción de la arquitectura usada en el sistema RESERVA, la cual es producto del análisis de los requerimientos del sistema y de la toma de decisiones pertinente, de modo que se puedan satisfacer con las tecnologías y características discutidas con los clientes y usuarios.

# Propósito
====
> Proveer los objetivos y restricciones de la arquitectura, la representación o modelado de los casos de usos para representar la funcionalidad del sistema, el esquema lógico para describir la implementación de los casos de usos, el proceso del sistema el cual define el proceso de ejecución de los casos de usos, las configuraciones necesarias del entorno para el funcionamiento de la aplicación, el proceso de implementación, el rendimiento y la calidad del sistema.

# Representación Arquitectónica
====
> Reserva consta de dos aplicaciones la cuales son (BackOffice) y (FrontOffice). Cada una de estas aplicaciones se desarrolló bajo el paradigma de Programación Orientada a Objetos (POO).

El sistema como un conjunto de aplicaciones se desarrolló bajo una arquitectura de N capas, una capa por encima de otra en donde la capa superior utiliza los servicios definidos por la capa inferior siendo esta inherente de la existencia de la superior, permitiendo la clara separación de responsabilidades y la reutilización. En la siguiente imagen se presenta una vista general de la organización de las capas en el sistema.

La arquitectura de N-Capas es un estilo más que existe en la programación, es importante en muchos aspectos principalmente porque nos permite en nuestros desarrollos separar la lógica de Acceso a Datos (Capa de Datos) de la lógica del Negocio (Capa de Negocio) y a su vez de la lógica de Diseño (Capa de Presentación). En definitiva estamos creando un sistema modular (Cada capa solicita un servicio de la capa inferior) que es mucho más legible y manejable, en donde cualquier capa puede ser modificada o reemplazada y el sistema debe seguir funcionando normalmente. Todo esto tiene su origen del refrán “Divide y Vencerás” en donde logramos encontrar una solución optima a un problema complejo dividiendo este en partes más simples.

### Metas de la Arquitectura y Restricciones



### Metas


## Restricciones
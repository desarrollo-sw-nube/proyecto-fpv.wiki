# Grupo 13, Desarrollo de Software en la nube
## Entrega 1
El entregable "Plan de Análisis de Capacidad" es una parte crucial en el proceso de evaluación y mejora de una aplicación. Este documento detalla la estrategia y metodología que se utilizará para evaluar la capacidad de la aplicación en términos de rendimiento, escalabilidad y eficiencia. Su objetivo principal es garantizar que la aplicación pueda manejar cargas de trabajo esperadas sin comprometer su funcionalidad ni su experiencia de usuario.

En este plan, se incluyen los siguientes elementos:
* **Objetivos y Alcance:** Define claramente los objetivos del análisis de capacidad y los límites del alcance de las pruebas que se realizarán.
* **Metodología de Pruebas:** Describe los métodos y enfoques que se utilizarán para realizar las pruebas de capacidad, incluyendo las herramientas y tecnologías necesarias.
* **Escenarios de Prueba:** Identifica y describe los escenarios de uso realistas que se simularán durante las pruebas, teniendo en cuenta diferentes condiciones de carga y situaciones extremas.
* **Criterios de Aceptación:** Establece los criterios que se utilizarán para evaluar el rendimiento y la capacidad de la aplicación, definiendo los umbrales de rendimiento aceptables.
* **Infraestructura y Recursos:** Especifica los recursos de hardware, software y red necesarios para llevar a cabo las pruebas de capacidad de manera efectiva.

Entregables:
* [Video Sustentación](https://youtu.be/LF08I7jARFU)
* [Diagramas de la aplicación implementada](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/Arquitectura)
* [E1-Plan de Análisis de Capacidad](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E1%E2%80%90Plan-de-An%C3%A1lisis-de-Capacidad)
* [Pruebas realizadas con Postman (WorkSpace)](https://www.postman.com/sw-nube-uniandes/workspace/fpv-idrl/collection/26687890-2f46d889-71d5-4184-91d4-c7ffc75bb086)
* [Pruebas realizadas con Postman (Por si no sirve el WorkSpace)](https://github.com/desarrollo-sw-nube/proyecto-fpv/blob/develop/API%20DOCUMENTATION%20-%20FPV%20IDRL.postman_collection.json)

## Entrega 2
En esta entrega se busca la migración de una aplicación web a la nube pública, específicamente en Google Cloud Platform (GCP), tiene como objetivos principales comprender el despliegue de aplicaciones web en servidores virtuales, configurar instancias de máquinas virtuales utilizando Compute Engine de GCP, establecer roles de procesamiento como Web Server, Worker y File Server, y utilizar servicios de base de datos auto-administrados como Cloud SQL de GCP. Este proceso busca garantizar una transición exitosa y eficiente hacia la infraestructura de la nube pública, optimizando el rendimiento y la escalabilidad de la aplicación.

Entregables:
* [Video sustentación](https://youtu.be/R4vS21NvBDs)
* [E2-13-Arquitectura de la aplicacion](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E2%E2%80%9013%E2%80%90Arquitectura-de-la-aplicacion)
* [E2-13-Análisis de capacidad](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E2%E2%80%9013%E2%80%90An%C3%A1lisis-de-Capacidad)

## Entrega 3
El objetivo de la entrega 3 del proyecto es abordar la escalabilidad en la capa web de una aplicación mediante el diseño e implementación de una aplicación web escalable en una nube pública. En primer lugar, buscamos comprender las consideraciones técnicas esenciales para escalar la capa web de una aplicación sobre la infraestructura de un proveedor de servicios de infraestructura como servicio (IaaS) público. Luego, tenemos como objetivo implementar políticas de autoscaling que permitan a los servidores web de la aplicación escalar automáticamente, utilizando servicios de monitoreo para respaldar esta funcionalidad. Además, planeamos integrar un balanceador de carga que distribuya eficientemente la carga entre los diferentes servidores web de la aplicación, asegurando así un rendimiento óptimo y una disponibilidad continua. También nos enfocaremos en configurar, implementar y utilizar un sistema de almacenamiento de objetos que cumpla con los requerimientos de una aplicación web escalable. Finalmente, llevaremos a cabo pruebas de estrés exhaustivas en los servidores web para evaluar y optimizar el rendimiento de la aplicación en condiciones de carga máxima.

Entregables:
* [Video sustentación](https://youtu.be/3mfXL-5XgD0)
* [E3-Arquitectura de la aplicacion](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E3%E2%80%90Arquitectura-de-la-aplicaci%C3%B3n)
* [E3-Análisis de capacidad](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E3%E2%80%90An%C3%A1lisis-de-Capacidad)

## Entrega 4

Teniendo en cuenta que durante la entrega 3 del proyecto se trabajo sobre la escalabilidad en la capa web de la aplicacion, para la entrega en desarrollo se buscara comprender las consideraciones técnicas esenciales para escalar en esta ocasión la capa del worker, implementando politicas de autoscaling que permitiran a los servidores web y ademas worker de la aplicacion, escalar automatizamente, además de la utilizacion de servicios de monitoreo, asegurando asi el rendimiento óptimo y una disponibilidad continua.Comprender las consideraciones técnicas esenciales para escalar el backend de una aplicación sobre la infraestructura de un proveedor de servicios de infraestructura como servicio (IaaS) público . Finalmente, se llevaran  a cabo pruebas de estrés exhaustivas en los servidores web  y worker para evaluar y optimizar el rendimiento de la aplicación en condiciones de carga máxima.

Entregables:
* [Video sustentación](https://youtu.be/ulcfKxMMgxc)
* [E4-Arquitectura de la aplicacion](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E4%E2%80%90Arquitectura-de-la-aplicaci%C3%B3n)
* [E3-Análisis de capacidad](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E4%E2%80%90An%C3%A1lisis-de-Capacidad)


---
## Entrega 5

En esta entrega, migramos nuestra aplicación web a la plataforma como servicio (PaaS) de Google Cloud Run. El objetivo principal fue entender y aplicar las consideraciones técnicas necesarias para desplegar y escalar nuestra aplicación utilizando servicios gestionados por Google Cloud. A continuación, se detallan las actividades realizadas:

1. Configuración y Despliegue de la Capa Web:

* Desplegamos la capa web de la aplicación en Google Cloud Run, aprovechando su capacidad para gestionar automáticamente la infraestructura subyacente y facilitar el escalado horizontal.

2. Configuración y Despliegue de la Capa Worker:

* Configuramos y desplegamos los workers en Google Cloud Run para procesar las tareas en segundo plano, asegurando que puedan manejar múltiples solicitudes de procesamiento.

3. Implementación de Google Cloud SQL:

* Migramos la base de datos a Google Cloud SQL, configurando la aplicación web y los workers para que interactúen con esta base de datos relacional, permitiendo un acceso eficiente y seguro a los datos.

4. Utilización de Cloud Pub/Sub:

* Implementamos Google Cloud Pub/Sub como sistema de mensajería para coordinar la comunicación entre los servidores web y los workers, asegurando un paso de mensajes fiable y escalable.

5. Configuración de Google Cloud Storage:

* Configuramos Cloud Storage para almacenar los videos originales y procesados, garantizando un almacenamiento seguro y escalable para los archivos multimedia de la aplicación.

Entregables:
* [Video sustentación](https://youtu.be/Gf12RZj2CIY)
* [E5-Arquitectura de la aplicacion](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E5-%E2%80%90-Arquitectura-de-la-aplicacion)
* [E5-Análisis de capacidad](https://github.com/desarrollo-sw-nube/proyecto-fpv/wiki/E5-%E2%80%90Analidis-de-capacidad)
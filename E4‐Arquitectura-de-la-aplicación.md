# Arquitectura de la aplicación

Tras la entrega 3, nuestra aplicación ha experimentado una evolución significativa en su arquitectura para garantizar escalabilidad, disponibilidad y eficiencia en la gestión de recursos en la nube. A continuación, detallaremos los cambios realizados y las mejoras implementadas:

### Despliegue en la Nube con Servicios Gestionados:

* Hemos migrado nuestra aplicación de un entorno local basado en Docker Compose a un despliegue en la nube utilizando servicios gestionados de Google Cloud Platform (GCP).
* Utilizamos Cloud SQL como nuestra base de datos relacional para almacenar y gestionar los datos de la aplicación de manera eficiente y escalable.
* Implementamos instancias de Compute Engine para alojar nuestros servidores web y servicios de procesamiento, asegurando una infraestructura flexible y adaptable a las necesidades de la carga de trabajo.
### Balanceador de Carga y Autoscaling:

* Configuramos un balanceador de carga en GCP para distribuir el tráfico de manera uniforme entre las instancias de Compute Engine.
* Implementamos autoscaling para permitir que nuestra infraestructura se adapte automáticamente a cambios en la carga de trabajo, escalando hacia arriba o hacia abajo el número de instancias según sea necesario.
* Para la entrega en especifico tras haber hecho uso del servicio de autoscaling para el backend de la aplicación, en esta oportunidad se usara el auto escalado para la capa del worker de tal manera que se espera que se pueda procesar un numero mayor de videos sin que el aplicativo falle.

### Almacenamiento Eficiente en Cloud Storage:

* Utilizamos Cloud Storage para almacenar tanto los videos originales como los procesados, asegurando un almacenamiento escalable y duradero.
* Configuramos un bucket en Cloud Storage para facilitar el intercambio de archivos entre los servicios de la aplicación, optimizando así la gestión de recursos y la velocidad de acceso a los datos.
### Monitoreo y Gestión de Recursos:
* Implementamos Cloud Monitoring para monitorear el rendimiento y la salud de nuestros servicios en la nube, permitiendo una detección temprana de posibles problemas y la toma de decisiones proactivas para optimizar el rendimiento.

## Arquitectura Refinada:

Arquitectura Refinada después de la entrega 3:

### Instancias de Compute Engine:

* Ejecución del servidor web, worker y almacenamiento NFS.
Se seleccionaron instancias de cómputo con 2 vCPU, 2 GiB en RAM y 20 GiB en almacenamiento para cumplir con los requisitos de rendimiento y capacidad de almacenamiento.
* El servidor web manejará las solicitudes de los clientes y el procesamiento inicial de los videos.
* El worker se encargará del procesamiento en lotes y la edición de videos.
* La instancia de NFS proporcionará un almacenamiento compartido para la comunicación entre el servidor web y el worker.
### Cloud SQL:
* Almacenamiento de los datos de la aplicación en una base de datos relacional.
* Se utiliza una base de datos de desarrollo (Development) para minimizar los costos y facilitar las pruebas iniciales.
* Se migrará de una instancia de Compute Engine a Cloud SQL para las pruebas de estrés y producción, garantizando la escalabilidad y la gestión eficiente de datos.
### Cloud Storage:
* Almacenamiento de los videos originales y procesados.
* Se configura un bucket en el servicio de almacenamiento de objetos para almacenar los videos de los usuarios.
* Las aplicaciones web y worker se modifican para guardar los archivos cargados y editados en el bucket, utilizando cuentas de servicio para una conexión segura.
### Cloud Monitoring:
* Se implementa Cloud Monitoring para supervisar el rendimiento y la salud de las instancias de Compute Engine, Cloud SQL, Cloud Storage, y otros servicios relevantes.
### Autoscaling:
* Servicio para escalar la capa backend de acuerdo con la demanda de usuarios.
* Se define e implementa una estrategia para que los servidores web escalen automáticamente según las condiciones de carga y demanda, utilizando servicios de monitoreo y autoscaling.
* Para esta entrega se hizo uso del servicio de autoscaling para la capa del worker de tal manera que se lograra satisfacer una mayor demanda de edición de videos por parte de los usuarios.
### Load Balancers:
* Distribución de la carga entre los diferentes servidores web.
* Se configura un balanceador de carga para distribuir eficientemente las solicitudes entrantes entre los servidores web, garantizando la disponibilidad y la escalabilidad horizontal de la aplicación.
* Se configura un balanciador de carga entre el broker y la capa worker que sera el encargado de la distribucion equitativa de la cola de mensajeria a las instancias de los worker .

## Modelo de despliegue

![cloud_entrega4-Página-3 (1)](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/3fabc548-b2d7-4ed7-9dfb-1a66308b0c3d)



## Modelo de componentes
![cloud_entrega4-Página-4](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/291a5c75-d22e-4d78-8f35-32151fe299ae)



# Pruebas de estres
Realizamos pruebas exhaustivas de estrés para evaluar el rendimiento y la capacidad de escalamiento de nuestra nueva arquitectura. Estas pruebas incluyeron la simulación de cientos de usuarios concurrentes realizando la accion de subir archivos y consumir recursos del API REST.

En esta entrega pudimos observar una mejoría con respecto a las fallas obtenidas durante la entrega pasada, en la que las peticiones al worker tendían a fallar, sin embargo con la capa de escalamiento utilizando un balanceador de cargas nos permitió mejorar la cantidad de usuarios concurrentes que hacen peticiones de procesamiento al worker, de esta forma mejoramos la capacidad máxima de alrededor de 280 usuarios concurrentes a alrededor de 550 usuarios concurrentes.

# Limitaciones del desarrollo actual
A pesar de los beneficios de nuestra nueva arquitectura, reconocemos algunas limitaciones del desarrollo actual:

Costo: El despliegue en la nube puede generar costos significativos, especialmente a medida que aumenta la escala de la aplicación en la que se añaden hasta 3 nuevas instancias para manejar los usuarios.

Complejidad de Configuración: La configuración y gestión de una infraestructura en la nube pueden ser más complejas que un entorno local basado en contenedores.

Procesamiento de los videos: Al manejar una nueva capa de escalamiento, obtenemos aún problemas con la cantiad de procesos debido a que aun no llegamos a la cantidad de usuarios concurrentes deseada

De esta forma, podemos concluir que nuestra arquitectura a mejorado significativamente en terminos de usabilidad y accesibilidad. Sin embargo, debemos seguir evaluando y ajustando nuestra arquitectura para garantizar que pueda satisfacer las demandas de un creciente número de usuarios finales.
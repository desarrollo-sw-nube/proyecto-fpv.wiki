# Arquitectura de la aplicaion

Tras la entrega 3, nuestra aplicación ha experimentado una evolución significativa en su arquitectura para garantizar escalabilidad, disponibilidad y eficiencia en la gestión de recursos en la nube. A continuación, detallaremos los cambios realizados y las mejoras implementadas:

### Despliegue en la Nube con Servicios Gestionados:

* Hemos migrado nuestra aplicación de un entorno local basado en Docker Compose a un despliegue en la nube utilizando servicios gestionados de Google Cloud Platform (GCP).
* Utilizamos Cloud SQL como nuestra base de datos relacional para almacenar y gestionar los datos de la aplicación de manera eficiente y escalable.
* Implementamos instancias de Compute Engine para alojar nuestros servidores web y servicios de procesamiento, asegurando una infraestructura flexible y adaptable a las necesidades de la carga de trabajo.
### Balanceador de Carga y Autoscaling:

* Configuramos un balanceador de carga en GCP para distribuir el tráfico de manera uniforme entre las instancias de Compute Engine.
* Implementamos autoscaling para permitir que nuestra infraestructura se adapte automáticamente a cambios en la carga de trabajo, escalando hacia arriba o hacia abajo el número de instancias según sea necesario.
###Almacenamiento Eficiente en Cloud Storage:

* Utilizamos Cloud Storage para almacenar tanto los videos originales como los procesados, asegurando un almacenamiento escalable y duradero.
* Configuramos un bucket en Cloud Storage para facilitar el intercambio de archivos entre los servicios de la aplicación, optimizando así la gestión de recursos y la velocidad de acceso a los datos.
### Monitoreo y Gestión de Recursos:
* Implementamos Cloud Monitoring para monitorear el rendimiento y la salud de nuestros servicios en la nube, permitiendo una detección temprana de posibles problemas y la toma de decisiones proactivas para optimizar el rendimiento.

## Arquitectura Refinada:

## Modelo de despliegue

![Modelo de despliegue]()


## Modelo de componentes

![Modelo de componentes]()

# Pruebas de estres

# Limitaciones del desarrollo actual

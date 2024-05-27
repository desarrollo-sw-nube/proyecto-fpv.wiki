En la Entrega 5, hemos realizado una transición significativa en nuestra arquitectura, migrando a Google Cloud Run para aprovechar sus capacidades de escalabilidad automática y gestión eficiente de recursos. A continuación, se detallan los cambios realizados y las mejoras implementadas:

Despliegue en la Nube con Google Cloud Run:
Hemos migrado la capa web y los workers de la aplicación a Google Cloud Run, asegurando una infraestructura completamente gestionada y escalable.
Utilizamos Google Cloud SQL como nuestra base de datos relacional para gestionar los datos de la aplicación de manera eficiente y escalable.
Implementamos Google Cloud Pub/Sub para la comunicación entre la capa web y los workers, facilitando una mensajería robusta y escalable.
Balanceador de Carga y Autoscaling:
Google Cloud Run proporciona escalabilidad automática incorporada, ajustando la cantidad de instancias en función de la carga de trabajo.
Implementamos autoscaling en la capa de workers, permitiendo procesar un mayor número de videos sin que la aplicación falle.
Almacenamiento Eficiente en Cloud Storage:
Utilizamos Google Cloud Storage para almacenar tanto los videos originales como los procesados, asegurando un almacenamiento escalable y duradero.
Configuramos buckets en Google Cloud Storage para facilitar el intercambio de archivos entre los servicios de la aplicación, optimizando la gestión de recursos y la velocidad de acceso a los datos.
Monitoreo y Gestión de Recursos:
Implementamos Google Cloud Monitoring para monitorear el rendimiento y la salud de nuestros servicios en Google Cloud Run, permitiendo una detección temprana de posibles problemas y la toma de decisiones proactivas para optimizar el rendimiento.
Arquitectura Refinada:

Google Cloud Run:
Ejecución del servidor web y los workers en entornos gestionados y escalables automáticamente.
Las instancias de Cloud Run se escalan en función de la demanda, manejando las solicitudes de clientes y el procesamiento de videos de manera eficiente.
Google Cloud SQL:
Almacenamiento de los datos de la aplicación en una base de datos relacional escalable y gestionada.
Configuración de conexiones seguras y eficientes entre Google Cloud Run y Cloud SQL para garantizar un rendimiento óptimo.
Google Cloud Storage:
Almacenamiento de los videos originales y procesados en un servicio de almacenamiento de objetos escalable.
Configuración de buckets para almacenar y gestionar los archivos de manera eficiente, asegurando un acceso rápido y seguro.
Google Cloud Pub/Sub:
Implementación de Google Cloud Pub/Sub para la comunicación entre la capa web y los workers.
Configuración de tópicos y suscripciones para manejar la mensajería de manera robusta y escalable, permitiendo una distribución eficiente de las tareas de procesamiento de videos.
Google Cloud Monitoring:
Implementación de Google Cloud Monitoring para supervisar el rendimiento y la salud de los servicios en Google Cloud Run, Cloud SQL y Cloud Storage.
Configuración de alertas y paneles de control para una monitorización proactiva y la identificación temprana de problemas.
Autoscaling:
Google Cloud Run maneja el autoscaling de manera automática para ajustarse a la carga de trabajo.
Se define una estrategia para que los workers escalen automáticamente según la demanda de procesamiento de videos, asegurando que la aplicación pueda manejar un mayor volumen de trabajo sin degradación del rendimiento.
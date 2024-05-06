# Arquitectura de la aplicaion
Después de migrar nuestra aplicación de un entorno local basado en Docker Compose a un despliegue en la nube utilizando tres instancias y Cloud SQL, hemos refinado significativamente la arquitectura de nuestra infraestructura. En este documento, detallaremos los cambios realizados, las pruebas de estrés ejecutadas y las conclusiones derivadas, así como las consideraciones adicionales para continuar escalando la aplicación web para manejar un aumento en la carga de trabajo y usuarios finales.

## Arquitectura Refinada:
La nueva arquitectura consta de tres instancias en la nube, cada una alojando diferentes componentes de nuestra aplicación, distribuyendo así la carga de trabajo de manera más efectiva. Utilizamos Cloud SQL como nuestra base de datos para garantizar la escalabilidad, la alta disponibilidad y la seguridad de los datos.

* Instancia de Backend: Hospeda el API REST que maneja las solicitudes del cliente y realiza operaciones de procesamiento
* Instancia de Worker-Broker: Hospeda la el procesamiento batch y la cola de tareas para editar los videos con los formatos deseados.
* Instancia de Cloud Storage: Servicio encargado de realizar el intercambio de los archivos entre el API y el proceso batch
* Instancia de Base de Datos: Utiliza Cloud SQL para almacenar y gestionar los datos de la aplicación de manera eficiente y escalable.

## Modelo de despliegue

![Modelo de despliegue Drones 3](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/142345624/9b35655b-3883-44eb-9e58-75e492259829)


## Modelo de componentes

![Modelo de componentes Drones 3](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/142345624/814409a8-650c-4460-8f12-9e8e3ffb9567)

# Pruebas de estres
Realizamos pruebas exhaustivas de estrés para evaluar el rendimiento y la capacidad de escalamiento de nuestra nueva arquitectura. Estas pruebas incluyeron la simulación de cientos de usuarios concurrentes realizando la accion de subir archivos y consumir recursos del API REST.

Las pruebas demostraron que nuestra arquitectura en la nube es capaz de manejar cargas de trabajo significativamente mayores en comparación con nuestra configuración anterior basada en Docker Compose. Sin embargo, observamos que nuestra capacidad maxima esta limitada y que podemos mejorarla a futuro.

# Limitaciones del desarrollo actual
A pesar de los beneficios de nuestra nueva arquitectura, reconocemos algunas limitaciones del desarrollo actual:

Costo: El despliegue en la nube puede generar costos significativos, especialmente a medida que aumenta la escala de la aplicación.
Complejidad de Configuración: La configuración y gestión de una infraestructura en la nube pueden ser más complejas que un entorno local basado en contenedores.


De esta forma, podemos concluir que nuestra arquitectura a mejorado significativamente en terminos de usabilidad y accesibilidad. Sin embargo, debemos seguir evaluando y ajustando nuestra arquitectura para garantizar que pueda satisfacer las demandas de un creciente número de usuarios finales.

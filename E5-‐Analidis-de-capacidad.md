# Descripcion general
En la Entrega 5, el proyecto "FPV Enthusiast Tour - IDRL" se centró en el despliegue de la plataforma web en Google Cloud Run, una plataforma como servicio (PaaS). Este cambio estratégico buscó aprovechar las capacidades de escalabilidad automática y gestión de infraestructura proporcionadas por Google Cloud. Las actividades clave realizadas fueron:

### Configuración y Despliegue en Google Cloud Run:

Migración de la capa web y los workers de la aplicación a Google Cloud Run, asegurando una configuración adecuada para el manejo eficiente de solicitudes y tareas en segundo plano.
### Integración con Google Cloud SQL:

Implementación de Google Cloud SQL como la base de datos principal, configurando la conexión segura y eficiente desde la aplicación desplegada en Cloud Run.
### Utilización de Google Cloud Pub/Sub:

Implementación de Google Cloud Pub/Sub para la comunicación entre la capa web y los workers, permitiendo un flujo de mensajes robusto y escalable.
### Almacenamiento en Google Cloud Storage:

Configuración de Google Cloud Storage para el almacenamiento de videos, asegurando un acceso rápido y seguro a los archivos multimedia.

### Pruebas de Carga y Rendimiento:

Realización de pruebas de carga y rendimiento para evaluar la capacidad de la plataforma en términos de manejo de usuarios concurrentes y tiempos de respuesta bajo diferentes condiciones de carga.

### Escalabilidad:
La capacidad de la plataforma para escalar y adaptarse a un mayor volumen de usuarios y funcionalidades es fundamental para su éxito a largo plazo. Por lo tanto, se realizarán pruebas para evaluar cómo la plataforma responde a cargas de usuarios crecientes. Esto implica simular un aumento progresivo en el número de usuarios que cargan videos y votan, con el objetivo de identificar posibles cuellos de botella y asegurar que la plataforma pueda manejar de manera efectiva un mayor tráfico sin degradación del rendimiento.

### Rendimiento:
Las pruebas de rendimiento se centrarán en evaluar la capacidad de la plataforma para manejar cargas de usuarios concurrentes, identificando cualquier limitación en términos de velocidad y capacidad de respuesta. Esto incluirá la medición de tiempos de carga de página, tiempos de respuesta del servidor y tiempo de procesamiento de solicitudes bajo diferentes niveles de carga. El objetivo es identificar y abordar cualquier cuello de botella o área de mejora para garantizar un rendimiento óptimo durante el período de clasificación y más allá.

Al realizar estas pruebas, se busca garantizar que la plataforma no solo cumpla con los requisitos funcionales establecidos, sino que también sea capaz de escalar de manera efectiva y mantener un rendimiento óptimo bajo cargas de usuarios crecientes. Esto es fundamental para brindar una experiencia de usuario satisfactoria y asegurar el éxito del FPV Enthusiast Tour - IDRL.

# Objetivos
A continuación se enumerarán los objetivos del plan de cargas. La enumeración de estos no tiene un signifiacdo de importancia.

## Objetivo 1: Verificar la funcionalidad de la plataforma
**Descripción:** Asegurar que todas las funciones de la plataforma, como la carga de videos y la votación, funcionen según lo esperado.

**Estrategia de Prueba:** Realizar pruebas exhaustivas de todas las funciones de la plataforma para confirmar su correcto funcionamiento.

**Métodos de Prueba:**
* **Pruebas de Carga de Videos:** Subir una variedad de videos de diferentes formatos y tamaños para verificar la estabilidad y compatibilidad de la función de carga.

## Objetivo 2: Verificar la escalabilidad de la plataforma

**Descripción:** Comprobar la capacidad de la plataforma para crecer y adaptarse a un mayor número de usuarios y funcionalidades en el futuro, sin comprometer el rendimiento o la experiencia del usuario.

**Estrategia de Prueba:** Simular un aumento progresivo en el número de usuarios concurrentes para evaluar cómo responde la plataforma bajo cargas de trabajo crecientes.

**Métodos de Prueba:**
* **Pruebas de Carga Gradual:** Incrementar gradualmente el número de usuarios simulados mientras se monitoriza el rendimiento de la plataforma para identificar posibles cuellos de botella.
* **Pruebas de Estabilidad:** Mantener una carga constante durante un período prolongado para evaluar la estabilidad y resistencia de la plataforma bajo condiciones de carga sostenida.
*** Pruebas de Capacidad Máxima:** Determinar el punto de saturación de la plataforma al aumentar la carga de usuarios hasta alcanzar su capacidad máxima y evaluar su comportamiento en este estado.

## Objetivo 3: Evaluar el rendimiento de la plataforma
**Descripción:** Evaluar la capacidad de la plataforma para manejar cargas de usuarios concurrentes, identificando cuellos de botella y optimizando el rendimiento.

**Estrategia de Prueba:** Medir y analizar el rendimiento de la plataforma bajo diferentes niveles de carga de trabajo para identificar áreas de mejora.

**Métodos de Prueba:**
* **Pruebas de Tiempo de Respuesta:** Medir los tiempos de respuesta del servidor y de carga de página bajo diferentes niveles de carga para evaluar la velocidad y capacidad de respuesta de la plataforma.
* **Pruebas de Ancho de Banda:** Evaluar el ancho de banda utilizado por la plataforma durante períodos de alta demanda para identificar posibles limitaciones en la capacidad de red.
* **Pruebas de Rendimiento del Servidor:** Monitorizar el uso de recursos del servidor, como la CPU y la memoria, para identificar posibles cuellos de botella y optimizar su rendimiento.

# Objetivos especificos

## Objetivo Específico 1: Pruebas de Funcionalidad

**Métrica Asociada:** Verificación de la carga de videos
* **Descripción:** Confirmar que los videos subidos por los pilotos aficionados se carguen correctamente en la plataforma.
* **Método de Evaluación:** Se registrarán los tiempos de carga de diferentes videos de prueba y se verificará que se reproduzcan sin errores.

## Objetivo Específico 2: Escalabilidad

**Métrica Asociada:** Capacidad para manejar un mayor número de usuarios.
* **Descripción:** Evaluar la capacidad de la plataforma para escalar y adaptarse a un mayor volumen de usuarios concurrentes.
* **Método de Evaluación:** Se realizarán pruebas de carga gradual para determinar el punto de saturación de la plataforma y su capacidad máxima de usuarios concurrentes.

**Métrica Asociada:** Estabilidad bajo condiciones de carga sostenida.
* **Descripción:** Determinar si la plataforma puede mantener un rendimiento estable y consistente durante períodos prolongados de alta demanda.
* **Método de Evaluación:** Se monitorearán los recursos del servidor y se registrarán los tiempos de respuesta para identificar posibles degradaciones en el rendimiento.

## Objetivo Específico 3: Pruebas de Rendimiento
**Métrica Asociada:** Tiempo de respuesta del servidor y de carga de página.
* **Descripción:** Medir los tiempos de respuesta del servidor y de carga de página bajo diferentes niveles de carga para evaluar la velocidad y capacidad de respuesta de la plataforma.
* **Método de Evaluación:** Se utilizarán herramientas de monitoreo para registrar los tiempos de respuesta y se compararán con los estándares establecidos

**Métrica Asociada:** Uso de recursos del servidor.
* **Descripción:** Evaluar el uso de recursos del servidor, como la CPU y la memoria, durante períodos de alta demanda.
* **Método de Evaluación:** Se utilizarán herramientas de monitoreo para registrar el uso de recursos del servidor y identificar posibles cuellos de botella.

# Tipos de pruebas a realizar

### Pruebas de Capacidad:

**Objetivo:** Determinar el número máximo de usuarios o transacciones concurrentes que la plataforma puede manejar sin degradación del rendimiento.

**Descripción:** Se simularán diferentes cargas de usuarios para identificar el punto en el cual la plataforma alcanza su capacidad máxima y comienza a mostrar signos de saturación.

### Pruebas de Estrés:

**Objetivo:** Determinar la capacidad del sistema para manejar una carga máxima que excede los límites previstos, evaluando la disponibilidad no solo en el procesamiento, sino también en otros componentes como la red.

**Descripción:** Se aplicará una carga extrema sobre la plataforma para evaluar su resistencia y capacidad para mantener la disponibilidad y el rendimiento en condiciones extremas.

### Prueba de Escalabilidad:

**Objetivo:** Evaluar la capacidad del sistema para escalar y adaptarse a requerimientos futuros, especialmente relacionados con el crecimiento del servicio.

**Descripción:** Se realizarán pruebas para determinar cómo la plataforma responde al incremento en el número de usuarios y la carga de trabajo, asegurando que pueda escalar de manera efectiva sin comprometer el rendimiento.

### Prueba de Concurrencia:

**Objetivo:** Evaluar el impacto de la concurrencia en operaciones o componentes específicos del sistema.

**Descripción:** Se realizarán pruebas para determinar cómo la plataforma responde cuando múltiples usuarios intentan acceder simultáneamente a funciones críticas, como la autenticación de usuarios, identificando posibles cuellos de botella y áreas de mejora.

# Criterios de aceptacion

### Pruebas de Capacidad
Con el objetivo general de asegurar el rendimiento y la capacidad óptimos de la plataforma del FPV Enthusiast Tour - IDRL. En las pruebas de capacidad, se espera que la plataforma pueda manejar al menos 1000 usuarios concurrentes durante una hora sin que los tiempos de respuesta superen los 3 segundos en el 95% de las solicitudes. Este valor se compara con la línea base actual de la capacidad máxima de 500 usuarios concurrentes con tiempos de respuesta promedio de 2 segundos.

### Pruebas de Estrés
En las pruebas de estrés, se exige que la plataforma mantenga una disponibilidad del 99.9% incluso cuando se somete a una carga que duplica el tráfico normal durante un período de 2 horas.

### Pruebas de Escalabilidad
En cuanto a la prueba de escalabilidad, como no se han implementado estrategias de escalado, el objetivo de las pruebas será determinar si la plataforma puede manejar la carga actual sin degradación del rendimiento.

### Pruebas de Concurrencia
Finalmente, en la prueba de concurrencia, se espera que los tiempos de respuesta de las operaciones críticas, como la autenticación de usuarios, no excedan los 2 segundos bajo cargas de concurrencia máxima. Este criterio se comparará con los tiempos de respuesta en segundos para la autenticación de usuarios bajo condiciones normales de carga.

# Escenarios de Prueba

## Escenario 1: cargue de video exitoso

### Descripción del escenario

Este escenario de prueba verifica que las personas registradas puedan cargar videos en la aplicación y estos se editen de manera exitosa y sean publicados.

### Pasos de prueba

1. Abrir el navegador web e ir a la URL de la aplicación.
2. Ingresar tus datos de inicio de sesión.
3. Ir a la opción de subir video y rellenar el formulario correspondiente.
4. Dar clic en el botón de subir.


### Datos de entrada

* Video
* Descripción y demás valores del video (texto)

### Resultados esperados

* El sistema debe dar un aviso de que el video se está procesando sin que el tiempo de respuesta supere los 3 segundos.
* El video, luego de que se termine de procesar en segundo plano, debe cambiar de estado a procesado.
* Antes de ser procesado el estado del video debe ser de subido o indicar que el video se está procesando.
* El video debe quedar editado de la forma esperada y se debe poder dejar ver.

### Prioridad y Criticidad

Prioridad: Alta
Criticidad: Crítica

### ¿Escenario de prueba positivo o negativo?

Es un escenario de prueba positivo.

## Escenario 2: votación exitosa de un video

### Descripción del escenario

Este escenario de prueba verifica que los usuarios puedan votar por un video específico que ha sido subido por otro usuario al sistema.

### Pasos de prueba

1. Iniciar sesión en la aplicación con tu usuario registrado previamente.
2. Navegar hasta visualizar el video por el cual se quiere votar.
3. Localizar el sistema de votación (un botón por el cual se pueda votar el video en cuestión).
4. Dar clic en la opción de votar deseada.
5. Verificar que el voto se haya guardado (debe salir que el video ya ha sido votado por el usuario o el contador de votos se ese video debió aumentar en 1).

### Datos de entrada

* Video por el cual se desea votar.

### Resultados esperados

* Después de seleccionar la opción de voto, el sistema debería actualizar la interfaz de usuario para reflejar el voto del usuario.
* Se debería mostrar un mensaje de confirmación indicando que el voto se ha registrado correctamente.
* El recuento de votos del video debería actualizarse para reflejar el nuevo voto.
* Se debe guardar para ese usuario que el video en cuestión ya fue votado.
* No debería dejar votar dos veces por el mismo video para un mismo usuario votante.

### Prioridad y criticidad

Prioridad: alta
Criticidad: media

### ¿Escenario de prueba positivo o negativo?

Es un escenario de prueba positivo.

# Configuración del sistema

### Entorno de pruebas

* Url de la aplicación: https://app-docker-me4liujahq-ue.a.run.app/
* Servidor de la aplicación: https://app-docker-me4liujahq-ue.a.run.app/
* Credenciales de inicio de sesión para usuarios de prueba: usuario __, contraseña __

### Configuración de pruebas

#### Escenarios de prueba

* Escenario 1: Prueba de carga máxima - La simulación comenzará con al menos 1000 usuarios concurrentes subiendo videos simultáneamente. Luego, de manera gradual, se reducirá el número de usuarios que consumen el servicio. Este enfoque permitirá identificar el punto de inflexión o cuello de botella del servicio. Al determinar la capacidad máxima de procesamiento, se podrá ajustar de manera óptima la infraestructura para garantizar un rendimiento eficiente y escalable ante cargas de trabajo variables.
* Escenario 2: Prueba de rendimiento - Se realizará una evaluación exhaustiva del tiempo de respuesta promedio de la aplicación a medida que se incrementa gradualmente la carga de usuarios. Este enfoque nos permitirá comprender cómo responde la aplicación en términos de velocidad y capacidad de respuesta bajo diferentes niveles de demanda

#### Parámetros de prueba en Jmeter

* Número de hilos de usuario: 700 para el escenario de carga máxima, escalado gradualmente para el escenario de rendimiento.
* Tiempo de rampa: 300 segundos para el escenario de carga máxima, escalado gradualmente para el escenario de rendimiento.
* Duración de la prueba: 1 hora para cada escenario.

#### Criterios de aceptación

* Tiempo de respuesta promedio por debajo de 2 segundos para todas las transacciones.
* Tasa de error por debajo del 1% durante la prueba de carga máxima.

# Herramientas para la prueba

### Herramientas y recursos

* Herramienta de prueba de carga y rendimiento: Apache JMeter
* Recursos de hardware: Servidor de prueba con al menos 8 GB de RAM y 4 núcleos de CPU
* Herramientas de monitoreo de rendimiento de aplicaciones (APM): Flask Monitoring-Dashboard y OPS Agents de google cloud para supervisar métricas de rendimiento en tiempo real

# Riesgos

### Riesgos Técnicos:
* Rendimiento del Servidor: El servidor de la aplicación podría no manejar la carga esperada de usuarios concurrentes, lo que podría provocar tiempos de respuesta lentos o incluso fallos del sistema.
* Integraciones Externas: Problemas con servicios externos, como servicios de almacenamiento en la nube para videos o servicios de autenticación, podrían afectar la funcionalidad de la aplicación.

### Riesgos de Calidad:
* Errores en la Aplicación: Fallos funcionales en la aplicación, como botones que no responden, problemas de autenticación o errores de validación de datos, podrían afectar la experiencia del usuario.
* Inconsistencia en los Datos: Problemas con la integridad de los datos, como la duplicación de votos o la pérdida de datos de usuario, podrían comprometer la fiabilidad de la aplicación.

### Riesgos de Recursos:
* Limitaciones de Hardware: Recursos insuficientes, como capacidad de procesamiento, memoria o ancho de banda, podrían afectar la capacidad de realizar pruebas de carga y rendimiento efectivas.
* Disponibilidad de Personal: La disponibilidad limitada de personal de prueba podría retrasar la ejecución de las pruebas o afectar la calidad de las mismas.

### Riesgos de Procesos:
* Cambios en los Requisitos: Cambios de último minuto en los requisitos de la aplicación podrían requerir ajustes en los escenarios de prueba o en la planificación de las pruebas.
* Comunicación Deficiente: La falta de comunicación entre los miembros del equipo de desarrollo y el equipo de pruebas podría resultar en malentendidos o en la falta de alineación en los objetivos de prueba.

# Ejecucion de pruebas
## Resultados
### Iteracion 1

Escenario 1:

![WhatsApp Image 2024-05-26 at 11 22 18 PM](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/5cb21856-2595-4f29-ba10-3973a94f2e64)

Escenario 2:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/359e9d2d-b1c6-441d-a73e-7c6022de1b40)

### Iteracion 2

Escenario 1:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/16d30fe4-e162-4ccb-8bb6-610f15b1a2e3)

Escenario 2:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/6343e8e8-db10-4153-97ad-6cec9977d7dd)

### Iteracion 3

Escenario 1:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/80e58bdf-2746-4290-8c1d-aa354b14d16d)
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/f840541e-549c-4b4e-b2e0-fe61ab6b59e0)

Escenario 2:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/1d9f08b9-645a-4c75-aacd-ce8eefed5ce9)

### Iteracion 4

Escenario 1:
![WhatsApp Image 2024-05-26 at 11 22 46 PM](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/4bfebe17-3884-41a5-8b1e-0415060a4d38)


Escenario 2:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/586b9e80-b750-41c3-935f-9a5dfe332313)


### Iteracion 5

Escenario 1:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/dc735ca9-accf-4667-9af7-4b3a5c416d17)
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/2ec76ca1-5393-4247-a817-4d01df1a539d)

Escenario 2:
![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/78159223/fd706a50-37b1-4c0c-8cf1-0308d9cf6555)


![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/fd22384c-14e4-4cbe-ba7e-1d173b089fca)

![image](https://github.com/desarrollo-sw-nube/proyecto-fpv/assets/94814368/169f9935-d450-4363-b096-24b04756e258)


### Escenario 1 análisis
Las gráficas del escenario 1 muestran el desempeño de la aplicación al enfrentar 700 peticiones concurrentes para subir y editar videos. Se observa un resultado alentador, con una tasa alta de respuestas correctas a pesar del alto nivel de carga. Esto sugiere que la aplicación es capaz de manejar una carga significativa sin comprometer su capacidad para procesar y completar las solicitudes exitosamente, el nivel de peticiones que fallaron no fue muy considerable.

El éxito en la mayoría de las 700 peticiones concurrentes indica una respuesta eficiente del sistema incluso bajo condiciones de estrés. Este análisis refleja una robustez básica en la capacidad de la aplicación para manejar múltiples solicitudes simultáneas de subida y edición de videos.

### Escenario 2 análisis
Las gráficas del escenario 2 revela que el tiempo promedio de respuesta para las solicitudes de subida y edición de videos es aproximadamente de 7000 milisegundos cómo se observa en la variable de average. Este valor sugiere un tiempo de respuesta dentro de lo esperado.
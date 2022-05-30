## Reporte Semana 8 - APB Ghost 3.41.1 y Ghost 4.44.0

### Para la estrategia de pruebas que se implementará durante las siguientes 8 semanas, se distribuirá de la siguiente manera:

* Para pruebas manuales exploratorias se realizaran 44 pruebas con escenarios positivos y negativos.
* Para pruebas de reconocimiento se probará de manera aleatoria funcionalidades durante de 3 a 5 minutos.
* Para pruebas E2E se realizarán 30 escenarios en Cypress y 40 escenarios en Kraken.
* Para pruebas VRT se hará la comparación de 40 escenarios con sus respectivos screenshots entre la versión 3.41.1 y 4.44.0 del APB Ghost.
* Para los escenarios de validación de datos se realizarán 120 escenarios, con herramientas de generación de datos como Faker, Generate Data y Mockaroo.


### Tareas específicas de Semana 8

* Estrategia de pruebas siguiendo el formato dado, coherentes con el presupuesto, incluyendo el uso de pruebas manuales, pruebas de reconocimiento, pruebas E2E, VRT y escenarios de validación de datos. [Link del reporte](https://uniandes-my.sharepoint.com/:b:/g/personal/d_eslava_uniandes_edu_co/EX6NTVizEuVMke568RuJVXQBBaOKAAtGjBXWW9sORh4D3A?e=0iPghz)

* Inventario de pruebas manuales. [Link del inventario de pruebas manuales](https://uniandes-my.sharepoint.com/:x:/g/personal/d_eslava_uniandes_edu_co/EdZBPs3hMGpOlFiKIEv0IxQB_Qy79QOehelCUqQiMi-37g?e=pNeilk)

* Repositorio incluye el código que soporta la ejecución de la estrategia de pruebas. [Link repositorio con código de la estrategia](https://github.com/lmguzmanp/MISW-4103_Ghost_Kraken)

* Video que describe: (i) la estrategias de pruebas; (ii) los resultados de la estrategia para la semana 1; (iii) análisis de los pros/contras de las herramientas usadas; (iv) limitaciones, costos adicionales al presupuesto, ventajas, y desventajas del proceso de pruebas propuesto para las 8 semanas. El video es coherente con la estrategia propuesta. [Video explicativo estrategia de pruebas](https://youtu.be/a7mMPuJK2ps)

* Registro de incidencias, por lo menos 20 issues para la versión bajo pruebas. [Link registro de incidencias de P001 a P020](https://github.com/lmguzmanp/MISW-4103_Ghost_Kraken/issues) - [Link registro de incidencias de P021 a P044](https://misw-4103-cantu-galvez.atlassian.net/jira/software/projects/PA/boards/1)
-- Es importante aclarar que para ver estas incidencias se debe ingresar con las siguientes credenciales:
  * Email: tutor-cantu-galvez-week1@yopmail.com
  * Password: misw4301CantuGalvez


### Retrospectiva general del proyecto

A lo largo del curso, se aprendieron diferentes herramientas, metodologías y conceptos para la aplicación de diferentes
estrategias de pruebas, por ejemplo pruebas manuales, exploratorias, E2E, VRT y escenarios de datos. Los conceptos
aprendidos son de gran utilidad para asegurar la correcta implementación de herramientas web, en este curso se tuvo
la oportunidad de probar la aplicación Ghost, de la cual se pudo aprender su arquitectura, funcionalidades principales
y a su vez se encontraron errores en la version 3.41.1, los cuales fueron reportados en un registro de incidencias
en GitHub.

Los conceptos anteriormente descritos son de vital importancia para asegurar la calidad de la implementación y ejecución
de una aplicación.

Adicionalmente, se muestran los puntos más importantes dentro de la retrospectiva utilizando la metodología DAKI:


|DROP|ADD|
|:-:|:-:|
|-No cambiar la estructura de los pool de datos a ingresar en algunos de los escenarios de validación, ya que hay gran cantidad de tipos de datos.|-Definir desde el inicio las herramientas de prueba que se utilizarán.​|
|-Falta de análisis detallado de la plataforma a probar desde el inicio.|-Conocer la aplicación con una exploración inicial para definir la estrategia de pruebas desde el inicio y poder ejecutarla lo más pronto posible.​|
|-No hacer pausas activas durante el desarrollo de funcionalidades.|-Extraer los escenarios repetitivos de la implementación de pruebas para evitar repetición de código|
|||
|||
|-Comunicación permanente antes, durante y después de hacer cambios en el repositorio.|-Planteamiento de los casos para los diferentes tipos de pruebas.|
|-Coordinación en los procesos de desarrollo para que las funcionalidades tengan coherencia.|-Mejora en la implementación de casos de prueba para funcionalidades para realizar una persona las que sean relacionadas o similares.|
|-La puntualidad fue clave para el correcto desarrollo.||
|**KEEP**|**IMPROVE**|



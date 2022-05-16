## Reporte Semana 6 - APB Ghost 3.41.1 y 4.44.0

### Mejoras respecto de Semana 5
De acuerdo a la retroalimentación brindada por nuestro tutor realizamos las siguientes modificaciones en pro de mejorar los resultados obtenidos y la ejecución de las pruebas.

- Los reportes semanales se unificaron, estos ya no se encuentran en el `README.md`, sino registrados en esta Wiki.
- Se unificaron los múltiples repositorios entregados en la semana 5, y se crearon scripts para automatizar las tareas de ejecución de las pruebas.
- Se clarificaron las instrucciones del `README.md` para facilitar la ejecución de las pruebas, indicando la versión de Node utilizada.
- Se hizo uso de contenedores de Docker para evitar cambios de puerto para la ejecución de las pruebas.
- Se realizó revisión de los escenarios, probando en distintas máquinas host la ejecución de los mismos.

### Tareas específicas de Semana 6
Con base en los criterios de evaluación suministrados, se ejecutaron las siguientes tareas:
- Habilitar la toma de screenshots durante la ejecución de los 40 escenarios presentados previamente.
- Adaptación y ejecución de 10 escenarios para correr en la versión 4.44.0 de Ghost, además de la previamente analizada 3.41.1.
- Ejecución de prueba de regresión visual y generación de reporte HTML con BackstopJS
- La ejecución se realizó en cuatro computadores con las siguientes configuraciones:

#### Configuración de equipos de pruebas
- Luis Miguel

|Característica|Especificación|
|:----|:----:|
|Marca|Lenovo|
|Referencia|Lenovo Legion 5 Pro 16ACH6H|
|Sistema Operativo|Ubuntu 22.04LTS|
|Procesador|AMD® Ryzen 7 5800h with radeon graphics × 16|
|RAM|16,0 GB|
|Tarjeta Gráfica|NVIDIA Corporation GA104M [GeForce RTX 3070 Mobile / Max-Q] / AMD® Renoir|
|Node.js|14.19.2|
|npm|6.14.17|
|Docker version|Docker version 20.10.16, build aa7e414|
|containerd|1.6.4|
|JDK|openjdk 11.0.15 2022-04-19|
||OpenJDK Runtime Environment (build 11.0.15+10-Ubuntu-0ubuntu0.22.04.1)|
||OpenJDK 64-Bit Server VM (build 11.0.15+10-Ubuntu-0ubuntu0.22.04.1, mixed mode, sharing)|
|ADB|Android Debug Bridge version 1.0.41|
||Version 28.0.2-debian|
||Installed as /usr/lib/android-sdk/platform-tools/adb|

- Diego

|Característica|Especificación|
|:----|:----:|
|Marca|Apple|
|Referencia|MacBook Pro (14", 2021)|
|Sistema Operativo|MacOS Monterey 12.1|
|Procesador|Apple M1 Pro|
|RAM|16,0 GB|
|Tarjeta Gráfica|Apple M1 Pro|
|Node.js|14.19.2|
|npm|8.9.0|
|Docker version|Docker version 20.10.14|
|containerd|1.5.11|
|JDK|openjdk 1.8.0_302|
||OpenJDK Runtime Environment (Temurin)(build 1.8.0_302-b08)|
||OpenJDK 64-Bit Server VM (Temurin)(build 25.302-b08, mixed mode)|
|ADB|Android Debug Bridge version 1.0.41|
||Installed as   brew install android-platform-tools
|
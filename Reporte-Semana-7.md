## Reporte Semana 7 - APB Ghost 3.41.1

### Tareas específicas de Semana 7
Con base en los criterios de evaluación suministrados, se ejecutaron las siguientes tareas:
- Se generaron 120 escenarios, distribuidos de acuerdo a lo mostrado en la tabla líneas abajo. Cada integrante realizó 30 escenarios a fin de distribuir la carga semanal y profundizar los conocimientos respecto de los conceptos brindados en las lecciones de la semana.
- Adaptación de paso a paso para la ejecución de los tests. Actualizadas las indicaciones en el README.md del repositorio base.
- Se registraron las incidencias encontradas, en GitHub Issues.
- La ejecución se realizó en las mismas máquinas y configuraciones de la entrega de la [Semana 6](Reporte-Semana-6)

#### Escenarios

|Integrante Equipo|Estrategia Generación Datos|Herramienta Utilizada|Funcionalidad Probada|Cantidad|Integración con Pruebas|
|:----:|:----:|:----:|:-----:|:-----:|:-----|
|Alonso Cantu|Datos aleatorios|[Faker](https://fakerjs.dev/)|Registro de Usuario (Login)|5|Se utilizó la herramienta Faker para poder generar datos aleatorios al momento de ejecutar las pruebas, una de las funcionalidades principales que se utilizaron fue `faker.lorem.sentence();`|
||Data Pool a priori|[Generate Data](https://generatedata.com/generator)|Registro de Usuario (Login)|25|La herramienta generator sirvio para crea datos y poder almacenarlos en un un archivo .json para utilizar ese datapool a priori en la mayor parte de los escenarios.|
|Luis Miguel Guzman|Data Pool a priori|[Mockaroo](https://www.mockaroo.com/)|Creación y Edición de Páginas|10|Mockaroo provee una interfaz sencilla para generación de datos de distintos tipos, se aprovechó para crear carácteres extraños, cadenas de caracteres largas, URLs y fechas en formatos no internacionales. Un total de 10 registros organizados en un arreglo de un archivo .json que fue importado directamente en el archivo de pruebas.|
||Data Pool generado dinámicamente|[Faker](https://fakerjs.dev/)|Creación y Edición de Páginas|10|Se creó una función generadora de datos dinámicos, y adicionalmente se hizo uso de la función random para seleccionar un dato al azar.|
||Datos aleatorios|[Faker](https://fakerjs.dev/)|Creación y Edición de Páginas|10| Faker se instaló como una librería del proyecto, importable desde cualquier módulo, la generación de datos es demasiado versatil. Los datos generados se generaron durante ejecución de pruebas, es decir, en runtime.|
|Diego Eslava|Datos aleatorios|[Faker](https://fakerjs.dev/)|Creación y Edición de Tags (Internos y Públicos)|30|Se utilizó la herramienta faker para la creación de datos aleatorios durante el tiempo de ejecución de la prueba, con las funcionalidades `faker.lorem.word();` para simular un nombre corto, `faker.lorem.paragraph();` para simular un párrafo o una descripción, `faker.internet.url();` para simular una dirección de página web y `faker.internet.mail();` para simular una dirección de correo. Estos datos se generaban aleatoriamente cada vez que se corren las pruebas.|
|Camilo Galvez|Data Pool a priori|[Generate Data](https://generatedata.com/generator)|Opciones Generales panel de administración|10|Se genera un arreglo de objetos (Pool de datos) a través de la herramienta [Generate Data](https://generatedata.com/generator) con los campos para escenarios válidos e invalidos y se guarda en el directorio del proyecto. Dicho archivo se importará una al inicio de la ejecución de las pruebas, para ser utilizada en los escenarios que utilizan esta estrategia de generación de datos.|
||Data Pool generado dinámicamente|[Faker](https://fakerjs.dev/)|Opciones Generales panel de administración|10|Se genera un arreglo de objetos (Pool de datos) antes de correr las pruebas, utilizando la herramienta [Faker](https://fakerjs.dev/) para rellenar los campos de los escenarios válidos e inválidos. Dicho pool de data será utilizado en los escenarios que utilizan esta estrategia de generación de datos.|
||Datos aleatorios|[Faker](https://fakerjs.dev/)|Opciones Generales panel de administración|10|Al momento de que se corra cada escenario de prueba, cuando se necesita un dato generado aleatoriamente, se realiza al vuelo utilizando la herramienta [Faker](https://fakerjs.dev/)|
||||**Total**|**120**||

### Pros y Contras de las tecnologías utilizadas

#### Faker
* Pros
  * API de generación de datos bastante intuitiva y predecible.
  * Permite generar distintos tipos de datos, aplicables a distintas pruebas.
  * Se generan datos aleatorios distintos de manera rápida con un llamado sencillo y fácil de entender.

* Contras
  * La forma más sencilla de conocer cómo viene estructurado un tipo de dato hacer un log del dato, para entender qué genera exactamente.
  

#### Mockaroo
* Pros
  * La interfaz web te permite visualizar rápidamente cómo se van a generar los datos.
  * Permite descargar en distintos formatos de archivo

* Contras
  * Aparentemente no permite generar más de 5 campos.

#### Generate Data
* Pros
  * Genera arreglo de datos con la cantidad que uno desea
  * Permite bajar el arreglo de datos en varios formatos (JSON, XML, CSV, etc)
  * Permite amplia modificación en la variabilidad de datos generados
* Contras
  * Pocos tipos de datos ofrecidos para la generación


## Reporte Semana 5 - ABP Ghost 3.41.1

### Funcionalidades Bajo Pruebas

- Login de un usuario existente
- Login de un nuevo usuario
- Gestionar Tags
- Gestionar Staff
- Gestionar páginas
- Creación de cuenta de administración

### Descripción de escenarios

#### Escenarios Alonso [Entrega Semana 5](https://github.com/acantu297366/escenarios-pruebas-semana-5/tree/master/escenarios-alonso)

1. Crear cuenta con un correo no válido
2. Crear crear con una contraseña no válida
3. Crear login sin título para el blog
4. Crear login sin nombre para el usuario
5. Crear cuenta con todos los campos ingresados

#### Escenarios Diego [Entrega Semana 5](https://github.com/acantu297366/escenarios-pruebas-semana-5/tree/master/escenarios-diego)

6. Crear una cuenta y crear un tag nuevo
7. Hacer login y Editar un tag
8. Hacer login y eliminar un tag
9. Hacer login e invitar un miembro del staff
10. Hacer login y revocar invitación de un miembro del staff.

#### Escenarios Luis Miguel [Entrega Semana 5](https://github.com/lmguzmanp/MISW-4103_Ghost_Kraken/commit/f47b14492df0a3860960edbbd0db28f85f597883)

11. Crear una página y publicarla tras crear una cuenta de administrador
12. Actualizar el título de una página y publicarla
13. Actualizar la URL de una página previamente creada
14. Visitar una página como usuario visitante
15. Eliminar una página como administrador y verificar que deje de existir

#### Escenarios Camilo [Entrega Semana 5](https://github.com/acantu297366/escenarios-pruebas-semana-5/tree/master/escenarios-camilo)
16.  Activar y desactivar modo nocturno
17.  Editar nombre y descripción del blog
18.  Agregar un nuevo submenú al navbar
19.  Editar links de las redes sociales
20.  Interactuar con la integración AMP

### Pros y Contras de las tecnologías utilizadas

#### Kraken
|Pros|Contras|
|----|-------|
|Tiene un fácil funcionamiento.|Dificultades para su instalación.|
|Está basado en herramientas muy utilizadas como Cucumber.|A veces no reconoce instrucciones o se le dificulta.|
|Permite visualizar fácilmente la interfaz gráfica durante la ejecución de las pruebas.|Tiene una ejecución lenta.|
||Ejecución límitada, no es posible la elección de algún browser en especifico, si se desea hacer debug del tipo step-by-step|

#### Playwright
|Pros|Contras|
|----|-------|
|Tiene un fácil funcionamiento.|Hay que especificar para que tome capturas de pantalla.|
|Tiene una ejecución rápida e intutitva.|No es muy gráfico.|
|Reconoce las instrucciones de manera fácil.|No especifica de manera exacta el error cuando falla cuando se escriben mal las instrucciones.|
|Reconoce la profundidad de los elementos en HTML de manera rápida y fácil.|Algunos selectores solo funcionan en modo step-by-step y no en modo ejecución rápida.|

#### Cypress
|Pros|Contras|
|----|-------|
|Es la herramienta más fácil de usar.|No reconoce muy bien la profundidad de los elementos HTML por lo que toca especificar detalladamente, por lo que complica el tipado.|
|Tiene una ejecución rápida e intutitva.|No es muy gráfico.|
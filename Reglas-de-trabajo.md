Ramas

| Nombre rama          | Propósito      |
|------------------------|--------------|
|Main| rama permanente de producción|
|Release| rama temporal de pre-producción|
|Develop| rama permanente para integrar los desarrollos|
|HU<<número historia>><<número de la tarea jira>>| rama temporal de desarrollo de funcionalidades|

Acuerdos

| Acción          | Quién        | Cuándo     | Dónde | 
|------------------------|--------------|-----------------|-------------|
|Clonación del repositorio centralizado|Todo el equipo|16 de Octubre|En las máquinas locales|
|Creación de issue especificando la HU, la identificación de la tarea, **su responsable, una etiqueta y el proyecto asociado** Ej: HU1_TVM1|Todo el equipo|Al iniciar el desarrollo del HU|En el repositorio centralizado|
|Creación rama Develop|Todo el equipo|Antes de iniciar el desarrollo|En el repositorio centralizado|
|Creación rama por HU desde la rama Develop. La rama debe llamarse igual a la HU|Todo el equipo|Al iniciar el desarrollo del HU|En el repositorio local|
|Manejar el avance y resolución de los issues en el flujo de trabajo de Github|Todo el equipo| Durante el proceso de desarrollo del HU|En el repositorio centralizado|
|Realizar un commit. **Al final del comentario colocar la referencia al id del issue, ej: '.. #3'**|Todo el equipo|1. Al definir la prueba (Rojo) 2. Al implementar el código (verde) 3. Al realizar refactoring del código (Azul).|En el repositorio local|
|Realizar un push a la rama|Todo el equipo|Después de realizar un commit|A la rama temporal que se encuentra en el repositorio remoto de la HU|
|Realizar un merge a la rama Develop desde la rama temporal HU|Todo el equipo|Al cumplir con los criterios de aceptación de la HU y cuando todos los test estén (Verde)|Al repositorio centralizado remoto|
|Realizar pull de cambios|Todo el equipo|Después de haber hecho un merge a la rama Develop|En el repositorio local (Rama Develop)|
|*Resolver conflictos en caso de presentarse al hacer Merge|Todo el equipo|Después de haber hecho un merge a la rama Develop|En el repositorio local (Rama Develop)|
|Creación de rama temporal Release|Todo el equipo|Después de que todas las HU hayan hecho merge en Develop.|En el repositorio centralizado remoto|
|Merge de rama temporal Release a Main|Todo el equipo|Después de que la rama Develop haya pasado todas las pruebas|En el repositorio centralizado remoto|
|Realizar pull de cambios|Todo el equipo|Después de haber hecho un merge en el repositorio remoto|En el repositorio local|
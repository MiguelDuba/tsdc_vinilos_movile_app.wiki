## Burndown chart
<img width="865" alt="BurndownChart2" src="https://user-images.githubusercontent.com/98785714/204178102-b82c860f-68f2-4af4-b4c2-7ee9bef2fe94.png">

Se evidencia una mejora significativa en la cantidad de puntos de historia de usuario desarrollados durante el segundo sprint. Esto demuestra las capacidades del equipo para organizar el tiempo disponible y priorizar las historias de mayor complejidad. Si se compara con el sprint 1, el equipo fue más eficiente.

## APK de avance Sprint 2
[app-debug.apk.zip](https://github.com/MiguelDuba/tsdc_vinilos_movile_app/files/9999831/app-debug.apk.zip)

----------------------------------------
## Resultado de la estrategia de pruebas
A nivel de ui no se encuentran errores; ya que todas las pruebas son positivas la aplicación cumple en los tests de extremo a extremo donde se prueban las funcionalidades descritas en las HU, a continuación se muestra un reporte tomado de gradle:

<img width="848" alt="Captura de Pantalla 2022-11-20 a la(s) 21 22 14" src="https://user-images.githubusercontent.com/98660161/202947843-3dffdab4-0aae-478f-a4a9-175e8c0f3a84.png">

<img width="602" alt="Captura de Pantalla 2022-11-20 a la(s) 21 21 38" src="https://user-images.githubusercontent.com/98660161/202947514-43e17faa-9327-4469-aabf-f00f51280114.png">

### Perfilamiento de la app
Se muestra el perfilamiento de la app mediante la herramienta *Profiler* de android studio, donde se muestra el desempeño de la CPU, memoria y energía al realizar cambio en actividades y fragmentos tanto de listado como de detalle, lo cual se puede observar en la zona superior de las imagenes en los eventos generados por el usuario

<img width="1200" alt="Captura de Pantalla 2022-11-20 a la(s) 21 40 18" src="https://user-images.githubusercontent.com/98660161/202951716-8e3d3bbb-13f0-4cf3-8625-64988751e1c2.png">

#### Detalle CPU
<img width="927" alt="Captura de Pantalla 2022-11-20 a la(s) 21 40 56" src="https://user-images.githubusercontent.com/98660161/202951804-ce9baa72-c584-4c57-80be-9e6f64bcf462.png">

### Detalle memoria
<img width="775" alt="Captura de Pantalla 2022-11-20 a la(s) 21 41 55" src="https://user-images.githubusercontent.com/98660161/202951912-6489df7f-8829-468f-8980-96c89157d285.png">

### Detalle energía
<img width="1200" alt="Captura de Pantalla 2022-11-20 a la(s) 21 42 44" src="https://user-images.githubusercontent.com/98660161/202951999-337b4da1-667f-4c89-9156-d67c802b2aa5.png">






----------------------------------------
## Lint e inspección de código

A continuación se muestra el resultado de la inspección de código completa realizada con lint en android studio

<img width="642" alt="Captura de Pantalla 2022-11-20 a la(s) 22 07 43" src="https://user-images.githubusercontent.com/98660161/202954869-0bfa97dd-bb75-487a-b8b3-9bc199cda67d.png">

Se procede a eliminar los recursos no utilizados en la aplicación, donde destacan layouts, items en **strings.xml** y temas inutilizados en la app

<img width="596" alt="Captura de Pantalla 2022-11-20 a la(s) 22 18 31" src="https://user-images.githubusercontent.com/98660161/202955859-456c8d63-ae71-4bda-9f19-e41d9ea84327.png">

A continuación se muestran problemas de optimización en el **NetworkServiceAdapter** ya que se crea la variable **item** dentro del ciclo, lo cual induce en un gasto de memoria al crear multiples veces la variable item.

<img width="753" alt="Captura de Pantalla 2022-11-20 a la(s) 22 28 09" src="https://user-images.githubusercontent.com/98660161/202959850-5df09356-b9cd-4e35-98c2-526ec92f9ed6.png">

Se extrae la variable item en las funciones **getAlbums()** **getArtists()** **getCollectors()** con el fin de crear una única variable en memoria para cambiar constantemente su valor en vez de crear una nueva variable en cada iteración

<img width="754" alt="Captura de Pantalla 2022-11-20 a la(s) 22 34 58" src="https://user-images.githubusercontent.com/98660161/202960349-5e7c270b-80f0-4cd7-8bf9-756da2c3f92d.png">



----------------------------------------




## Diseño de Arquitectura
### Diagrama de componentes

<img width="811" alt="ModeloComponentes" src="https://user-images.githubusercontent.com/98785714/199107586-88db1687-8ada-42df-9718-7d1dd5807935.png">

### Diagrama de clases

![class-diagramVinilosMobile](https://user-images.githubusercontent.com/98785714/199114780-9c454376-595c-4e83-a103-a8d1d2fb8ab7.png)

### Diagrama de paquetes

<img width="1292" alt="MobilePackg" src="https://user-images.githubusercontent.com/98785714/199126851-85f00e2a-04ad-47c0-b552-a00ee444a867.png">



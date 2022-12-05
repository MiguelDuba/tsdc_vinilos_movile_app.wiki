## APK de avance Sprint 3
[app-debug.apk.zip](https://github.com/MiguelDuba/tsdc_vinilos_movile_app/files/9999831/app-debug.apk.zip)

----------------------------------------
## Accesibilidad
### Informe generado con el estado inicial
![Slide1](https://user-images.githubusercontent.com/98785714/205463239-6e9bf403-7b28-475a-a61e-42bdcc09f22a.jpg)

### Informe generado luego de los ajustes realizados

- Se añadió el atributo contentDescription a cada uno de los elementos de la interfaz gráfica.
- Se mejoró el contraste de color entre el texto y el fondo, así como entre las imágenes y el fondo.

![Slide3](https://user-images.githubusercontent.com/98785714/205505793-8b2c7fd9-3a1e-412f-94d3-ab6aae1b96ba.jpg)

Estas mejoras permiten a las personas con discapacidad visual, acceder con mayor facilidad al contenido de la aplicación.

## Resultado de la estrategia de pruebas
### Pruebas de exploración en Firebase

- Resultado Robo
<img width="654" alt="Captura de pantalla 2022-12-04 a la(s) 11 55 09 a m" src="https://user-images.githubusercontent.com/98785714/205504545-7ae48500-e419-4851-be04-f0bb324f2a82.png">

- Resultado video
[Link del video](https://user-images.githubusercontent.com/98785714/205504293-4bd54742-8b30-4116-b941-993e498a194e.mp4)
- Resultado Rendimiento

Se evidencia que en el segundo 11, momento para el cual la TestBase estaba recorriendo el listado de Álbum, La aplicación llega a su máximo consumo de CPU superando el 10% de CPU. Posteriormente, este valor decrece precipitadamente debido a la implementación de corrutinas. En cambio, el consumo de memoria RAM se mantuvo con una tendencia creciente hasta el segundo 44. Momento en el que la aplicación retrocede al listado de artistas.

<img width="1193" alt="Captura de pantalla 2022-12-04 a la(s) 11 55 35 a m" src="https://user-images.githubusercontent.com/98785714/205504560-78e6bf86-a0c3-41aa-8897-f0f48bbf527e.png">
<img width="1198" alt="Captura de pantalla 2022-12-04 a la(s) 11 56 03 a m" src="https://user-images.githubusercontent.com/98785714/205504591-17f088ba-36db-4048-8948-b7d23a1e104a.png">
- Resultado Accesibilidad
<img width="1196" alt="Captura de pantalla 2022-12-04 a la(s) 11 56 42 a m" src="https://user-images.githubusercontent.com/98785714/205504608-72a8f051-59b7-4f84-8a55-2e9c261a9e08.png">

### Resultado pruebas aleatorias
Se usó un dispositivo Samsung J5 Prime
<img width="1380" alt="Monkey" src="https://user-images.githubusercontent.com/98785714/205524765-ee8cf656-9c11-4fc1-8e9b-f56458b9b41f.png">

Durante la prueba se evidencian las acciones del Monkey en la aplicación
![Slide1](https://user-images.githubusercontent.com/98785714/205525072-063623bb-a1b8-46e3-ba0f-b354e0174e85.jpg)

### Resultado pruebas E2E con Espresso
A nivel de ui no se encuentran errores; ya que todas las pruebas son positivas la aplicación cumple en los tests de extremo a extremo donde se prueban las funcionalidades descritas en las HU, a continuación se muestra un reporte tomado de gradle:

<img width="1032" alt="Captura de pantalla 2022-12-04 a la(s) 19 49 18" src="https://user-images.githubusercontent.com/98660161/205526692-a30678b8-b68e-4496-9f76-ceab9feeb252.png">

<img width="597" alt="Captura de pantalla 2022-12-04 a la(s) 19 45 39" src="https://user-images.githubusercontent.com/98660161/205526605-8701f109-0ec3-466a-af2e-afbf4306c6d2.png">

### Perfilamiento de la app
Se muestra el perfilamiento de la app mediante la herramienta *Profiler* de android studio, donde se muestra el desempeño de la CPU, memoria y energía al realizar cambio en actividades y fragmentos tanto de listado como de detalle, lo cual se puede observar en la zona superior de las imagenes en los eventos generados por el usuario

<img width="1200" alt="Captura de pantalla 2022-12-04 a la(s) 19 00 23" src="https://user-images.githubusercontent.com/98660161/205523931-7a14be5f-b5b9-44a0-8169-3b9c09c053f7.png">

#### Detalle CPU

Gracias al uso de fragmentos se puede observar que siempre que realizamos click en artistas, coleccionistas o album, el dispositivo libera la cpu para utilizarla en lo correspondiente al siguiente fragmento, por lo tanto se ve que no se va a cumulando en el tiempo.

<img width="924" alt="Captura de pantalla 2022-12-04 a la(s) 19 00 42" src="https://user-images.githubusercontent.com/98660161/205523958-8ff07e8c-c33c-4ef0-8329-5d9f3a052099.png">

#### Detalle memoria

Al comenzar a hacer clicks en los fragmentos de artista y coleccionista, aumenta la memoria del dispositivo, en el cual se llega a un pico de *102.7 MB*, donde el *código, native y Java* son las partes que más consumen en la app.

<img width="739" alt="Captura de pantalla 2022-12-04 a la(s) 19 01 01" src="https://user-images.githubusercontent.com/98660161/205523969-7a9c745f-4ce9-40d8-a682-ac1713611a7d.png">

#### Detalle energía
Se muestra que el consumo de energía a lo largo de la interacción con la aplicación se comporta de forma constante, y se puede evidenciar un *consumo mínimo de energía*.

<img width="1154" alt="Captura de pantalla 2022-12-04 a la(s) 19 01 12" src="https://user-images.githubusercontent.com/98660161/205523979-297757fd-7dbd-48af-bc54-e2e3d18e88ae.png">


----------------------------------------
## Lint e inspección de código

A continuación se muestra el resultado de la inspección de código completa realizada con lint en android studio, donde se tienen en cuenta las **HU del Sprint 3**

<img width="611" alt="Captura de pantalla 2022-12-04 a la(s) 19 19 43" src="https://user-images.githubusercontent.com/98660161/205524793-65951ccb-9adc-4010-8847-1f95e2c63069.png">

Se procede a eliminar los recursos no utilizados en la aplicación, donde destacan layouts, items en **strings.xml** y colores inutilizados en la app

<img width="468" alt="Captura de pantalla 2022-12-04 a la(s) 19 21 44" src="https://user-images.githubusercontent.com/98660161/205524902-1aa12dcc-4f39-4430-bee8-ec69581f7f29.png">

Para esta iteración no se realizaron **Microoptimizaciones** ya que se realizó una revisión del código en la cual se adoptaron buenas prácticas de optimización implementadas en la iteración 2

----------------------------------------

## Diseño de Arquitectura
### Diagrama de componentes

<img width="811" alt="ModeloComponentes" src="https://user-images.githubusercontent.com/98785714/199107586-88db1687-8ada-42df-9718-7d1dd5807935.png">

### Diagrama de clases

![class-diagramVinilosMobile](https://user-images.githubusercontent.com/98785714/199114780-9c454376-595c-4e83-a103-a8d1d2fb8ab7.png)

### Diagrama de paquetes

<img width="1292" alt="MobilePackg" src="https://user-images.githubusercontent.com/98785714/199126851-85f00e2a-04ad-47c0-b552-a00ee444a867.png">



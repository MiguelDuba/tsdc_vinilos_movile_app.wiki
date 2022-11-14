# Estrategia de Pruebas
## Integrantes
* Mateo Olaya
* Daniel Santiago Vivas Suarez
* Ismael Dominguez Bejarano
* Miguel Dueñas
# Aplicación Bajo Pruebas
**Nombre Aplicación:** Vinilos App<br/>
**Versión:** 1.0.0<br/>
**Descripción:** Vinilos es una aplicación que permite obtener información sobre artistas, coleccionistas y álbumes. 
# Funcionalidades Core
* Lista Artistas
* Obtener información del artista
* Lista álbumes del artista 
* Listar coleccionistas
* Listar álbumes
* Obtener información del álbum
* Crear álbum
* Asociar canción a un álbum
# Diagrama de Arquitectura
### Diagrama de componentes

<img width="811" alt="ModeloComponentes" src="https://user-images.githubusercontent.com/98785714/199107586-88db1687-8ada-42df-9718-7d1dd5807935.png">

### Diagrama de clases
![class-diagramVinilosMobile](https://user-images.githubusercontent.com/98785714/199114780-9c454376-595c-4e83-a103-a8d1d2fb8ab7.png)

### Diagrama de paquetes
<img width="1292" alt="MobilePackg" src="https://user-images.githubusercontent.com/98785714/199126851-85f00e2a-04ad-47c0-b552-a00ee444a867.png">

## Modelo GUI
![vinilos_app_flow](https://user-images.githubusercontent.com/99231350/198908611-09b16fd7-295b-4ced-9f52-c38b39879102.jpg)
# Contexto de la estrategia de pruebas
## Objetivos:
* Detectar errores en la implementación del diseño de la aplicación.
* Detectar errores en las funcionalidades core
## Duración de la iteración de pruebas
Se plantea que para esta primera iteración se realizarán pruebas los viernes dedicando dos horas.
![image](https://user-images.githubusercontent.com/99231350/198908664-c168401c-da68-402f-b504-326753bfb4d7.png)
# Presupuesto de pruebas
## Recursos Humanos
Para ejecutar esta estrategia de pruebas se plantea tener 4 ingenieros con un experiencia media en la automatización de prueba en donde cada uno de ellos realizará las pruebas sobre diferentes dispositivos y en diferentes funcionalidades de la aplicación, además cada uno de ellos aplicará diferentes tipos de pruebas.
Para esta iteración se plantean la pruebas de manuales sobre cada una de las funcionalidades, pruebas de API, además de pruebas unitarias, se considera un cronograma propuesto para el desarrollo de pruebas como se muestra a continuación:<br/>
Iteración #1
* Tester 1: Pruebas manuales
* * Listar artistas
* Tester 2: Pruebas manuales
* * Obtener información del artista
* Tester 3: Pruebas Unitarias
* * Listar artistas
* * Obtener información del artista
* Tester 4: Pruebas de API
* * Listar artistas
* * Obtener información del artista
## Recursos Computacionales
Para realizar las pruebas se hará uso del emulador de Android para realizar las pruebas en 3 tipos de celulares android, por lo que cada uno de los ingenieros hará uso de propio computados, pero las pruebas se van a enfocar en el modelo del celular.
* Samsung Galaxy S22
* * Pantalla: 153.9mm (6.1" rectángulo completo) / 149.9mm (5.9" esquinas redondeadas)
* * Wifi: 802.11 a/b/g/n/ac/ax 2.4G+5GHz, HE80, MIMO, 1024-QAM
* * Demás especificaciones [Galaxy-S22](https://www.samsung.com/co/smartphones/galaxy-s22/specs/)
* Huawei P30
* * Pantalla: 6.1 inches, 91.3 cm2 1080 x 2340 pixels
* * Wifi: 802.11 a/b/g/n/ac, dual-band, Wi-Fi Direct, hotspot
* * Demás especificaciones [P30](https://www.gsmarena.com/huawei_p30-9530.php)
# TNT (Técnicas, Niveles y Tipos) de pruebas:
**Objetivo:**  Detectar errores en la implementación del diseño de la aplicación
* Tipo: 
* * Funcional: Se espera encontrar errores en la implementación de la UI
* * Positivas: La aplicación debe mostrar el diseño planteado
* * Negativas: Los errores en la muestra del diseño de la app
* * Caja Negra: Las pruebas se realizan con base en salidas o resultados de la app
* * Caja Blanca: Se revisa cómo fue implementada la interfaz en la app
* Nivel: 
* * Unidad: Revisar cada una de las pantallas implementadas
* * Integración: Se busca que las pantalla muestre la información planteada
* * Sistema: Se busca evaluar la implementación de las pantallas en cada uno de los dispositivos.
* Técnicas:
* * Pruebas con Espresso
* * Pruebas manuales
* * Pruebas con cada uno de los dispositivos.
**Objetivo:** Detectar errores en las funcionalidades core
* Tipo: 
* * No Funcional: Se hallan errores en la funcionalidades implementadas
* * Caja Blanca: Se revisa como está codigo par validar la implementación
* Nivel: 
* * Aceptación: Se busca validar los criterios de aceptación de las funcionalidades
* Técnicas:
* * Pruebas manuales
# Distribución de Esfuerzo
Para las pruebas hemos distribuido que:
## ### Pruebas manuales:
* Dos tester se encargaran de realizar pruebas manuales sobre las funcionalidades de la aplicación, durante toda la iteración.
## Pruebas unitarias:
* Un tester para realizar las pruebas unitarias sobre cada una de las pantallas, durante toda la iteración. 
## Pruebas de API:
* Un tester para realizar las pruebas sobre las API, durante toda la iteración 

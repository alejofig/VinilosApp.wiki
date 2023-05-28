# Prueba ejecutada
Se ejecuto la aplicacion antes y despues de aplicar las microoptimizaciones realizando los siguentes pasos


* Abrir Aplicación selecionar un album
* voler a la vista de lista de albums
* Navegar a la lista de artistas
* Selecionar un Artista
* Navegar a la lista de coleccionistas

## Dispositivos utilizados

| Dispositivo| Especificaciones |
|--------|------|
| Xiaomi MI 9 SE | Octa Core 2,8Ghz - 6 RAM - Android 10 |

## Analisis dispositivo #1
### Reporte de uso de CPU dispositivo 1
![cpu_m1](https://github.com/alejofig/VinilosApp/assets/32364385/1c5f92aa-202b-4894-8a06-6385ebf57b68)

En el reporte se pueden ver 5 picos de uso en la CPU estos ocurren cuando se realizan acciones que cambian la interfas en el caso despues de aplicar las microoptimizaciones se ve que los picos consumen:

En el reporte se pueden ver 5 picos de uso en la CPU estos ocurren cuando se realizan acciones que cambian la interfas en el caso despues de aplicar las microoptimizaciones se ve que los picos consumen:

* 15% cpu de applicacion, 14% cpu otros procesos - ver detalle album
* 22% cpu de applicacion, 17% cpu otros procesos -  volver a la lista
* 15% cpu de applicacion, 23% cpu otros procesos - ver la lista de artistas
* 16% cpu de applicacion, 23% cpu otros procesos -  ver detalle album
* 16% cpu de applicacion, 24% cpu otros procesos -  vovvel lista artistas

Ademas de los picos tambien se encontraron los siguentes hallazgos respecto al uso de la CPU

* El consumo de la CPU cuando la aplicacion se mantenia sin uso (IDLE) fue al rededor del **3-4%** de consumo de CPU
* El consumo general de CPU del dispositivo durante toda la prueba siempre fue mayor a **20%**
* De otros procesos el pico maximo de CPU fue de **51%** en el segundo **8.29**

## Reporte uso de memoria dispositivo 1
![image](https://github.com/alejofig/VinilosApp/assets/32364385/73631fbe-7463-4d5a-b4f8-206558439fe4)
En el uso de memoria se puede ver como aumenta cuando se navegan a las diferentes actividades, en este caso el consumo de memoria en la aplicación tuvo un maximo de **29.1Mb** y un minimo de **26.7Mb** de la aplicación:
Respecto a la memoria total del dispositivo se encontro un minimo de **138.7Mb** al iniciar la aplicación y un maximo de **219,4 Mb** al final de la prueba, ademas se puede ver como se reduce la memoria al rededor de unos **20Mb** cuando actua el garbage collector

## Reporte uso de Red
![image](https://github.com/alejofig/VinilosApp/assets/32364385/2d0e3cd2-17cb-4aba-8ab9-8789cb397950)

Durante las pruebas se pueden ver los eventos de red en este caso se ejecutnan los eventos de:

* detalle Album
* Artistas
* Detalle Artista
* Coleccionistas

las peticiones de lista de albums no se realizaron porque se mantenian almacenados los datos en cache, la velocidad de las transmisiones fue al rededor de 0.7kb/s

 
# Prueba ejecutada 2
Se ejecuto la aplicacion antes y despues de aplicar las microoptimizaciones realizando los siguentes pasos

* Abrir Aplicación selecionar un album
* voler a la vista de lista de albums
* Navegar a la lista de artistas
* Selecionar un Artista
* Navegar a la lista de coleccionistas

## Dispositivos utilizados

| Dispositivo| Especificaciones |
|--------|------|
| Samsung S22+ |Snapdragon 8 Gen 1 Octa-Core de 2.99GHz - 8Gb RAM - Android 13 |

## Analisis dispositivo #2
### Reporte de uso de CPU dispositivo 2
<img width="1006" alt="image" src="https://github.com/alejofig/VinilosApp/assets/32213352/32f1fc5e-e39c-4f32-8cbb-ed91106b5005">


En el reporte se ven 6 picos que corresponden a: 

* 15% cpu de applicacion, 14% cpu otros procesos - ver detalle album
* 23% cpu de applicacion, 17% cpu otros procesos -  volver a la lista
* 22% cpu de applicacion, 23% cpu otros procesos - ver la lista de artistas
* 20% cpu de applicacion, 23% cpu otros procesos -  ver detalle album
* 16% cpu de applicacion, 24% cpu otros procesos -  volver lista artistas
* 20% cpu de applicacion, 23% cpu otros procesos -  ver coleccionistas


Otros hallazgos importantes fueron:

* El consumo máximo de CPU durante toda la prueba fue de 23%.


## Reporte uso de memoria dispositivo 2
<img width="833" alt="image" src="https://github.com/alejofig/VinilosApp/assets/32213352/acdac9ad-b1b3-42f4-be29-83b0c018177f">

La memoria tiene un uso máximo total de 320Mb y mínimo de 220Mb. Además, el uso de cache se verifica como aumenta el uso de memoria.

## Reporte uso de Red
<img width="1491" alt="image" src="https://github.com/alejofig/VinilosApp/assets/32213352/34077b08-1c1c-43f2-acd1-1040334f3434">
Durante las pruebas se pueden ver los eventos de red en este caso se ejecutnan los eventos de:

* Ver album
* Detalle album
* Artistas
* Detalle Artistas

Las peticiones hechas sumaron 4kb.


# Prueba ejecutada 3
Se ejecuto la ultima version de la aplicación opteniendo los siguientes resultados


* Abrir Aplicación selecionar un album
* Crear un comentario
* voler a la vista de lista de albums
* Navegar a la lista de artistas
* Selecionar un Artista
* Navegar a la lista de coleccionistas
* Seleccionar un coleccionista

## Dispositivos utilizados

| Dispositivo| Especificaciones |
|--------|------|
| Xiomi Redmi Note 8 |Qualcomm Snapdragon 665 2.01GHz - 4Gb RAM - Android 10|

## Analisis dispositivo #3
### Reporte de uso de CPU dispositivo 3
![image](https://github.com/alejofig/VinilosApp/assets/39011208/0242ea29-b0c4-4329-ba86-b5cd5c88150d)


En el reporte se ven 5 picos que corresponden a: 

* 28% cpu de applicacion, 22% cpu otros procesos - ver lista de albumes
* 9% cpu de applicacion, 33% cpu otros procesos -  seleciconar un album
* 7% cpu de applicacion, 35% cpu otros procesos - crear un comentario
* 21% cpu de applicacion, 10% cpu otros procesos -  ver lista coleccionistas
* 19% cpu de applicacion, 38% cpu otros procesos -  ver coleccionistas

Otros hallazgos importantes fueron:

* El consumo máximo de CPU durante toda la prueba fue de 28%.


## Reporte uso de memoria dispositivo 3
![image](https://github.com/alejofig/VinilosApp/assets/39011208/569d0207-02d2-4a08-8a1b-3669eeb0389b)


La memoria tiene un uso máximo total de 206Mb y mínimo de 131Mb.

## Reporte uso de Red
![image](https://github.com/alejofig/VinilosApp/assets/39011208/20ff4573-c747-46c7-b5b1-d68f6713af97)


Durante las pruebas se pueden ver los eventos de red en este caso se ejecutan los eventos de:

* Ver albumes
* Detalle album
* Crear comentario
* Artistas
* Detalle Artistas
* Coleccionistas
* Detalle de coleccionista
* Crear un album

Las peticiones hechas sumaron 17.498KB.

 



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

 


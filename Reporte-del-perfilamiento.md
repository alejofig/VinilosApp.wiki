# Prueba ejecutada
Se ejecuto la aplicacion antes y despues de aplicar las microoptimizaciones realizando los siguentes pasos

* Abrir Aplicación selecionar un album 
* voler a la vista de lista de albums
* Navegar a la lista de artistas
* Selecionar un Artista
* Volver a la lista de artistas

## Reporte de uso de CPU antes de aplicar microptimizaciones

## Reporte de uso de CPU despues de aplicar microptimizaciones
![cpu_after](https://github.com/alejofig/VinilosApp/assets/32364385/a62e063d-2a54-4857-97f5-da48801c2c29)
En el reporte se pueden ver 5 picos de uso en la CPU estos ocurren cuando se realizan acciones que cambian la interfas en el caso despues de aplicar las microoptimizaciones se ve que los picos consumen:
* 21% - ver detalle album
* 22% - volver a la lista
* 19% - ver la lista de artistas
* 22% - ver detalle album
* 16% - vovvel lista artistas

-Ademas se ve que cuando se encuentran en la vista detalle la aplicación consume entre 3 y 5 % de CPU
## Reporte de uso de Memoria antes de aplicar microptimizaciones

## Reporte de uso de Memoria despues de aplicar microptimizaciones
![image](https://github.com/alejofig/VinilosApp/assets/32364385/2f9adc98-25cf-45ec-b8cd-32f014c150ae)
En el uso de memoria se puede ver como aumenta cuando se navegan a las diferentes actividades, en este caso el consumo maximo de memoria fue de 22.2Mb de la aplicación y un total en la aplicacion de 190Mb

## Analisis de uso de Red
Para verificar el uso de cache, se seguiran los siguentes pasos
* abrir aplicacion
* Navegar al detalle de un album 
* Volver al listado
* Navegar al mismo detalle

## Analisis despues de uso de cache
![image](https://github.com/alejofig/VinilosApp/assets/32364385/7ec709ff-106c-4e6a-9462-fe3ad70d0b2d)
Como se puede ver despues de aplicar el uso de cache, unicamente se realiza una peticion get al ingresar al mismo album dos veces que se puede ver en la grafica 

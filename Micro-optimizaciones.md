# Optimizaciones de performace con la herramienta Lint de Android
Al emplear la herramienta, pudimos constatar la presencia de recursos no utilizados, los cuales fueron eliminados o corregidos siguiendo la recomendación de Lint
* Antes de Lint 25 warnings de Performance:
![image](https://github.com/alejofig/VinilosApp/assets/111938579/82359810-8882-4efd-ab93-1d38fa3d2cb8)

* Despues de Lint 0 warnings de Performance:
![image](https://github.com/alejofig/VinilosApp/assets/111938579/52472d7e-362d-49d1-9da8-dfa55d00b7ba)

# Modificar el ciclo de procesamiento de la respuesta del servidor

Para los métodos getAlbums y getArtis se extrae la variable item del ciclo para utilizar un único espacio de memoria que cambia de valor instantáneamente, y acceder a sus propiedades por medio de los métodos, en lugar de utilizar variables con un corto tiempo de vida. 

* getArtists

![image](https://github.com/alejofig/VinilosApp/assets/111938579/204c9c5b-0c2d-4c52-9377-b903ec1d5e1c)

* getAlbums

![image](https://github.com/alejofig/VinilosApp/assets/111938579/d4fcce00-1edb-40c7-986e-41f6d04f12b2)



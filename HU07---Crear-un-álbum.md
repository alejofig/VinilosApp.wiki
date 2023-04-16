|Identificador|HU07|
|---|---|
|Descripción|Como coleccionista quiero agregar un álbum al listado|
|Criterios de aceptación|Dado que estoy en la pantalla de creación de álbumes deben existir entradas para los campos: Nombre, Fecha, Genero, Descripción|
||Dado que estoy en la pantalla de creación de álbumes, debe existir un botón para "crear"|
||Dado que estoy en la pantalla de creación de álbumes, cuando se de click en el botón crear, se deben validar los siguientes campos: <br> - Nombre: No debe estar vacío. No debe superar 50 caracteres. <br> - Fecha: No debe estar vacía. Debe ser una fecha menor a la actual. <br> - Genero: No debe estar vacío. <br> - Descripción: No debe estar vacía. No debe superar 280 caracteres.|
||Dado que estoy en la pantalla de creación de álbumes, cuando se de click en el botón crear, si alguna de las validaciones genera algún error se debe reportar al usuario por pantalla el mismo.|
||Dado que estoy en la pantalla de creación de álbumes,  cuando se de click en el botón crear y no se presente ningún error se debe añadir el nuevo albúm a la base de datos |
|Mockups|![Crear album (1)](https://user-images.githubusercontent.com/39011208/232314849-04c31d7e-19f3-4366-88ed-b7c5631786b3.png)|
|Autor|a.alvarezh2@uniandes.edu.co|

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | :heavy_check_mark: La historia esta completa porque contiene lo necesario para cumplir con su objetivo. | [Juan Camilo Ramirez - @jcamilorg](https://github.com/jcamilorg) |
| Consistente   | :heavy_check_mark: La historia es consistente porque no presenta contradicciones ni inconsistencias | [Juan Camilo Ramirez - @jcamilorg](https://github.com/jcamilorg)|
| Negociable    | :heavy_check_mark: La historia es negociable porque se presenta como necesaria |  [Juan Camilo Ramirez - @jcamilorg](https://github.com/jcamilorg)|
| Valiosa       | :heavy_check_mark: La historia genera valor al cliente porque cubre un requerimiento necesario |  [Juan Camilo Ramirez - @jcamilorg](https://github.com/jcamilorg) |
| Estimable     | :heavy_check_mark: La historia se puede estimar porque se puede estimar el esfuerzo para desarrollar la historia en una tecnología definida y conocida. |  [Juan Camilo Ramirez - @jcamilorg](https://github.com/jcamilorg) |
| Pequeña       | :heavy_check_mark: La historia tiene un tamaño pequeño puede ser desarrollada en menos de 3 o 4 días para equipos de desarrollo de dos personas. |  [Juan Camilo Ramirez - @jcamilorg ](https://github.com/jcamilorg) |
| Comprobable   | :heavy_check_mark: La historia es comprobable porque la descripción de la historia y de los criterios de aceptación son suficientes para comprobar la correcta ejecución de la historia. |  [Juan Camilo Ramirez - @jcamilorg](https://github.com/jcamilorg)|

## Tareas

* Crear modelo álbum.
* Consumir el endpoint que permita crear el album.
* Definir Componentes gráficos según los mockups realizados.
* Realizar pruebas unitarias según la estrategia de pruebas.


## Flujo de trabajo

A continuación se propone un flujo de trabajo base para el desarrollo del proyecto del curso.

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|VinilosApp  | https://github.com/alejofig  |Aplicativo |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---
![image](https://user-images.githubusercontent.com/111321588/218283813-6a64c29a-83f2-4f98-b0bf-d75846617757.png)
  
### Acuerdos
---

| Acción | Quién | Cuándo | Dónde |
|---------------|------------------|---------------|---------------|
| A los commits que sean de actualización de tests, deben ser nombrados "TEST_[X]_[USER]: [Descripción]", remplazando [X] por el número de HU y [USER] el nombre de usuario de git | Todos | Realizar commits y push sobre pruebas | Todas las ramas |
| A los commits que sean de implementación de tests, deben ser nombrados "IMPL_[X]_[USER]: [Descripción]", remplazando [X] por el número de HU y [USER] el nombre de usuario que realizo el test | Todos | Realizar commits y push sobre implementaciones de pruebas | Todas las ramas |
| A los commits que sean de refactorización de código, deben ser nombrados "REF_[X]_[USER]: [Descripción]", remplazando [X] por el número de HU y [USER] el nombre de usuario que realizo el test | Todos | Realizar commits y push sobre código con pruebas | Todas las ramas |
| Las ramas para insertar funcionalidades deben ser creadas dentro de la carpeta feature y ser nombradas como HUX_Descripcion, remplazando [X] por el numero de HU e ingresando posteriormente una descripción corta | Todos | Crear una nueva rama | Ramas de nuevas funciones |
| En caso de conflictos se debe solucionar por el programador haciéndolo sobre la rama de la característica y luego a la rama develop y luego a la rama master | Todos | Hacer Merge con develop | Ramas de nuevas funciones |
| Todos los merge deben hacerse por pull request que debe tener el formato [X]: [Descripción] donde [X] es el HU correspondiente y Descripción, una descripción de la HU correspondiente | Todos | Hacer Merge con develop | Ramas de nuevas funciones |
| Solo se debe hacer merge a develop cuando los test hayan pasado | Todos | Hacer Merge con develop | Ramas de nuevas funciones |
| Solo se debe hacer merge a master cuando los test hayan pasado por medio de Pull Request | Todos | Hacer Merge con master | Ramas de nuevas funciones |


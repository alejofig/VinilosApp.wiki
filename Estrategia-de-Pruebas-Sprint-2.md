# 1. Aplicación Bajo Pruebas 
Item | Descripción 
-- | -- 
Nombre Aplicación | VinilosApp
Versión | 1.0 
Descripción | La compañía The Software Design Company ha desarrollado una versión para dispositivos móviles de su aplicación Vinilos, la cual utiliza una API Rest previamente implementada con las mismas funciones que la versión web de Vinilos  
Funcionalidades Core | En el transcurso del sprint inicial del desarrollo de la aplicación, se consideran las siguientes funcionalidades: crear un álbum y obtener información detallada sobre un artista en particular

Para ver el **diseño arquitectónico** vaya al siguiente [Enlace](https://github.com/alejofig/VinilosApp/wiki/Dise%C3%B1o-Arquitect%C3%B3nicoS2) 

# 2. Contexto de la estrategia de pruebas 
## 2.1 Objetivos
* 2.1.1 Realizar pruebas manuales de extremo a extremo para de validar el funcionamientos de las Historias de Usuario implementadas en el segundo sprint.
* 2.1.2 Realizar pruebas automatizadas de extremo a extremo para de validar el funcionamientos de las Historias de Usuario implementadas en el segundo sprint.

## 2.2 Duración de la iteración de pruebas
* Inicio: 01/05/2023
* Fin: 14/05/2023

## 2.3 Presupuesto de pruebas
El presupuesto con el que se cuenta está conformado de la siguiente manera:  
## 2.3.1 Recursos Humanos 
Recurso| Experiencia | Disponibilidad
-- | -- | --
Alejandro Figueroa | Desarrollador Backend con conocimientos en pruebas unitarias y E2E automatizadas para aplicaciones web. | 8h |
Juan Ramirez|   Desarrollador Fontend con conocimientos en pruebas unitarias y E2E automatizadas para aplicaciones web. | 8h |
Beatriz Mejia|  Ingeniero funcional con conocimientos en pruebas unitarias y E2E automatizadas para aplicaciones web. | 8h |   
Alberto Alvarez | Desarrollador Backend con conocimientos en pruebas unitarias y E2E automatizadas para aplicaciones web. | 8h |

## 2.3.2 Recursos Computacionales 
Cada ingeniero cuenta con un recurso propio computacional con las siguientes características:
Recurso| Características
-- | --
HP Pavilion Laptop | Intel Core i5 - RAM 8GB - Disco SSD 256 GB
MateBook X Pro | Intel Core i7 - RAM 16GB - Disco SSD 1TB
HP Pavilion Gamer | Intel Core i5 - RAM 16GB - Disco SSD 250 - Disco HHD 2T
Macbook Pro | M1 pro - RAM 16 GB - Disco SSD 1TB

## 2.3.3 Recursos Económicos para la contratación de servicios/personal
No aplica para este proyecto

## 2.4 TNT (Técnicas, Niveles y Tipos) de pruebas

Nivel | Tipo | Técnica | Objetivo
-- | -- | -- | --
Sistema | Funcional | Pruebas E2E manuales | 1

* Nivel- Sistema: se evalúa la aplicación en su conjunto para comprobar si cumple con los requisitos y especificaciones del usuario
* Tipo- Funcional: Las pruebas funcionales se realizan con el fin de cumplir el objetivo 1 el cual busca evaluar las funcionalidades Core (funcionalidades principales para el usuario) para validar que el sistema cumpla con lo esperado 
* Técnica- Pruebas E2E manuales: Debido a la naturaleza de algunas pruebas el costo y tiempo para automatizarlas por los ingenieros puede ser mayor al estimado por lo que se usan pruebas manuales


## 2.5 Distribución de Esfuerzo
16 horas cada semana durante dos semanas: 32 horas hombre en total. Cada ingeniero va a realizar las siguientes actividades:

Semana | Duración | Actividad
-- | -- | -- 
1 | 2h | Definir estrategia de pruebas
1 | 2h| Definir pruebas E2E para las historias de usuario del sprint
2 | 2h| Realizar pruebas E2E para las historias de usuario del sprint
2 | 2h| Analizar los resultados de las pruebas E2E para las historias de usuario del sprint
 
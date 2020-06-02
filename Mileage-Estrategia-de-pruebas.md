# Estrategia de pruebas
## Descripción de la aplicación
Habitica es un gestor de tareas que nos permite cumplir nuestros objetivos diarios posteando actividades, utilizando un sistema de premios o recompensa y posteando habitos que interfieran en nuestra forma de vivir.

La **arquitectura** de esta aplicación es Kotlin que corre sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como administrador de paquetes incluyendo Android-tools. La aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente es la aplicación nativa.

## Contexto de ejecución del proceso de pruebas
Para nuestro segundo sprint se cuenta con 3 Ingenieros y 4 horas semanales cada uno, los recursos a nivel general son simuladores Android del sitio web Genymotion de los cuales hemos tomado 3 para hacer una matriz de dispositivos.
 
Las maquinas disponibles para las pruebas son:
| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |
| Asus Intel Core i5, RAM 8GB, 64 bit, Windows |
| Asus Intel Core i7, RAM 8GB, 64 bit, Windows |

| Matriz de dispositivos |
|----|
| Google Nexus 6, Android 8.0 API 26, 64 bit, 1440*2560 |
| Motorola Moto X, Android 4.4 API 19, 720*1280 |
| Samsung A10, Android 9.0 API 28, 720*1520 |


## Objetivos del proceso de pruebas

  * Detectar defectos de la aplicación a través de pruebas BDT.
  * Ejecutar pruebas utilizando una matriz de dispositivos.

## Funcionalidades a probar
  * Login
  * Registro
  * Editar avatar
  * Cambio de lenguaje de la aplicación
  * Visualizar tarea
  * Habitos
  * Tareas pendientes
  * Tarea diarias
  * Recompensas
  * Realizar busqueda de tareas
  * Crear equipo
  * Invitar amigos a un equipo
  * Editar equipo
  * Invitar a una mision
  * Visualizar miembros del equipo
  * Enviar mensajes a miembros del equipo

## Tipos y niveles de pruebas
Las pruebas a realizar son pruebas a nivel sistema de tipo BDT sobre 15 funcionalidades de la aplicación móvil utilizando las herramienta calabash. Esto se realiza con el objetivo de detectar defectos en la aplicación. 

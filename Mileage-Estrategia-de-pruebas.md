# Estrategia de pruebas
## Descripción de la aplicación
Es una aplicación de finanzas para Android 1.6 y superior, desarrollada por Evan Charlton. Permite importar y exportar datos en varios formatos, por lo que es fácil de sincronizar con sus registros existentes.

Características clave:

* Soporte de vehículos múltiples
* Todos los gráficos nuevos (gracias a aiCharts)
* Campos de relleno personalizables
* Unidades de medida por vehículo
* Todas las estadísticas nuevas.
* Importación mejorada de CSV
* Importación y exportación optimizadas
* Copias de seguridad automáticas de tarjeta SD
* Todos los tipos de vehículos nuevos.
* Plantillas de intervalos de servicio

Esta app permite calcular el kilometraje de su automóvil de una manera simple y directa para evaluar su economía de combustible. Simplemente ingrese una distancia (en millas o kilómetros) y una cantidad de gas (en galones o litros) y calculará por usted:

1. Millas por galón
2. Galones por 100 millas
3. Kilómetros por litro
4. Litros por 100 kilómetros

## Contexto de ejecución del proceso de pruebas
Se cuenta solo con tres integrantes en el equipo, en donde cada integrante tiene ...

Dentro de las x horas establecidas se incluye el tiempo de documentación del proceso y resultado de las pruebas.

Además se cuenta con las siguiente máquinas para realizar las pruebas:
| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |
| Asus Intel Core i5, RAM 8GB, 64 bit, Windows |
| Asus Intel Core i7, RAM 8GB, 64 bit, Windows |

| Dispositivos móviles|
|----|
| Xiaomi Redmi Note 7, Procesador Snapdragon 660, RAM 3-6GB, SSD 128GB |
| MOTO E4 PLUS, Procesador Mediatek MT6737, RAM 3Gb, SSD 16GB |
| Samsung A10, Android 9.0 API 28, 720*1520 |


## Objetivos del proceso de pruebas

* Realizar Pruebas exploratorias sobre la aplicación móvil Mileage para conocer cuales son sus principales funcionalidades.
* Realizar Pruebas VRT para hallar defectos en la interfaz gráfica.
* Automatizar escenarios básicos que no estén contemplados en la suite de pruebas.
* Construir una herramienta de automatización que permita correr los scripts de prueba.

## Funcionalidades a probar
Hemos decidido enfocarnos en probar funcionalidades básicas de la aplicación a manera de pruebas de sistema.
  * Recarga de combustible.
  * Revisión de estadisticas (especial para VRT)
  * Registro de vehiculo. 

## Tipos y niveles de pruebas
Las pruebas a realizar son pruebas a nivel sistema de tipo BDT sobre las principales funcionalidades de la aplicación móvil utilizando las herramienta Calabash. Estos scripts se van a correr sobre el apk limpia, y el apk de cada mutante generado con sus respectivos screenshots. Luego se realizará VRT usando los screenshots tomados con el objetivo de detectar defectos en la aplicación. 

## Resultados
A continuación compartimos los resultados en nuestras pruebas exploratorias, en la ejecución de las funcionalidades por medio de la herramienta calabash y los resultados de las pruebas tipo VRT.
 
### Pruebas exploratorias
Como esta es la primera vez que se realizan pruebas sobre esta aplicación, es conveniente realizar pruebas exploratorias para identificar las funcionalidades de esta y su funcionamiento. Las funcionalidades se encuentran en secciones en esta misma pagina de la wiki y adicionalmente a continuación se muestra un vídeo con el proceso realizado.

![alt-txt](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/pruebas-exploratorias.gif)

Complementando estas pruebas exploratorias pudimos identificar mejoras en la **usabilidad**. por ejemplo, no es claro el objetivo de la aplicación ni como debía ser el flujo de navegación para completar las funcionalidades. Además que los diseños no son nada atractivos para el usuario y se siente incomodo al utilizarla.

### Pruebas funcionales con calabash

Desarrollamos un script que contempla los 3 escenarios descritos en la funcionalidades, por medio de este script tomamos 5 capturas de pantalla sumando la cantidad de escenarios y al finalizar el script se genera un reporte en formato HTML que nos indica si los escenarios terminaron satisfactoriamente. Probamos estos 3 escenarios sobre el APK original o base, el cual nos muestra sus resultados en el siguiente enlace [APK_ORIGINAL](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/tree/master/CalabashParcial/base), por otra parte, tomamos 11 mutantes a manera de muestra para poder probar la efectividad de nuestro script sobre las funcionalidades base de la aplicación y hemos encontrado defectos en el 80% de estos mutantes, a continuación vamos a señalar el mutante que corrimos, los defectos que encontramos y el enlace donde se encuentran los resultados del test, si se desea ver los resultados detalladamente se recomienda ingresar al siguiente enlace [**reportes**](https://amespinosa11.github.io/Parcial2-pruebas-automaticas/), ya que allí se encuentran desplegados los archivos HTML que almacenan los resultados de las pruebas sobre el app base y los mutantes.

**Resultados del script sobre los mutantes**

| **Número de mutante** | **Descripción del defecto** | **Enlace del reporte** | **Tipo de mutante** |
|----|----|----|----|
| 3 | La funcionalidad de estadísticas reinicia la aplicación. | [MUTANTE_3](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante3 ) | Trivial | 
| 4 | La funcionalidad de estadísticas reinicia la aplicación. | [MUTANTE_4](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante4) | Redundante |
| 7 | No se ejecuta la aplicación. | [MUTANTE_7](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante7) | No nacido |
| 24 | No hay errores. | [MUTANTE_24](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante24) | Equivalente |
| 55 | No carga el histórico de la función de recarga de combustible. | [MUTANTE_55](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante55) | Trivial |
| 63 | El escenario de registrar vehiculo reinicia el app al guardar cambios.| [MUTANTE_63](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante63) | Trivial |
| 65 | Se reinicia el app al escribir sobre el formulario de registro de vehiculo | [MUTANTE_65](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante65) | Trivial |
| 124 | No carga el histórico de la función de recarga de combustible. | [MUTANTE_124](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante124) | Redundante |
| 132 | No se ejecuta la aplicación. | [MUTANTE_132](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante132) | Nacido muerto |
| 306 | No hay errores, posible diferencia VRT. | [MUTANTE_306](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante306) | Equivalente |
| 569 | Reinicia el app en el escenario de recarga de combustible y en el de registro de vehiculo | [MUTANTE_569](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/mutante569) | Trivial |

![alt-txt](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/pruebas_BDT.gif)

### Herramienta de automatización
En cuanto a la herramienta, utilizamos lo siguiente para poder automatizar el proceso:

1. Hicimos uso de nodejs para construir una lógica que ejecute el calabash.
2. Esta lógica trae los mutantes de una localización estándar al esqueleto de pruebas.
3. Utilizando las funciones shell se ejecuta el script sobre el mutante seleccionado generando un reporte con el numero del mutante.
4. La lógica esta en el código fuente de este mismo repositorio y se hizo iteración con los 11 mutantes para sacar los reportes.
5. Es utilizable para N cantidad de mutantes modificando la cota superior del ciclo.
6. Para cambiar el nombre y ubicación de las imágenes se recomienda generar una ruta personalizada para las mismas en caso que se requiera uso del código fuente. Si es necesario se recomienda creación de step definition para agregar el nombre de las imágenes por parámetro en el script. 

A continuación se encuentra el material que nos indica el funcionamiento de la herramienta de automatización:

![alt-txt](https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/pruebasHerramienta.gif)

<br>

### Pruebas de tipo VRT
Teniendo en cuenta los screenshots tomados de las pruebas BDT que se corrieron para el apk base y los apks modificados con mutantes se realizaron pruebas de tipo VRT usando la herramienta ResembleJS para  analizar y comparar estos screenshots y detectar defectos.

A continuación dejamos registro de los defectos encontrados, estos defectos se repiten en varios de los apks modificados con mutantes:

### Scenario: Recargar de combustible el vehiculo

* Al intentar cargar la página principal de la aplicación que es donde sale el formulario para el combustible de un vehiculo, no carga correctamente. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 7

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_0_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_0_mut7.png">Ejecución apk mutante 7</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_0_vtr.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_0_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_0_mut7.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_0_vtr.png" width="30%" />

<br>
<br>

### Scenario: Revisar estadisticas

* Al intentar ir a la sección de Estadísticas de la aplicación, se salía de la aplicación quedando en la pantalla de aplicaciones del celular. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 3

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante3/screenshot_1_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante3/screenshot_1_mut3.png">Ejecución apk mutante 3</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante3/screenshot_1_vrt.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante3/screenshot_1_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante3/screenshot_1_mut3.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante3/screenshot_1_vrt.png" width="30%" />

<br>
<br>

* Al intentar ir a la sección de Estadísticas de la aplicación, no cargaba nada quedando la pantalla totalmente en negro. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 7

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_1_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_1_mut7.png">Ejecución apk mutante 7</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_1_vrt.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_1_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_1_mut7.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_1_vrt.png" width="30%" />

<br>
<br>

### Scenario: Registrar vehiculo

* Al intentar ir a la sección de Vehículos de la aplicación, no cargaba nada quedando la pantalla totalmente en negro. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 7

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_2_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_2_mut7.png">Ejecución apk mutante 7</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_2_vrt.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_2_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_2_mut7.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante7/screenshot_2_vrt.png" width="30%" />

<br>
<br>

* Cuando se está registrando un vehículo en la aplicación,después de llenar el form y dar click en guardar no carga nada quedando la pantalla totalmente en negro. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 63

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante63/screenshot_5_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante63/screenshot_5_mut63.png">Ejecución apk mutante 63</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante63/screenshot_5_vrt.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante63/screenshot_5_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante63/screenshot_5_mut63.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante63/screenshot_5_vrt.png" width="30%" />

<br>
<br>

* Al intentar registrar un nuevo vehículo en la aplicación, se salía de la aplicación quedando en la pantalla de aplicaciones del celular. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 65

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante65/screenshot_3_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante65/screenshot_3_mut65.png">Ejecución apk mutante 65</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante65/screenshot_3_vrt.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante65/screenshot_3_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante65/screenshot_3_mut65.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante65/screenshot_3_vrt.png" width="30%" />

<br>
<br>

* Cuando se está registrando un vehículo en la aplicación,después de llenar el form y dar click en guardar, se sale de la aplicación llevandonos a la pantalla de inicio del celular. Este defecto se presento en varios apks modificados con diferentes mutantes. a continuación se muestra evidencia de la comparación con el apk del mutante 569

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante569/screenshot_5_base.png">Ejecución apk base</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante569/screenshot_5_mut569.png">Ejecución apk mutante 569</a>

<a href="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante569/screenshot_5_vrt.png">VRT</a>

<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante569/screenshot_5_base.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante569/screenshot_5_mut569.png" width="30%" />
<img src="https://github.com/NATHA1096/Parcial2-pruebas-automaticas/blob/master/CalabashParcial/VRT/base-mutante569/screenshot_5_vrt.png" width="30%" />

<br>
<br>

### Conclusiones

1. Al probar en sistemas operativos de versiones bajo 5.1 la aplicación base maneja un comportamiento inestable y se reinicia en algunos escenarios pero no de manera frecuente, es esporádico.
2. Al determinar las funciones base de la aplicación por medio de las pruebas exploratorias, es posible diseñar una estrategia de pruebas que cumpla con un alto indice de efectividad y poder determinar si una aplicación es apta en un tiempo corto.
3. Continuamos con la inquietud de probar nuestros scripts en una matriz de dispositivos, desconocemos si es mas efectivo crear scripts por tamaños de pantalla o utilizar un step definition para buscar los elementos dentro de la interfaz y que se ejecute la lógica del script, esta inquietud hace que aun incurramos en un posible flaky test.




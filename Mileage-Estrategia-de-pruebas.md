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

* Realizar Pruebas exploratorias sobre la aplicación movil Mileage para conocer cuales son sus principales funcionalidades.
* Evaluar la calidad de la suite de pruebas usando los mutantes creados.
* Realizar Pruebas VRT para hallar defectos en la interfaz gráfica.
* Presentar reportes de cada prueba para su analisis.
* Automatizar escenarios básicos que no esten contemplados en la suite de pruebas.
* Construir una aplicación que automatice las pruebas sobre los mutantes y sobre la aplicacion limpia y reportar los fallos detectados.

## Funcionalidades a probar
  * 

## Tipos y niveles de pruebas
Las pruebas a realizar son pruebas a nivel sistema de tipo BDT sobre las principales funcionalidades de la aplicación móvil utilizando las herramienta Calabash. Estos scripts se van a correr sobre el apk limpia, y el apk de cada mutante generado con sus respectivos screenshots. Luego se realizará VRT usando los screenshots tomados con el objetivo de detectar defectos en la aplicación. 

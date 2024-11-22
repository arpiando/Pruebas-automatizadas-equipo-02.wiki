## Descripción e integración de las estrategias

| Estrategia | Descripción   | Proceso de integración  |
|--------|------------------------|--------------|
| A-priori | Consiste en definir un conjunto preestablecido de datos válidos y controlados antes de ejecutar las pruebas. Este conjunto tiene en cuenta el oráculo de la prueba y el esquema de generación de datos. Se validan las entradas y salidas esperadas bajo condiciones controladas. |  |
| Pseudo-aleatorios | Genera datos dinámicamente durante la ejecución de las pruebas, respetando un patrón o relación lógica entre los datos (esquema de generación). Los valores generados guardan coherencia, como nombres y correos electrónicos relacionados. También considera el oráculo de la prueba para garantizar la validez de los datos. |  |
| Aleatorios | Genera datos completamente aleatorios sin restricciones o patrones predefinidos. Estos datos no tienen en cuenta el oráculo de la prueba ni relaciones entre los valores generados. |  |
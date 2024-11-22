## Descripción e integración de las estrategias

| Estrategia | Descripción   | Proceso de integración  |
|--------|------------------------|--------------|
| A-priori | Consiste en definir un conjunto preestablecido de datos válidos y controlados antes de ejecutar las pruebas. Este conjunto tiene en cuenta el oráculo de la prueba y el esquema de generación de datos. Se validan las entradas y salidas esperadas bajo condiciones controladas. |  |
| Pseudo-aleatorios | Genera datos dinámicamente durante la ejecución de las pruebas, respetando un patrón o relación lógica entre los datos (esquema de generación). Adicionalmente, los valores generados guardan relación entre sí, respetando las dependencias lógicas. También se toma en cuenta el oráculo de la prueba para garantizar que los datos sean válidos dentro del contexto.|  |
| Aleatorios | Los datos se generan sin ningún patrón o control predefinido, lo que significa que pueden ser completamente aleatorios y potencialmente no válidos. Esta estrategia no considera relaciones lógicas entre los datos ni el oráculo de la prueba.|  |
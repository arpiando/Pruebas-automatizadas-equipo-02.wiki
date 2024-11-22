## Descripción e integración de las estrategias

| Estrategia | Descripción   |
|--------|------------------------|
| Pool de datos a-priori | Consiste en definir un conjunto preestablecido de datos válidos y controlados antes de ejecutar las pruebas. Este conjunto tiene en cuenta el oráculo de la prueba y el esquema de generación de datos. Se validan las entradas y salidas esperadas bajo condiciones controladas. |
| Pool de datos pseudo-aleatorios dinámico | Genera datos dinámicamente durante la ejecución de las pruebas, respetando un patrón o relación lógica entre los datos (esquema de generación). Adicionalmente, los valores generados guardan relación entre sí, respetando las dependencias lógicas. También se toma en cuenta el oráculo de la prueba para garantizar que los datos sean válidos dentro del contexto.|
| Aleatorios | Los datos se generan sin ningún patrón o control predefinido, lo que significa que pueden ser completamente aleatorios y potencialmente no válidos. Esta estrategia no considera relaciones lógicas entre los datos ni el oráculo de la prueba.|

Proceso de integración:

- Pool de datos a-priori: Para esta estrategia, utilizamos Mockaroo para definir un esquema y parámetros de datos previamente configurados. Estos datos fueron exportados en formato JSON y luego integrados al proyecto como un archivo estático. Durante la ejecución de las pruebas, el sistema accedía al archivo JSON y recuperaba datos específicos. Esto permitió garantizar la consistencia y control en las pruebas.

- Pool de datos pseudo-aleatorios dinámico: Se usó Mockaroo, pero en lugar de descargar los datos de forma estática, se configuró una API dinámica. Durante la ejecución de las pruebas, se invocaba esta API para generar datos durante la ejecución. Esto permitió crear datos pseudo aleatorios que respetaban un esquema predefinido, asegurando relaciones lógicas entre ellos. Por ejemplo, se generaba un nombre y el correo electrónico correspondía dinámicamente a ese nombre.

- Escenarios aleatorios: Los datos se generan sin ningún patrón o control predefinido, lo que significa que pueden ser completamente aleatorios y potencialmente no válidos. Esta estrategia no considera relaciones lógicas entre los datos ni el oráculo de la prueba.| Para esta estrategia se utilizó Faker, una biblioteca que genera datos ficticios sin seguir patrones o esquemas específicos. Esto fue ideal para casos de prueba donde no se requería consistencia entre los datos, sino simplemente entradas aleatorias y diversas. 
## Descripción e integración de las estrategias

| Estrategia | Descripción   | Proceso de integración  |
|--------|------------------------|--------------|
| A-priori | Consiste en definir un conjunto preestablecido de datos válidos y controlados antes de ejecutar las pruebas. Este conjunto tiene en cuenta el oráculo de la prueba y el esquema de generación de datos. |  |
| Pseudo-aleatorios | Genera datos dinámicamente durante la ejecución de las pruebas, respetando un patrón o relación lógica entre los datos (esquema de generación). Los valores generados guardan coherencia, como nombres y correos electrónicos relacionados. También considera el oráculo de la prueba para garantizar la validez de los datos. |  |
| Aleatorios | Genera datos completamente aleatorios sin restricciones o patrones predefinidos. Estos datos no tienen en cuenta el oráculo de la prueba ni relaciones entre los valores generados. |  |

Para diseñar escenarios de pruebas que integren las tres estrategias mencionadas (pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio), es importante entender cómo se combinan estas estrategias para garantizar una cobertura robusta y eficiente en diferentes tipos de pruebas. A continuación, detallo cada estrategia, su propósito, y cómo se integran en los escenarios de pruebas:
1. Pool de datos a-priori
Descripción:
Consiste en utilizar un conjunto de datos predefinidos y controlados para ejecutar las pruebas. Estos datos suelen estar basados en requerimientos, casos de uso específicos o escenarios conocidos.
Garantiza que se validen las entradas y salidas esperadas bajo condiciones controladas.
Estrategia en las pruebas:
Crear un conjunto fijo de entradas válidas e inválidas, como cadenas específicas (e.g., "abc", "123", "") o estructuras JSON representativas.
Definir resultados esperados para cada entrada.
Ejemplo de integración:
Entrada: mockarooData[18].note = "abc"
Prueba: Multiplicar el string (repeat(5)).
Salida esperada: "abcabcabcabcabc".
2. Pool de datos (pseudo) aleatorio dinámico
Descripción:
Genera datos en tiempo de ejecución siguiendo reglas específicas (e.g., longitud de strings, caracteres válidos, etc.).
Permite validar el comportamiento del sistema con datos variados pero dentro de un rango controlado.
Estrategia en las pruebas:
Utilizar scripts o herramientas para generar entradas dinámicas basadas en patrones (e.g., strings de longitud aleatoria, caracteres especiales, o números alfanuméricos).
Automatizar la validación de salidas con un patrón predefinido.
Ejemplo de integración:
Generador dinámico: Generar strings aleatorios con longitudes entre 1 y 10 caracteres.
Entrada: mockarooData[18].note = "xyz", "longstring", "$%#@".
Prueba: Multiplicar el string (repeat(3)).
Validación: Verificar que la salida sea una concatenación correcta del string (xyzxyzxyz, etc.).
3. Escenario aleatorio
Descripción:
Genera datos completamente aleatorios y no controlados, sin restricciones específicas.
Es útil para descubrir comportamientos inesperados o errores no considerados en los casos controlados.
Estrategia en las pruebas:
Generar datos sin ninguna validación previa, como strings vacíos, valores extremadamente largos, o caracteres no imprimibles.
Ejecutar pruebas automatizadas para observar cómo se comporta el sistema.
Ejemplo de integración:
Generador: Crear un string aleatorio de cualquier longitud (hasta 1000 caracteres) con valores no usuales.
Entrada: mockarooData[18].note = "🐍🔥🚀", "", "超长字符串超长字符串".
Prueba: Multiplicar el string (repeat(2)).
Validación: Confirmar que no hay errores y que el resultado es el esperado o identificar fallos.
Integración de las estrategias en los escenarios de pruebas
Para integrar estas estrategias en un flujo de pruebas unificado, se pueden definir escenarios que combinen todas ellas:
Ejemplo de escenario de prueba unificado
Preparación del entorno de pruebas:
Pool a-priori: Cargar datos de prueba estáticos, como strings típicos y casos bordes.
Pool pseudoaleatorio: Configurar un generador que produzca strings válidos dinámicamente.
Escenario aleatorio: Activar un generador completamente aleatorio.
Ejecución de las pruebas:
Ejecutar casos predefinidos del pool a-priori para validar condiciones conocidas.
Generar entradas pseudoaleatorias dinámicas y ejecutar pruebas para validar rangos controlados.
Introducir datos completamente aleatorios y ejecutar pruebas para detectar fallos imprevistos.
Resultados y análisis:
Comparar los resultados de los casos del pool a-priori con los resultados esperados.
Analizar los datos pseudoaleatorios y aleatorios para verificar patrones o identificar errores inesperados.
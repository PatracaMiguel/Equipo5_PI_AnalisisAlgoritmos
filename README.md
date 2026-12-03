# Proyecto Salones

Aplicación de consola en Java para comparar empíricamente el rendimiento de seis algoritmos de ordenamiento y demostrar la búsqueda binaria sobre datos ordenados. Proyecto integrador de la experiencia educativa Análisis de Algoritmos, grupo LIS-701.

## Requisitos

- JDK 11 o superior (probado con OpenJDK 21).
- No se requieren dependencias externas.

## Compilación y ejecución

Desde la carpeta `Proyecto-Salones`:

```bash
javac -d bin src/*.java
java -cp bin App
```

En VS Code, abrir la carpeta `Proyecto-Salones` y ejecutar `src/App.java` con la extensión Java. La configuración del proyecto ya define `src` como origen y `bin` como destino.

## Uso

Al iniciar, el programa muestra el siguiente menú:

| Opción | Acción |
| --- | --- |
| 1 | Ingresar datos manualmente |
| 2 | Generar casos de prueba (aleatorio, ordenado o inverso) |
| 3 | Ejecutar un algoritmo de ordenamiento individual |
| 4 | Mostrar la tabla comparativa con los datos actuales |
| 5 | Realizar una búsqueda binaria |
| 6 | Ejecutar el experimento de complejidad |
| 0 | Salir |

Las opciones 3 a 6 requieren que existan datos cargados. La opción 3 ordena una copia del arreglo actual y conserva el resultado como datos vigentes. La opción 5 ordena automáticamente el arreglo con Quick Sort si detecta que no está ordenado. La opción 6 no modifica los datos del menú.

## Algoritmos

| Algoritmo | Tipo | Mejor caso | Caso promedio | Peor caso | Espacio auxiliar |
| --- | --- | --- | --- | --- | --- |
| Bubble Sort optimizado | Intercambio | n | n² | n² | O(1) |
| Selection Sort | Selección | n² | n² | n² | O(1) |
| Insertion Sort | Inserción | n | n² | n² | O(1) |
| Merge Sort | Divide y vencerás | n log n | n log n | n log n | O(n) |
| Quick Sort | Divide y vencerás | n log n | n log n | n² | O(log n) a O(n) |
| Heap Sort | Montículo | n log n | n log n | n log n | O(1) |

Quick Sort utiliza la partición de Lomuto con el último elemento del subarreglo como pivote.

## Escenarios de prueba

| Caso | Generación |
| --- | --- |
| Aleatorio | Valores enteros en el intervalo `[0, 5n)` |
| Ordenado | Valores de `1` a `n` en orden ascendente |
| Inverso | Valores de `n` a `1` en orden descendente |

## Métricas

Cada algoritmo devuelve un objeto `Metricas` con los siguientes valores:

- **Tiempo de ejecución:** medido con `System.nanoTime()` alrededor del algoritmo y expresado en milisegundos.
- **Comparaciones:** número de comparaciones entre elementos.
- **Intercambios:** en Bubble, Selection y Quick Sort se cuentan los intercambios de posiciones. En Insertion Sort se cuentan los desplazamientos y en Merge Sort las escrituras al arreglo, por lo que en esos dos casos representa movimientos de elementos.
- **Desbordamiento:** indica que Quick Sort agotó la pila de llamadas durante la ejecución.

Cada acción del menú realiza una sola corrida de cada algoritmo, por lo que los tiempos son indicativos y pueden variar entre ejecuciones.

## Experimento de complejidad

La opción 6 ejecuta las 18 combinaciones de tamaño y escenario:

- Tamaños: 1 000, 10 000 y 50 000 elementos.
- Escenarios: aleatorio, ordenado e inverso.
- Algoritmos: los seis disponibles.

Los resultados se imprimen en una tabla con tiempo, comparaciones e intercambios.

Quick Sort con partición de Lomuto y pivote final degenera en O(n²) cuando los datos ya están ordenados o en orden inverso, y la profundidad de recursión crece hasta O(n). Con 50 000 elementos esto puede producir un `StackOverflowError`, que el programa captura y reporta como `DESBORDADO` sin terminar la ejecución.

## Estructura del proyecto

```
Equipo5_PI_AnalisisAlgoritmos/
├── Proyecto-Salones/
│   ├── src/
│   │   ├── App.java
│   │   ├── AlgoritmosOrdenamiento.java
│   │   ├── EvaluadorComplejidad.java
│   │   ├── GeneradorArreglos.java
│   │   └── Metricas.java
│   ├── docs/
│   │   └── Equipo5_PI_AnalisisAlgoritmos.pdf
│   ├── bin/
│   │   └── clases compiladas
│   └── README.md
└── README.md
```

- `App.java`: menú principal, captura de datos, comparativa y búsqueda binaria.
- `AlgoritmosOrdenamiento.java`: implementación de los seis algoritmos.
- `GeneradorArreglos.java`: generación de los tres escenarios de prueba.
- `Metricas.java`: contenedor de tiempo, comparaciones, intercambios y desbordamiento.
- `EvaluadorComplejidad.java`: ejecución automática del experimento de complejidad.

## Limitaciones conocidas

- Los arreglos aleatorios se generan sin semilla fija, por lo que cada ejecución utiliza datos distintos.
- Las mediciones corresponden a una sola corrida por algoritmo y no incluyen calentamiento de la JVM, así que los tiempos pueden presentar variación.
- Quick Sort puede desbordar la pila con arreglos grandes ordenados o inversos, tal como se describe en la sección del experimento.

## Reporte

El reporte completo del proyecto, con la justificación teórica, las tablas de resultados y las conclusiones, se encuentra en:

```
Proyecto-Salones/docs/Equipo5_PI_AnalisisAlgoritmos.pdf
```

## Equipo

- Miguel Angel Patraca Lagunes / S23017349
- Nicole Paris Barradas Antonio / S23017371
- Diana Elisa Santos Cobaxin / S23017370
- Rogelio Rojas Santos / S23017358
- Salvador Martinez Jimenez / S23017376

Docente: Angel Yram Gonzalez Bartolo

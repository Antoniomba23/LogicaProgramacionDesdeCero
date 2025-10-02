# ⚡ Lección 6: Optimización y análisis de algoritmos

## 📖 Concepto

La **optimización y análisis de algoritmos** es el estudio de cómo medir y mejorar el rendimiento de los algoritmos. Nos ayuda a entender qué tan eficiente es nuestro código y cómo hacerlo más rápido usando menos recursos.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender la notación Big O
- Analizar la complejidad temporal y espacial
- Identificar cuellos de botella en algoritmos
- Aplicar técnicas de optimización
- Elegir el algoritmo más eficiente para cada problema

## 📊 Notación Big O

### ¿Qué es Big O?
**Big O** es una notación matemática que describe cómo el tiempo de ejecución o el uso de memoria de un algoritmo crece en relación al tamaño de la entrada.

### ¿Por qué es importante?
- **Compara algoritmos** de manera objetiva
- **Predice rendimiento** en diferentes tamaños de datos
- **Identifica problemas** de eficiencia
- **Ayuda a elegir** la mejor solución

## 🎯 Clases de complejidad más comunes

### O(1) - Constante
El tiempo de ejecución **no depende** del tamaño de la entrada.

```pseudocódigo
FUNCIÓN obtenerPrimerElemento(array, tamaño) : INTEGER
    RETORNAR array[0]  // Siempre toma el mismo tiempo
FIN FUNCIÓN
```

**Ejemplos**: Acceso a array por índice, operaciones aritméticas básicas.

### O(log n) - Logarítmica
El tiempo crece **logarítmicamente** con el tamaño de la entrada.

```pseudocódigo
FUNCIÓN busquedaBinaria(array, tamaño, elemento) : INTEGER
    inicio ← 0
    fin ← tamaño - 1
    
    MIENTRAS inicio <= fin HACER
        medio ← (inicio + fin) / 2
        // En cada iteración, el espacio se reduce a la mitad
        SI array[medio] = elemento ENTONCES
            RETORNAR medio
        // ... resto del algoritmo
    FIN MIENTRAS
FIN FUNCIÓN
```

**Ejemplos**: Búsqueda binaria, operaciones en árboles balanceados.

### O(n) - Lineal
El tiempo crece **proporcionalmente** al tamaño de la entrada.

```pseudocódigo
FUNCIÓN buscarElemento(array, tamaño, elemento) : INTEGER
    PARA i ← 0 HASTA tamaño-1 HACER
        SI array[i] = elemento ENTONCES
            RETORNAR i
        FIN SI
    FIN PARA
    RETORNAR -1
FIN FUNCIÓN
```

**Ejemplos**: Búsqueda lineal, recorrido de arrays, operaciones en listas.

### O(n log n) - Lineal logarítmica
Combinación de lineal y logarítmica.

```pseudocódigo
PROCEDIMIENTO mergeSort(array, inicio, fin)
    SI inicio < fin ENTONCES
        medio ← (inicio + fin) / 2
        mergeSort(array, inicio, medio)      // T(n/2)
        mergeSort(array, medio+1, fin)       // T(n/2)
        mezclar(array, inicio, medio, fin)   // O(n)
    FIN SI
FIN PROCEDIMIENTO
```

**Ejemplos**: Merge Sort, Heap Sort, QuickSort (promedio).

### O(n²) - Cuadrática
El tiempo crece **cuadráticamente** con el tamaño de la entrada.

```pseudocódigo
PROCEDIMIENTO ordenamientoBurbuja(array, tamaño)
    PARA i ← 0 HASTA tamaño-2 HACER           // n iteraciones
        PARA j ← 0 HASTA tamaño-2-i HACER     // n iteraciones en promedio
            SI array[j] > array[j+1] ENTONCES
                intercambiar(array, j, j+1)
            FIN SI
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO
```

**Ejemplos**: Ordenamiento burbuja, ordenamiento por selección.

### O(2ⁿ) - Exponencial
El tiempo crece **exponencialmente** con el tamaño de la entrada.

```pseudocódigo
FUNCIÓN fibonacciRecursivo(n) : INTEGER
    SI n <= 1 ENTONCES
        RETORNAR n
    SINO
        RETORNAR fibonacciRecursivo(n-1) + fibonacciRecursivo(n-2)
        // Cada llamada genera 2 llamadas más
    FIN SI
FIN FUNCIÓN
```

**Ejemplos**: Fibonacci recursivo (sin optimizar), algoritmos de fuerza bruta.

## 📈 Comparación visual de complejidades

### Gráfico de crecimiento (para n = 1000):
```
O(1)         = 1
O(log n)     = 10
O(n)         = 1,000
O(n log n)   = 10,000
O(n²)        = 1,000,000
O(2ⁿ)        = 2^1000 (¡Enorme!)
```

### Regla práctica:
- **O(1)** y **O(log n)**: Excelente
- **O(n)** y **O(n log n)**: Bueno
- **O(n²)**: Aceptable para n pequeño
- **O(2ⁿ)**: Evitar si es posible

## 🔍 Análisis de complejidad espacial

### ¿Qué es la complejidad espacial?
La **complejidad espacial** mide cuánta memoria adicional necesita un algoritmo.

### Ejemplos:

#### O(1) - Espacio constante
```pseudocódigo
FUNCIÓN sumarArray(array, tamaño) : INTEGER
    suma ← 0  // Solo una variable extra
    PARA i ← 0 HASTA tamaño-1 HACER
        suma ← suma + array[i]
    FIN PARA
    RETORNAR suma
FIN FUNCIÓN
```

#### O(n) - Espacio lineal
```pseudocódigo
PROCEDIMIENTO mergeSort(array, inicio, fin)
    // Crea arrays temporales de tamaño n
    DECLARAR izquierda[medio-inicio+1] : INTEGER
    DECLARAR derecha[fin-medio] : INTEGER
    // ...
FIN PROCEDIMIENTO
```

## 🎯 Ejemplo: Análisis detallado de QuickSort

### Pseudocódigo con análisis
```pseudocódigo
PROCEDIMIENTO quickSort(array, inicio, fin)
    SI inicio < fin ENTONCES                    // O(1)
        pivote ← particionar(array, inicio, fin) // O(n)
        quickSort(array, inicio, pivote-1)      // T(n/2) promedio
        quickSort(array, pivote+1, fin)         // T(n/2) promedio
    FIN SI
FIN PROCEDIMIENTO

FUNCIÓN particionar(array, inicio, fin) : INTEGER
    pivote ← array[fin]                         // O(1)
    i ← inicio - 1                              // O(1)
    
    PARA j ← inicio HASTA fin-1 HACER          // O(n)
        SI array[j] <= pivote ENTONCES
            i ← i + 1
            intercambiar(array, i, j)
        FIN SI
    FIN PARA
    
    intercambiar(array, i+1, fin)               // O(1)
    RETORNAR i+1                               // O(1)
FIN FUNCIÓN
```

### Análisis de complejidad:
- **Tiempo promedio**: O(n log n)
  - Particionar: O(n)
  - Llamadas recursivas: 2 × T(n/2)
  - Ecuación: T(n) = 2T(n/2) + O(n)
- **Tiempo peor caso**: O(n²) - cuando el pivote es siempre el menor/mayor
- **Espacio**: O(log n) - altura de la pila de recursión

## 🚀 Técnicas de optimización

### 1. Optimización de bucles anidados

#### ❌ Versión ineficiente O(n³):
```pseudocódigo
PROCEDIMIENTO sumaTripleInnecesaria(array, tamaño)
    PARA i ← 0 HASTA tamaño-1 HACER
        PARA j ← 0 HASTA tamaño-1 HACER
            PARA k ← 0 HASTA tamaño-1 HACER
                suma ← suma + array[i] + array[j] + array[k]
            FIN PARA
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO
```

#### ✅ Versión optimizada O(n):
```pseudocódigo
PROCEDIMIENTO sumaTripleOptimizada(array, tamaño)
    sumaArray ← 0
    PARA i ← 0 HASTA tamaño-1 HACER
        sumaArray ← sumaArray + array[i]
    FIN PARA
    
    sumaTotal ← sumaArray * tamaño * tamaño
    ESCRIBIR "Suma total: " + sumaTotal
FIN PROCEDIMIENTO
```

### 2. Memoización (optimización de recursión)

#### ❌ Fibonacci recursivo O(2ⁿ):
```pseudocódigo
FUNCIÓN fibonacciRecursivo(n) : INTEGER
    SI n <= 1 ENTONCES
        RETORNAR n
    SINO
        RETORNAR fibonacciRecursivo(n-1) + fibonacciRecursivo(n-2)
    FIN SI
FIN FUNCIÓN
```

#### ✅ Fibonacci con memoización O(n):
```pseudocódigo
DECLARAR memoria[1000] : INTEGER
INICIALIZAR memoria con -1

FUNCIÓN fibonacciMemoizado(n) : INTEGER
    SI memoria[n] ≠ -1 ENTONCES
        RETORNAR memoria[n]
    FIN SI
    
    SI n <= 1 ENTONCES
        memoria[n] ← n
    SINO
        memoria[n] ← fibonacciMemoizado(n-1) + fibonacciMemoizado(n-2)
    FIN SI
    
    RETORNAR memoria[n]
FIN FUNCIÓN
```

### 3. Optimización de acceso a memoria

#### ❌ Acceso no secuencial:
```pseudocódigo
PROCEDIMIENTO procesarMatrizIneficiente(matriz, filas, columnas)
    PARA i ← 0 HASTA filas-1 HACER
        PARA j ← 0 HASTA columnas-1 HACER
            // Acceso por columnas (no cache-friendly)
            procesar(matriz[j][i])
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO
```

#### ✅ Acceso secuencial:
```pseudocódigo
PROCEDIMIENTO procesarMatrizEficiente(matriz, filas, columnas)
    PARA i ← 0 HASTA filas-1 HACER
        PARA j ← 0 HASTA columnas-1 HACER
            // Acceso por filas (cache-friendly)
            procesar(matriz[i][j])
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO
```

## 🎯 Ejemplo: Optimización de búsqueda en array

### Problema
Buscar múltiples elementos en un array.

#### ❌ Enfoque ineficiente O(m × n):
```pseudocódigo
PROCEDIMIENTO buscarMultiplesInnecesario(array, tamaño, elementosBuscados, cantidad)
    PARA i ← 0 HASTA cantidad-1 HACER
        encontrado ← FALSO
        PARA j ← 0 HASTA tamaño-1 HACER
            SI array[j] = elementosBuscados[i] ENTONCES
                ESCRIBIR "Elemento " + elementosBuscados[i] + " encontrado"
                encontrado ← VERDADERO
                // No hay break en pseudocódigo, pero continuamos
            FIN SI
        FIN PARA
        SI encontrado = FALSO ENTONCES
            ESCRIBIR "Elemento " + elementosBuscados[i] + " no encontrado"
        FIN SI
    FIN PARA
FIN PROCEDIMIENTO
```

#### ✅ Enfoque optimizado O(n log n + m log n):
```pseudocódigo
PROCEDIMIENTO buscarMultiplesOptimizado(array, tamaño, elementosBuscados, cantidad)
    // Primero ordenar el array O(n log n)
    quickSort(array, 0, tamaño-1)
    
    // Luego buscar cada elemento O(m log n)
    PARA i ← 0 HASTA cantidad-1 HACER
        posicion ← busquedaBinaria(array, tamaño, elementosBuscados[i])
        SI posicion ≠ -1 ENTONCES
            ESCRIBIR "Elemento " + elementosBuscados[i] + " encontrado"
        SINO
            ESCRIBIR "Elemento " + elementosBuscados[i] + " no encontrado"
        FIN SI
    FIN PARA
FIN PROCEDIMIENTO
```

## 📊 Análisis comparativo de algoritmos

### Ejemplo: Diferentes enfoques para el mismo problema

#### Problema: Encontrar el par de números más cercano

#### ❌ Enfoque de fuerza bruta O(n²):
```pseudocódigo
FUNCIÓN distanciaMinimaFuerzaBruta(array, tamaño) : FLOAT
    distanciaMin ← INFINITO
    
    PARA i ← 0 HASTA tamaño-2 HACER
        PARA j ← i+1 HASTA tamaño-1 HACER
            distancia ← ABS(array[i] - array[j])
            SI distancia < distanciaMin ENTONCES
                distanciaMin ← distancia
            FIN SI
        FIN PARA
    FIN PARA
    
    RETORNAR distanciaMin
FIN FUNCIÓN
```

#### ✅ Enfoque optimizado O(n log n):
```pseudocódigo
FUNCIÓN distanciaMinimaOptimizada(array, tamaño) : FLOAT
    // Ordenar array O(n log n)
    quickSort(array, 0, tamaño-1)
    
    // Encontrar distancia mínima entre elementos adyacentes O(n)
    distanciaMin ← INFINITO
    PARA i ← 0 HASTA tamaño-2 HACER
        distancia ← ABS(array[i+1] - array[i])
        SI distancia < distanciaMin ENTONCES
            distanciaMin ← distancia
        FIN SI
    FIN PARA
    
    RETORNAR distanciaMin
FIN FUNCIÓN
```

## 🎯 Ejemplo: Sistema de análisis de rendimiento

### Pseudocódigo
```
INICIO
    PROCEDIMIENTO medirTiempoEjecucion(algoritmo, array, tamaño, nombre)
        tiempoInicio ← OBTENER_TIEMPO_MILISEGUNDOS()
        algoritmo(array, tamaño)
        tiempoFinal ← OBTENER_TIEMPO_MILISEGUNDOS()
        tiempoTotal ← tiempoFinal - tiempoInicio
        
        ESCRIBIR nombre + ": " + tiempoTotal + " ms"
    FIN PROCEDIMIENTO
    
    PROCEDIMIENTO generarArrayAleatorio(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← NUMERO_ALEATORIO(1, 10000)
        FIN PARA
    FIN PROCEDIMIENTO
    
    // Comparar algoritmos de ordenamiento
    tamaño ← 1000
    DECLARAR array1[tamaño] : INTEGER
    DECLARAR array2[tamaño] : INTEGER
    DECLARAR array3[tamaño] : INTEGER
    
    generarArrayAleatorio(array1, tamaño)
    copiarArray(array1, array2, tamaño)
    copiarArray(array1, array3, tamaño)
    
    ESCRIBIR "=== COMPARACIÓN DE ALGORITMOS DE ORDENAMIENTO ==="
    ESCRIBIR "Tamaño del array: " + tamaño
    
    medirTiempoEjecucion(ordenamientoBurbuja, array1, tamaño, "Burbuja")
    medirTiempoEjecucion(quickSort, array2, tamaño, "QuickSort")
    medirTiempoEjecucion(mergeSort, array3, tamaño, "Merge Sort")
FIN
```

## 🔍 Consejos para optimización

### ✅ Mejores prácticas:
1. **Mide antes de optimizar** - identifica los cuellos de botella reales
2. **Optimiza el algoritmo** antes que la implementación
3. **Considera el contexto** - ¿qué tamaño de datos manejas?
4. **Balancea tiempo vs espacio** - a veces más memoria = menos tiempo

### ❌ Errores comunes:
1. **Optimización prematura** - no optimices hasta que sea necesario
2. **Ignorar la complejidad** - no solo mires el código, analiza la complejidad
3. **Optimizar código incorrecto** - asegúrate de que funcione antes de optimizar
4. **No considerar casos límite** - optimiza para el caso de uso real

## 📝 Ejemplo de programa completo

```
INICIO
    // Sistema de análisis de complejidad
    DECLARAR array[10000] : INTEGER
    
    PROCEDIMIENTO llenarArrayOrdenado(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← i
        FIN PARA
    FIN PROCEDIMIENTO
    
    PROCEDIMIENTO llenarArrayInverso(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← tamaño - i
        FIN PARA
    FIN PROCEDIMIENTO
    
    PROCEDIMIENTO analizarComplejidad()
        ESCRIBIR "=== ANÁLISIS DE COMPLEJIDAD ==="
        ESCRIBIR ""
        
        ESCRIBIR "1. O(1) - Acceso directo:"
        tiempoInicio ← OBTENER_TIEMPO()
        elemento ← array[5000]
        tiempo ← OBTENER_TIEMPO() - tiempoInicio
        ESCRIBIR "   Tiempo: " + tiempo + " ms (constante)"
        ESCRIBIR ""
        
        ESCRIBIR "2. O(log n) - Búsqueda binaria:"
        tiempoInicio ← OBTENER_TIEMPO()
        posicion ← busquedaBinaria(array, 10000, 5000)
        tiempo ← OBTENER_TIEMPO() - tiempoInicio
        ESCRIBIR "   Tiempo: " + tiempo + " ms (logarítmico)"
        ESCRIBIR ""
        
        ESCRIBIR "3. O(n) - Búsqueda lineal:"
        tiempoInicio ← OBTENER_TIEMPO()
        posicion ← busquedaLineal(array, 10000, 5000)
        tiempo ← OBTENER_TIEMPO() - tiempoInicio
        ESCRIBIR "   Tiempo: " + tiempo + " ms (lineal)"
        ESCRIBIR ""
        
        ESCRIBIR "4. O(n log n) - QuickSort:"
        llenarArrayInverso(array, 10000)
        tiempoInicio ← OBTENER_TIEMPO()
        quickSort(array, 0, 9999)
        tiempo ← OBTENER_TIEMPO() - tiempoInicio
        ESCRIBIR "   Tiempo: " + tiempo + " ms (lineal logarítmico)"
        ESCRIBIR ""
        
        ESCRIBIR "5. O(n²) - Ordenamiento burbuja:"
        llenarArrayInverso(array, 1000)  // Array más pequeño
        tiempoInicio ← OBTENER_TIEMPO()
        ordenamientoBurbuja(array, 1000)
        tiempo ← OBTENER_TIEMPO() - tiempoInicio
        ESCRIBIR "   Tiempo: " + tiempo + " ms (cuadrático)"
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    llenarArrayOrdenado(array, 10000)
    analizarComplejidad()
FIN
```

## ➡️ Fin del Nivel 3

¡Felicidades! Has completado el **Nivel 3 - Programación Avanzada**. Ahora puedes revisar los [ejercicios resueltos](ejercicios-resueltos.md) y practicar con los [ejercicios propuestos](ejercicios-practica.md).

## 🎓 ¡Has completado el curso completo!

Has aprendido conceptos fundamentales que te servirán en cualquier lenguaje de programación:

- ✅ **Funciones y procedimientos** para código modular
- ✅ **Recursión** para problemas naturales
- ✅ **Estructuras de datos avanzadas** para organizar información
- ✅ **Algoritmos eficientes** de ordenamiento y búsqueda
- ✅ **Análisis de complejidad** para optimizar código

**¡Estás listo para aprender cualquier lenguaje de programación con confianza!** 🚀

---

📝 **Resumen**: La optimización y análisis de algoritmos es crucial para escribir código eficiente. La notación Big O nos ayuda a comparar algoritmos objetivamente. Las técnicas de optimización incluyen mejorar algoritmos, usar memoización, optimizar acceso a memoria y elegir la estructura de datos apropiada. Siempre mide el rendimiento real y considera el contexto de uso.

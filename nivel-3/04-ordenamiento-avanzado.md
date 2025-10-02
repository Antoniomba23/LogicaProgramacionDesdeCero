# ⚡ Lección 4: Algoritmos de ordenamiento avanzados

## 📖 Concepto

Los **algoritmos de ordenamiento avanzados** son técnicas más eficientes para organizar datos. A diferencia del ordenamiento burbuja (O(n²)), estos algoritmos pueden ordenar datos en tiempo O(n log n) o incluso O(n), siendo mucho más rápidos para grandes cantidades de datos.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué es el algoritmo QuickSort
- Implementar Merge Sort
- Comparar eficiencia de diferentes algoritmos
- Elegir el algoritmo apropiado según el contexto
- Analizar la complejidad temporal de algoritmos

## ⚡ QuickSort (Ordenamiento rápido)

### ¿Qué es QuickSort?
**QuickSort** es un algoritmo de ordenamiento que usa la estrategia "divide y vencerás":
1. **Elige un pivote** (elemento de referencia)
2. **Divide** el array en dos partes: menores y mayores al pivote
3. **Ordena recursivamente** cada parte
4. **Combina** los resultados

### Ventajas:
- ✅ **Muy rápido** en promedio: O(n log n)
- ✅ **Ordenamiento in-place** (no necesita espacio adicional)
- ✅ **Eficiente** para la mayoría de casos

### Desventajas:
- ❌ **Peor caso**: O(n²) si el pivote es siempre el menor/mayor
- ❌ **No es estable** (puede cambiar orden de elementos iguales)

## 🎯 Ejemplo: Implementación de QuickSort

### Pseudocódigo
```
PROCEDIMIENTO quickSort(array, inicio, fin)
    SI inicio < fin ENTONCES
        pivote ← particionar(array, inicio, fin)
        quickSort(array, inicio, pivote-1)
        quickSort(array, pivote+1, fin)
    FIN SI
FIN PROCEDIMIENTO

FUNCIÓN particionar(array, inicio, fin) : INTEGER
    pivote ← array[fin]  // Elegir último elemento como pivote
    i ← inicio - 1
    
    PARA j ← inicio HASTA fin-1 HACER
        SI array[j] <= pivote ENTONCES
            i ← i + 1
            intercambiar(array, i, j)
        FIN SI
    FIN PARA
    
    intercambiar(array, i+1, fin)
    RETORNAR i+1
FIN FUNCIÓN

PROCEDIMIENTO intercambiar(array, i, j)
    temp ← array[i]
    array[i] ← array[j]
    array[j] ← temp
FIN PROCEDIMIENTO

INICIO
    DECLARAR numeros[8] : INTEGER
    numeros[0] ← 64
    numeros[1] ← 34
    numeros[2] ← 25
    numeros[3] ← 12
    numeros[4] ← 22
    numeros[5] ← 11
    numeros[6] ← 90
    numeros[7] ← 5
    
    ESCRIBIR "Array original:"
    mostrarArray(numeros, 8)
    
    quickSort(numeros, 0, 7)
    
    ESCRIBIR "Array ordenado con QuickSort:"
    mostrarArray(numeros, 8)
FIN
```

### Visualización del proceso (primer paso):
```
Array original: [64, 34, 25, 12, 22, 11, 90, 5]
Pivote = 5 (último elemento)

Después de particionar:
- Elementos <= 5: [5]
- Elementos > 5: [64, 34, 25, 12, 22, 11, 90]

Array después de partición: [5, 34, 25, 12, 22, 11, 64, 90]
Pivote en posición 0

Ahora ordenar recursivamente:
- Subarray izquierdo: [5] (ya ordenado)
- Subarray derecho: [34, 25, 12, 22, 11, 64, 90]
```

## 🔄 Merge Sort (Ordenamiento por mezcla)

### ¿Qué es Merge Sort?
**Merge Sort** también usa "divide y vencerás", pero de manera diferente:
1. **Divide** el array por la mitad repetidamente
2. **Ordena** cada mitad recursivamente
3. **Mezcla** las mitades ordenadas

### Ventajas:
- ✅ **Siempre O(n log n)** - rendimiento consistente
- ✅ **Estable** - mantiene orden de elementos iguales
- ✅ **Predecible** - no depende del orden de entrada

### Desventajas:
- ❌ **Necesita espacio adicional** O(n)
- ❌ **Más lento** que QuickSort en la práctica

## 🎯 Ejemplo: Implementación de Merge Sort

### Pseudocódigo
```
PROCEDIMIENTO mergeSort(array, inicio, fin)
    SI inicio < fin ENTONCES
        medio ← (inicio + fin) / 2
        mergeSort(array, inicio, medio)
        mergeSort(array, medio+1, fin)
        mezclar(array, inicio, medio, fin)
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO mezclar(array, inicio, medio, fin)
    // Crear arrays temporales
    DECLARAR izquierda[medio-inicio+1] : INTEGER
    DECLARAR derecha[fin-medio] : INTEGER
    
    // Copiar datos a arrays temporales
    PARA i ← 0 HASTA medio-inicio HACER
        izquierda[i] ← array[inicio + i]
    FIN PARA
    
    PARA j ← 0 HASTA fin-medio-1 HACER
        derecha[j] ← array[medio + 1 + j]
    FIN PARA
    
    // Mezclar los arrays temporales
    i ← 0  // Índice del array izquierdo
    j ← 0  // Índice del array derecho
    k ← inicio  // Índice del array original
    
    MIENTRAS i < (medio-inicio+1) Y j < (fin-medio) HACER
        SI izquierda[i] <= derecha[j] ENTONCES
            array[k] ← izquierda[i]
            i ← i + 1
        SINO
            array[k] ← derecha[j]
            j ← j + 1
        FIN SI
        k ← k + 1
    FIN MIENTRAS
    
    // Copiar elementos restantes
    MIENTRAS i < (medio-inicio+1) HACER
        array[k] ← izquierda[i]
        i ← i + 1
        k ← k + 1
    FIN MIENTRAS
    
    MIENTRAS j < (fin-medio) HACER
        array[k] ← derecha[j]
        j ← j + 1
        k ← k + 1
    FIN MIENTRAS
FIN PROCEDIMIENTO

INICIO
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 38
    numeros[1] ← 27
    numeros[2] ← 43
    numeros[3] ← 3
    numeros[4] ← 9
    numeros[5] ← 82
    
    ESCRIBIR "Array original:"
    mostrarArray(numeros, 6)
    
    mergeSort(numeros, 0, 5)
    
    ESCRIBIR "Array ordenado con Merge Sort:"
    mostrarArray(numeros, 6)
FIN
```

### Visualización del proceso:
```
Array original: [38, 27, 43, 3, 9, 82]

División:
[38, 27, 43] y [3, 9, 82]

División recursiva:
[38, 27] [43] y [3, 9] [82]

División final:
[38] [27] [43] y [3] [9] [82]

Mezcla:
[27, 38] [43] y [3, 9] [82]

Mezcla:
[27, 38, 43] y [3, 9, 82]

Mezcla final:
[3, 9, 27, 38, 43, 82]
```

## 🚀 Heap Sort (Ordenamiento por montículo)

### ¿Qué es Heap Sort?
**Heap Sort** usa una estructura de datos llamada "heap" (montículo):
1. **Construye** un heap máximo
2. **Extrae** el elemento máximo repetidamente
3. **Coloca** cada elemento en su posición correcta

### Ventajas:
- ✅ **O(n log n)** en todos los casos
- ✅ **Ordenamiento in-place**
- ✅ **Estable** en tiempo

### Desventajas:
- ❌ **No es estable** (puede cambiar orden de elementos iguales)
- ❌ **Cache-unfriendly** (acceso no secuencial a memoria)

## 🎯 Ejemplo: Implementación de Heap Sort

### Pseudocódigo
```
PROCEDIMIENTO heapSort(array, tamaño)
    // Construir heap máximo
    PARA i ← (tamaño/2)-1 HASTA 0 PASO -1 HACER
        heapify(array, tamaño, i)
    FIN PARA
    
    // Extraer elementos uno por uno
    PARA i ← tamaño-1 HASTA 0 PASO -1 HACER
        intercambiar(array, 0, i)
        heapify(array, i, 0)
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO heapify(array, tamaño, indice)
    mayor ← indice
    izquierdo ← 2*indice + 1
    derecho ← 2*indice + 2
    
    SI izquierdo < tamaño Y array[izquierdo] > array[mayor] ENTONCES
        mayor ← izquierdo
    FIN SI
    
    SI derecho < tamaño Y array[derecho] > array[mayor] ENTONCES
        mayor ← derecho
    FIN SI
    
    SI mayor ≠ indice ENTONCES
        intercambiar(array, indice, mayor)
        heapify(array, tamaño, mayor)
    FIN SI
FIN PROCEDIMIENTO

INICIO
    DECLARAR numeros[7] : INTEGER
    numeros[0] ← 64
    numeros[1] ← 34
    numeros[2] ← 25
    numeros[3] ← 12
    numeros[4] ← 22
    numeros[5] ← 11
    numeros[6] ← 90
    
    ESCRIBIR "Array original:"
    mostrarArray(numeros, 7)
    
    heapSort(numeros, 7)
    
    ESCRIBIR "Array ordenado con Heap Sort:"
    mostrarArray(numeros, 7)
FIN
```

## 📊 Comparación de algoritmos de ordenamiento

### Complejidad temporal:

| Algoritmo | Mejor caso | Caso promedio | Peor caso | Espacio |
|-----------|------------|---------------|-----------|---------|
| Burbuja | O(n) | O(n²) | O(n²) | O(1) |
| QuickSort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |

### Cuándo usar cada algoritmo:

#### Burbuja:
- ✅ **Arrays pequeños** (< 50 elementos)
- ✅ **Implementación simple**
- ✅ **Datos casi ordenados**

#### QuickSort:
- ✅ **Uso general** (más rápido en la práctica)
- ✅ **Memoria limitada**
- ❌ **No usar si necesitas estabilidad**

#### Merge Sort:
- ✅ **Necesitas estabilidad**
- ✅ **Rendimiento consistente**
- ✅ **Ordenamiento externo** (archivos grandes)

#### Heap Sort:
- ✅ **Memoria limitada**
- ✅ **Rendimiento garantizado**
- ✅ **Sistemas en tiempo real**

## 🎯 Ejemplo: Comparador de algoritmos

### Pseudocódigo
```
PROCEDIMIENTO ordenarConBurbuja(array, tamaño)
    PARA i ← 0 HASTA tamaño-2 HACER
        PARA j ← 0 HASTA tamaño-2-i HACER
            SI array[j] > array[j+1] ENTONCES
                intercambiar(array, j, j+1)
            FIN SI
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

INICIO
    tamaño ← 1000
    
    // Crear array de prueba
    DECLARAR numeros1[tamaño] : INTEGER
    DECLARAR numeros2[tamaño] : INTEGER
    DECLARAR numeros3[tamaño] : INTEGER
    
    // Llenar con números aleatorios
    PARA i ← 0 HASTA tamaño-1 HACER
        valor ← NUMERO_ALEATORIO(1, 1000)
        numeros1[i] ← valor
        numeros2[i] ← valor
        numeros3[i] ← valor
    FIN PARA
    
    ESCRIBIR "Comparando algoritmos de ordenamiento..."
    ESCRIBIR "Tamaño del array: " + tamaño
    
    // Medir tiempo de Burbuja
    tiempoInicio ← OBTENER_TIEMPO()
    ordenarConBurbuja(numeros1, tamaño)
    tiempoBurbuja ← OBTENER_TIEMPO() - tiempoInicio
    
    // Medir tiempo de QuickSort
    tiempoInicio ← OBTENER_TIEMPO()
    quickSort(numeros2, 0, tamaño-1)
    tiempoQuickSort ← OBTENER_TIEMPO() - tiempoInicio
    
    // Medir tiempo de Merge Sort
    tiempoInicio ← OBTENER_TIEMPO()
    mergeSort(numeros3, 0, tamaño-1)
    tiempoMergeSort ← OBTENER_TIEMPO() - tiempoInicio
    
    ESCRIBIR "Resultados:"
    ESCRIBIR "Burbuja: " + tiempoBurbuja + " ms"
    ESCRIBIR "QuickSort: " + tiempoQuickSort + " ms"
    ESCRIBIR "Merge Sort: " + tiempoMergeSort + " ms"
FIN
```

## 🎯 Ejemplo: Ordenamiento de objetos complejos

### Problema
Ordenar una lista de estudiantes por promedio (descendente) y luego por nombre (ascendente).

### Pseudocódigo
```
ESTRUCTURA Estudiante
    nombre : STRING
    promedio : FLOAT
    edad : INTEGER
FIN ESTRUCTURA

PROCEDIMIENTO ordenarEstudiantes(estudiantes, cantidad)
    // Usar Merge Sort para ordenamiento estable
    mergeSortEstudiantes(estudiantes, 0, cantidad-1)
FIN PROCEDIMIENTO

PROCEDIMIENTO mergeSortEstudiantes(estudiantes, inicio, fin)
    SI inicio < fin ENTONCES
        medio ← (inicio + fin) / 2
        mergeSortEstudiantes(estudiantes, inicio, medio)
        mergeSortEstudiantes(estudiantes, medio+1, fin)
        mezclarEstudiantes(estudiantes, inicio, medio, fin)
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO mezclarEstudiantes(estudiantes, inicio, medio, fin)
    // Crear arrays temporales
    DECLARAR izquierda[medio-inicio+1] : Estudiante
    DECLARAR derecha[fin-medio] : Estudiante
    
    // Copiar datos
    PARA i ← 0 HASTA medio-inicio HACER
        izquierda[i] ← estudiantes[inicio + i]
    FIN PARA
    
    PARA j ← 0 HASTA fin-medio-1 HACER
        derecha[j] ← estudiantes[medio + 1 + j]
    FIN PARA
    
    // Mezclar
    i ← 0
    j ← 0
    k ← inicio
    
    MIENTRAS i < (medio-inicio+1) Y j < (fin-medio) HACER
        SI compararEstudiantes(izquierda[i], derecha[j]) <= 0 ENTONCES
            estudiantes[k] ← izquierda[i]
            i ← i + 1
        SINO
            estudiantes[k] ← derecha[j]
            j ← j + 1
        FIN SI
        k ← k + 1
    FIN MIENTRAS
    
    // Copiar elementos restantes
    MIENTRAS i < (medio-inicio+1) HACER
        estudiantes[k] ← izquierda[i]
        i ← i + 1
        k ← k + 1
    FIN MIENTRAS
    
    MIENTRAS j < (fin-medio) HACER
        estudiantes[k] ← derecha[j]
        j ← j + 1
        k ← k + 1
    FIN MIENTRAS
FIN PROCEDIMIENTO

FUNCIÓN compararEstudiantes(est1, est2) : INTEGER
    // Primero comparar por promedio (descendente)
    SI est1.promedio > est2.promedio ENTONCES
        RETORNAR -1
    SINO SI est1.promedio < est2.promedio ENTONCES
        RETORNAR 1
    SINO
        // Si promedios iguales, comparar por nombre (ascendente)
        SI est1.nombre < est2.nombre ENTONCES
            RETORNAR -1
        SINO SI est1.nombre > est2.nombre ENTONCES
            RETORNAR 1
        SINO
            RETORNAR 0
        FIN SI
    FIN SI
FIN FUNCIÓN

INICIO
    DECLARAR estudiantes[5] : Estudiante
    
    estudiantes[0].nombre ← "Ana García"
    estudiantes[0].promedio ← 8.5
    estudiantes[0].edad ← 20
    
    estudiantes[1].nombre ← "Carlos López"
    estudiantes[1].promedio ← 8.5
    estudiantes[1].edad ← 19
    
    estudiantes[2].nombre ← "María Rodríguez"
    estudiantes[2].promedio ← 9.1
    estudiantes[2].edad ← 21
    
    estudiantes[3].nombre ← "Luis Martínez"
    estudiantes[3].promedio ← 7.2
    estudiantes[3].edad ← 20
    
    estudiantes[4].nombre ← "Sofia González"
    estudiantes[4].promedio ← 8.9
    estudiantes[4].edad ← 19
    
    ESCRIBIR "Estudiantes originales:"
    mostrarEstudiantes(estudiantes, 5)
    
    ordenarEstudiantes(estudiantes, 5)
    
    ESCRIBIR "Estudiantes ordenados:"
    mostrarEstudiantes(estudiantes, 5)
FIN
```

## 🎯 Actividad práctica

### Ejercicio 1: Implementar QuickSort con diferentes pivotes
Compara el rendimiento usando el primer, medio y último elemento como pivote.

### Ejercicio 2: Ordenamiento híbrido
Combina QuickSort con ordenamiento burbuja para arrays pequeños.

### Ejercicio 3: Ordenamiento de strings
Implementa Merge Sort para ordenar un array de nombres alfabéticamente.

## 🔍 Consejos para algoritmos de ordenamiento

### ✅ Optimizaciones:
1. **Usa algoritmos híbridos** - combina diferentes técnicas
2. **Elige el pivote inteligentemente** en QuickSort
3. **Detén la recursión** en arrays pequeños
4. **Usa ordenamiento in-place** cuando la memoria es limitada

### 📊 Análisis de rendimiento:
1. **Mide tiempos reales** con diferentes tamaños de datos
2. **Considera el contexto** - estabilidad, memoria, tiempo
3. **Prueba con datos reales** - no solo casos ideales
4. **Optimiza según el caso de uso** específico

## 📝 Ejemplo de programa completo

```
INICIO
    // Sistema de ordenamiento inteligente
    DECLARAR numeros[1000] : INTEGER
    
    PROCEDIMIENTO llenarArrayAleatorio(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← NUMERO_ALEATORIO(1, 10000)
        FIN PARA
    FIN PROCEDIMIENTO
    
    FUNCIÓN elegirAlgoritmo(tamaño, tipoDatos) : STRING
        SI tamaño < 50 ENTONCES
            RETORNAR "Burbuja"
        SINO SI tamaño < 1000 ENTONCES
            RETORNAR "QuickSort"
        SINO SI tipoDatos = "casi_ordenado" ENTONCES
            RETORNAR "Burbuja"
        SINO
            RETORNAR "Merge Sort"
        FIN SI
    FIN FUNCIÓN
    
    PROCEDIMIENTO ordenarInteligente(array, tamaño)
        algoritmo ← elegirAlgoritmo(tamaño, "aleatorio")
        
        ESCRIBIR "Algoritmo seleccionado: " + algoritmo
        
        SI algoritmo = "Burbuja" ENTONCES
            ordenarConBurbuja(array, tamaño)
        SINO SI algoritmo = "QuickSort" ENTONCES
            quickSort(array, 0, tamaño-1)
        SINO
            mergeSort(array, 0, tamaño-1)
        FIN SI
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    ESCRIBIR "=== SISTEMA DE ORDENAMIENTO INTELIGENTE ==="
    
    llenarArrayAleatorio(numeros, 1000)
    
    ESCRIBIR "Array generado (primeros 10 elementos):"
    PARA i ← 0 HASTA 9 HACER
        ESCRIBIR numeros[i] + " " SIN_SALTO_LINEA
    FIN PARA
    ESCRIBIR ""
    
    ordenarInteligente(numeros, 1000)
    
    ESCRIBIR "Array ordenado (primeros 10 elementos):"
    PARA i ← 0 HASTA 9 HACER
        ESCRIBIR numeros[i] + " " SIN_SALTO_LINEA
    FIN PARA
    ESCRIBIR ""
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](05-busqueda-avanzada.md) aprenderemos sobre **algoritmos de búsqueda avanzados** como búsqueda binaria y búsqueda por interpolación.

---

📝 **Resumen**: Los algoritmos de ordenamiento avanzados como QuickSort, Merge Sort y Heap Sort son mucho más eficientes que el ordenamiento burbuja. QuickSort es rápido en promedio, Merge Sort es estable y consistente, y Heap Sort garantiza O(n log n) en todos los casos. Elegir el algoritmo correcto depende del contexto y los requerimientos específicos.

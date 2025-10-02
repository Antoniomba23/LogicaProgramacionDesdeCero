# ⚡ Lección 5: Algoritmos de búsqueda avanzados

## 📖 Concepto

Los **algoritmos de búsqueda avanzados** son técnicas más eficientes para encontrar elementos en estructuras de datos. Van más allá de la búsqueda lineal (O(n)) y pueden lograr búsquedas en tiempo O(log n) o incluso mejor.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Implementar búsqueda binaria correctamente
- Entender búsqueda por interpolación
- Usar búsqueda ternaria
- Aplicar búsquedas en estructuras de datos complejas
- Elegir el algoritmo de búsqueda apropiado

## 🔍 Búsqueda Binaria

### ¿Qué es la búsqueda binaria?
La **búsqueda binaria** es un algoritmo que busca en un array **ordenado** dividiendo repetidamente el espacio de búsqueda por la mitad.

### ¿Cómo funciona?
1. **Compara** el elemento buscado con el elemento central
2. **Si es igual**: elemento encontrado
3. **Si es menor**: busca en la mitad izquierda
4. **Si es mayor**: busca en la mitad derecha
5. **Repite** hasta encontrar o descartar

### Ventajas:
- ✅ **Muy eficiente**: O(log n)
- ✅ **Determinístico**: siempre encuentra la solución
- ✅ **Simple de implementar**

### Requisitos:
- ❌ **Array debe estar ordenado**
- ❌ **Acceso aleatorio** por índice

## 🎯 Ejemplo: Búsqueda binaria iterativa

### Pseudocódigo
```
FUNCIÓN busquedaBinaria(array, tamaño, elemento) : INTEGER
    inicio ← 0
    fin ← tamaño - 1
    
    MIENTRAS inicio <= fin HACER
        medio ← (inicio + fin) / 2
        
        SI array[medio] = elemento ENTONCES
            RETORNAR medio
        SINO SI array[medio] < elemento ENTONCES
            inicio ← medio + 1
        SINO
            fin ← medio - 1
        FIN SI
    FIN MIENTRAS
    
    RETORNAR -1  // No encontrado
FIN FUNCIÓN

INICIO
    DECLARAR numeros[10] : INTEGER
    numeros[0] ← 2
    numeros[1] ← 5
    numeros[2] ← 8
    numeros[3] ← 12
    numeros[4] ← 16
    numeros[5] ← 23
    numeros[6] ← 38
    numeros[7] ← 45
    numeros[8] ← 56
    numeros[9] ← 78
    
    ESCRIBIR "Array ordenado:"
    mostrarArray(numeros, 10)
    
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    posicion ← busquedaBinaria(numeros, 10, numeroBuscado)
    
    SI posicion = -1 ENTONCES
        ESCRIBIR "Número no encontrado"
    SINO
        ESCRIBIR "Número encontrado en la posición: " + posicion
    FIN SI
FIN
```

### Visualización del proceso (buscando 23):
```
Array: [2, 5, 8, 12, 16, 23, 38, 45, 56, 78]
Buscar: 23

Iteración 1: inicio=0, fin=9, medio=4
array[4] = 16 < 23 → buscar en derecha
inicio = 5

Iteración 2: inicio=5, fin=9, medio=7
array[7] = 45 > 23 → buscar en izquierda
fin = 6

Iteración 3: inicio=5, fin=6, medio=5
array[5] = 23 = 23 → ¡Encontrado!
```

## 🔄 Búsqueda binaria recursiva

### Pseudocódigo
```
FUNCIÓN busquedaBinariaRecursiva(array, inicio, fin, elemento) : INTEGER
    SI inicio > fin ENTONCES
        RETORNAR -1  // No encontrado
    FIN SI
    
    medio ← (inicio + fin) / 2
    
    SI array[medio] = elemento ENTONCES
        RETORNAR medio
    SINO SI array[medio] < elemento ENTONCES
        RETORNAR busquedaBinariaRecursiva(array, medio+1, fin, elemento)
    SINO
        RETORNAR busquedaBinariaRecursiva(array, inicio, medio-1, elemento)
    FIN SI
FIN FUNCIÓN

INICIO
    DECLARAR numeros[8] : INTEGER
    numeros[0] ← 1
    numeros[1] ← 4
    numeros[2] ← 7
    numeros[3] ← 10
    numeros[4] ← 15
    numeros[5] ← 22
    numeros[6] ← 30
    numeros[7] ← 45
    
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    posicion ← busquedaBinariaRecursiva(numeros, 0, 7, numeroBuscado)
    
    SI posicion = -1 ENTONCES
        ESCRIBIR "Número no encontrado"
    SINO
        ESCRIBIR "Número encontrado en la posición: " + posicion
    FIN SI
FIN
```

## 🎯 Búsqueda de primera y última ocurrencia

### Problema
Encontrar la primera y última posición de un elemento que puede aparecer múltiples veces.

### Pseudocódigo
```
FUNCIÓN buscarPrimeraOcurrencia(array, tamaño, elemento) : INTEGER
    inicio ← 0
    fin ← tamaño - 1
    resultado ← -1
    
    MIENTRAS inicio <= fin HACER
        medio ← (inicio + fin) / 2
        
        SI array[medio] = elemento ENTONCES
            resultado ← medio
            fin ← medio - 1  // Seguir buscando a la izquierda
        SINO SI array[medio] < elemento ENTONCES
            inicio ← medio + 1
        SINO
            fin ← medio - 1
        FIN SI
    FIN MIENTRAS
    
    RETORNAR resultado
FIN FUNCIÓN

FUNCIÓN buscarUltimaOcurrencia(array, tamaño, elemento) : INTEGER
    inicio ← 0
    fin ← tamaño - 1
    resultado ← -1
    
    MIENTRAS inicio <= fin HACER
        medio ← (inicio + fin) / 2
        
        SI array[medio] = elemento ENTONCES
            resultado ← medio
            inicio ← medio + 1  // Seguir buscando a la derecha
        SINO SI array[medio] < elemento ENTONCES
            inicio ← medio + 1
        SINO
            fin ← medio - 1
        FIN SI
    FIN MIENTRAS
    
    RETORNAR resultado
FIN FUNCIÓN

INICIO
    DECLARAR numeros[10] : INTEGER
    numeros[0] ← 1
    numeros[1] ← 3
    numeros[2] ← 5
    numeros[3] ← 5
    numeros[4] ← 5
    numeros[5] ← 7
    numeros[6] ← 9
    numeros[7] ← 11
    numeros[8] ← 13
    numeros[9] ← 15
    
    ESCRIBIR "Array: [1, 3, 5, 5, 5, 7, 9, 11, 13, 15]"
    ESCRIBIR "Buscar todas las ocurrencias del 5:"
    
    primera ← buscarPrimeraOcurrencia(numeros, 10, 5)
    ultima ← buscarUltimaOcurrencia(numeros, 10, 5)
    
    SI primera = -1 ENTONCES
        ESCRIBIR "Elemento no encontrado"
    SINO
        ESCRIBIR "Primera ocurrencia en posición: " + primera
        ESCRIBIR "Última ocurrencia en posición: " + ultima
        ESCRIBIR "Total de ocurrencias: " + (ultima - primera + 1)
    FIN SI
FIN
```

## 🔍 Búsqueda por Interpolación

### ¿Qué es la búsqueda por interpolación?
La **búsqueda por interpolación** es una mejora de la búsqueda binaria que estima la posición del elemento basándose en los valores de los elementos.

### Fórmula de interpolación:
```
posicion = inicio + ((elemento - array[inicio]) * (fin - inicio)) / (array[fin] - array[inicio])
```

### Ventajas:
- ✅ **Más rápida** que búsqueda binaria para datos uniformemente distribuidos
- ✅ **O(log log n)** en el mejor caso

### Desventajas:
- ❌ **O(n)** en el peor caso (datos mal distribuidos)
- ❌ **Más compleja** de implementar

## 🎯 Ejemplo: Búsqueda por interpolación

### Pseudocódigo
```
FUNCIÓN busquedaInterpolacion(array, tamaño, elemento) : INTEGER
    inicio ← 0
    fin ← tamaño - 1
    
    MIENTRAS inicio <= fin Y elemento >= array[inicio] Y elemento <= array[fin] HACER
        // Evitar división por cero
        SI array[inicio] = array[fin] ENTONCES
            SI array[inicio] = elemento ENTONCES
                RETORNAR inicio
            SINO
                RETORNAR -1
            FIN SI
        FIN SI
        
        // Calcular posición estimada
        posicion ← inicio + ((elemento - array[inicio]) * (fin - inicio)) / (array[fin] - array[inicio])
        
        SI array[posicion] = elemento ENTONCES
            RETORNAR posicion
        SINO SI array[posicion] < elemento ENTONCES
            inicio ← posicion + 1
        SINO
            fin ← posicion - 1
        FIN SI
    FIN MIENTRAS
    
    RETORNAR -1
FIN FUNCIÓN

INICIO
    DECLARAR numeros[10] : INTEGER
    numeros[0] ← 10
    numeros[1] ← 20
    numeros[2] ← 30
    numeros[3] ← 40
    numeros[4] ← 50
    numeros[5] ← 60
    numeros[6] ← 70
    numeros[7] ← 80
    numeros[8] ← 90
    numeros[9] ← 100
    
    ESCRIBIR "Array uniforme: [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]"
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    posicion ← busquedaInterpolacion(numeros, 10, numeroBuscado)
    
    SI posicion = -1 ENTONCES
        ESCRIBIR "Número no encontrado"
    SINO
        ESCRIBIR "Número encontrado en la posición: " + posicion
    FIN SI
FIN
```

## 🔍 Búsqueda Ternaria

### ¿Qué es la búsqueda ternaria?
La **búsqueda ternaria** divide el espacio de búsqueda en **tres partes** en lugar de dos, lo que puede ser más eficiente en ciertos casos.

### Pseudocódigo
```
FUNCIÓN busquedaTernaria(array, inicio, fin, elemento) : INTEGER
    SI inicio > fin ENTONCES
        RETORNAR -1
    FIN SI
    
    tercio1 ← inicio + (fin - inicio) / 3
    tercio2 ← fin - (fin - inicio) / 3
    
    SI array[tercio1] = elemento ENTONCES
        RETORNAR tercio1
    SINO SI array[tercio2] = elemento ENTONCES
        RETORNAR tercio2
    SINO SI elemento < array[tercio1] ENTONCES
        RETORNAR busquedaTernaria(array, inicio, tercio1-1, elemento)
    SINO SI elemento > array[tercio2] ENTONCES
        RETORNAR busquedaTernaria(array, tercio2+1, fin, elemento)
    SINO
        RETORNAR busquedaTernaria(array, tercio1+1, tercio2-1, elemento)
    FIN SI
FIN FUNCIÓN
```

## 🎯 Búsqueda en matriz ordenada

### Problema
Buscar un elemento en una matriz donde cada fila y columna está ordenada.

### Pseudocódigo
```
FUNCIÓN buscarEnMatriz(matriz, filas, columnas, elemento) : BOOLEAN
    fila ← 0
    columna ← columnas - 1  // Empezar desde la esquina superior derecha
    
    MIENTRAS fila < filas Y columna >= 0 HACER
        SI matriz[fila][columna] = elemento ENTONCES
            ESCRIBIR "Elemento encontrado en posición [" + fila + "][" + columna + "]"
            RETORNAR VERDADERO
        SINO SI matriz[fila][columna] > elemento ENTONCES
            columna ← columna - 1  // Ir a la izquierda
        SINO
            fila ← fila + 1  // Ir hacia abajo
        FIN SI
    FIN MIENTRAS
    
    ESCRIBIR "Elemento no encontrado"
    RETORNAR FALSO
FIN FUNCIÓN

INICIO
    DECLARAR matriz[4][4] : INTEGER
    
    // Matriz ordenada por filas y columnas
    matriz[0][0] ← 1
    matriz[0][1] ← 4
    matriz[0][2] ← 7
    matriz[0][3] ← 11
    matriz[1][0] ← 2
    matriz[1][1] ← 5
    matriz[1][2] ← 8
    matriz[1][3] ← 12
    matriz[2][0] ← 3
    matriz[2][1] ← 6
    matriz[2][2] ← 9
    matriz[2][3] ← 16
    matriz[3][0] ← 10
    matriz[3][1] ← 13
    matriz[3][2] ← 14
    matriz[3][3] ← 17
    
    ESCRIBIR "Matriz ordenada:"
    mostrarMatriz(matriz, 4, 4)
    
    ESCRIBIR "Ingresa el elemento a buscar:"
    LEER elemento
    
    buscarEnMatriz(matriz, 4, 4, elemento)
FIN
```

## 📊 Comparación de algoritmos de búsqueda

### Complejidad temporal:

| Algoritmo | Mejor caso | Caso promedio | Peor caso | Requisitos |
|-----------|------------|---------------|-----------|------------|
| Búsqueda lineal | O(1) | O(n) | O(n) | Array no ordenado |
| Búsqueda binaria | O(1) | O(log n) | O(log n) | Array ordenado |
| Búsqueda por interpolación | O(1) | O(log log n) | O(n) | Array ordenado, distribución uniforme |
| Búsqueda ternaria | O(1) | O(log₃ n) | O(log₃ n) | Array ordenado |

### Cuándo usar cada algoritmo:

#### Búsqueda lineal:
- ✅ **Arrays no ordenados**
- ✅ **Arrays pequeños**
- ✅ **Búsquedas infrecuentes**

#### Búsqueda binaria:
- ✅ **Arrays ordenados**
- ✅ **Uso general**
- ✅ **Implementación simple**

#### Búsqueda por interpolación:
- ✅ **Datos uniformemente distribuidos**
- ✅ **Arrays grandes**
- ✅ **Búsquedas frecuentes**

#### Búsqueda ternaria:
- ✅ **Arrays ordenados**
- ✅ **Cuando la distribución es conocida**
- ✅ **Optimizaciones específicas**

## 🎯 Ejemplo: Sistema de búsqueda inteligente

### Pseudocódigo
```
INICIO
    DECLARAR numeros[1000] : INTEGER
    
    PROCEDIMIENTO llenarArrayOrdenado(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← i * 2  // Números pares ordenados
        FIN PARA
    FIN PROCEDIMIENTO
    
    FUNCIÓN elegirAlgoritmoBusqueda(tamaño, distribucion) : STRING
        SI tamaño < 50 ENTONCES
            RETORNAR "Lineal"
        SINO SI distribucion = "uniforme" ENTONCES
            RETORNAR "Interpolacion"
        SINO
            RETORNAR "Binaria"
        FIN SI
    FIN FUNCIÓN
    
    PROCEDIMIENTO buscarInteligente(array, tamaño, elemento)
        algoritmo ← elegirAlgoritmoBusqueda(tamaño, "uniforme")
        
        ESCRIBIR "Algoritmo seleccionado: " + algoritmo
        
        tiempoInicio ← OBTENER_TIEMPO()
        
        SI algoritmo = "Lineal" ENTONCES
            posicion ← busquedaLineal(array, tamaño, elemento)
        SINO SI algoritmo = "Binaria" ENTONCES
            posicion ← busquedaBinaria(array, tamaño, elemento)
        SINO
            posicion ← busquedaInterpolacion(array, tamaño, elemento)
        FIN SI
        
        tiempoTotal ← OBTENER_TIEMPO() - tiempoInicio
        
        SI posicion = -1 ENTONCES
            ESCRIBIR "Elemento no encontrado"
        SINO
            ESCRIBIR "Elemento encontrado en posición: " + posicion
        FIN SI
        
        ESCRIBIR "Tiempo de búsqueda: " + tiempoTotal + " ms"
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    llenarArrayOrdenado(numeros, 1000)
    
    ESCRIBIR "Ingresa el número a buscar (0-1998, números pares):"
    LEER numeroBuscado
    
    buscarInteligente(numeros, 1000, numeroBuscado)
FIN
```

## 🎯 Actividad práctica

### Ejercicio 1: Búsqueda de rango
Implementa una función que encuentre todos los elementos en un rango dado.

### Ejercicio 2: Búsqueda en array rotado
Busca un elemento en un array ordenado que ha sido rotado.

### Ejercicio 3: Búsqueda de elemento más cercano
Encuentra el elemento más cercano a un valor dado en un array ordenado.

## 🔍 Consejos para algoritmos de búsqueda

### ✅ Optimizaciones:
1. **Mantén arrays ordenados** cuando sea posible
2. **Usa búsqueda binaria** para arrays grandes ordenados
3. **Considera la distribución** de datos para elegir algoritmo
4. **Implementa búsquedas híbridas** para diferentes casos

### 📊 Análisis de rendimiento:
1. **Mide tiempos reales** con diferentes tamaños
2. **Considera el costo de ordenar** vs búsqueda lineal
3. **Evalúa frecuencia** de búsquedas
4. **Optimiza según el caso de uso** específico

## 📝 Ejemplo de programa completo

```
INICIO
    // Sistema de búsqueda en base de datos de estudiantes
    DECLARAR estudiantes[100] : Estudiante
    cantidadEstudiantes ← 0
    
    ESTRUCTURA Estudiante
        id : INTEGER
        nombre : STRING
        promedio : FLOAT
    FIN ESTRUCTURA
    
    PROCEDIMIENTO agregarEstudiante(id, nombre, promedio)
        estudiantes[cantidadEstudiantes].id ← id
        estudiantes[cantidadEstudiantes].nombre ← nombre
        estudiantes[cantidadEstudiantes].promedio ← promedio
        cantidadEstudiantes ← cantidadEstudiantes + 1
    FIN PROCEDIMIENTO
    
    PROCEDIMIENTO ordenarPorID()
        // Usar QuickSort para ordenar por ID
        quickSortEstudiantes(estudiantes, 0, cantidadEstudiantes-1)
    FIN PROCEDIMIENTO
    
    FUNCIÓN buscarPorID(id) : INTEGER
        // Usar búsqueda binaria
        inicio ← 0
        fin ← cantidadEstudiantes - 1
        
        MIENTRAS inicio <= fin HACER
            medio ← (inicio + fin) / 2
            
            SI estudiantes[medio].id = id ENTONCES
                RETORNAR medio
            SINO SI estudiantes[medio].id < id ENTONCES
                inicio ← medio + 1
            SINO
                fin ← medio - 1
            FIN SI
        FIN MIENTRAS
        
        RETORNAR -1
    FIN FUNCIÓN
    
    PROCEDIMIENTO buscarPorNombre(nombre)
        encontrado ← FALSO
        PARA i ← 0 HASTA cantidadEstudiantes-1 HACER
            SI estudiantes[i].nombre = nombre ENTONCES
                ESCRIBIR "ID: " + estudiantes[i].id + ", Nombre: " + estudiantes[i].nombre + ", Promedio: " + estudiantes[i].promedio
                encontrado ← VERDADERO
            FIN SI
        FIN PARA
        
        SI encontrado = FALSO ENTONCES
            ESCRIBIR "Estudiante no encontrado"
        FIN SI
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    ESCRIBIR "=== SISTEMA DE BÚSQUEDA DE ESTUDIANTES ==="
    
    agregarEstudiante(101, "Ana García", 8.5)
    agregarEstudiante(102, "Carlos López", 7.2)
    agregarEstudiante(103, "María Rodríguez", 9.1)
    agregarEstudiante(104, "Luis Martínez", 6.8)
    agregarEstudiante(105, "Sofia González", 8.9)
    
    ordenarPorID()
    
    ESCRIBIR "Buscar estudiante por ID 103:"
    posicion ← buscarPorID(103)
    SI posicion ≠ -1 ENTONCES
        ESCRIBIR "Encontrado: " + estudiantes[posicion].nombre + " - " + estudiantes[posicion].promedio
    FIN SI
    
    ESCRIBIR "Buscar estudiante por nombre 'Ana García':"
    buscarPorNombre("Ana García")
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](06-optimizacion-algoritmos.md) aprenderemos sobre **optimización y análisis de algoritmos**, incluyendo la notación Big O y técnicas de optimización.

---

📝 **Resumen**: Los algoritmos de búsqueda avanzados son mucho más eficientes que la búsqueda lineal. La búsqueda binaria es la más común y práctica, la búsqueda por interpolación es más rápida para datos uniformes, y la búsqueda ternaria puede ser útil en casos específicos. Elegir el algoritmo correcto depende de los requisitos y características de los datos.

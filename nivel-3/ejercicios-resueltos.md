# 📝 Ejercicios resueltos (Nivel 3)

Aquí encontrarás **ejercicios completos** del Nivel 3 con sus soluciones paso a paso. Estos ejemplos te ayudarán a entender cómo aplicar funciones, recursión, estructuras de datos avanzadas y algoritmos optimizados.

## ✅ Ejemplo 1: Calculadora modular con funciones

### Problema
Crear una calculadora que use funciones para cada operación matemática.

### Solución paso a paso

#### Paso 1: Definir las funciones
```
FUNCIÓN sumar(a, b) : FLOAT
    RETORNAR a + b
FIN FUNCIÓN

FUNCIÓN restar(a, b) : FLOAT
    RETORNAR a - b
FIN FUNCIÓN

FUNCIÓN multiplicar(a, b) : FLOAT
    RETORNAR a * b
FIN FUNCIÓN

FUNCIÓN dividir(a, b) : FLOAT
    SI b ≠ 0 ENTONCES
        RETORNAR a / b
    SINO
        ESCRIBIR "Error: División por cero"
        RETORNAR 0
    FIN SI
FIN FUNCIÓN

FUNCIÓN potencia(base, exponente) : FLOAT
    resultado ← 1
    PARA i ← 1 HASTA exponente HACER
        resultado ← resultado * base
    FIN PARA
    RETORNAR resultado
FIN FUNCIÓN
```

#### Paso 2: Función para mostrar el menú
```
PROCEDIMIENTO mostrarMenu()
    ESCRIBIR "=== CALCULADORA MODULAR ==="
    ESCRIBIR "1. Sumar"
    ESCRIBIR "2. Restar"
    ESCRIBIR "3. Multiplicar"
    ESCRIBIR "4. Dividir"
    ESCRIBIR "5. Potencia"
    ESCRIBIR "6. Salir"
    ESCRIBIR ""
FIN PROCEDIMIENTO
```

#### Paso 3: Programa principal
```
INICIO
    opcion ← ""
    
    MIENTRAS opcion ≠ "6" HACER
        mostrarMenu()
        ESCRIBIR "Selecciona una opción:"
        LEER opcion
        
        SI opcion ≠ "6" ENTONCES
            ESCRIBIR "Ingresa el primer número:"
            LEER num1
            ESCRIBIR "Ingresa el segundo número:"
            LEER num2
            
            SI opcion = "1" ENTONCES
                resultado ← sumar(num1, num2)
                ESCRIBIR num1 + " + " + num2 + " = " + resultado
            SINO SI opcion = "2" ENTONCES
                resultado ← restar(num1, num2)
                ESCRIBIR num1 + " - " + num2 + " = " + resultado
            SINO SI opcion = "3" ENTONCES
                resultado ← multiplicar(num1, num2)
                ESCRIBIR num1 + " × " + num2 + " = " + resultado
            SINO SI opcion = "4" ENTONCES
                resultado ← dividir(num1, num2)
                SI resultado ≠ 0 O num2 ≠ 0 ENTONCES
                    ESCRIBIR num1 + " ÷ " + num2 + " = " + resultado
                FIN SI
            SINO SI opcion = "5" ENTONCES
                resultado ← potencia(num1, num2)
                ESCRIBIR num1 + " ^ " + num2 + " = " + resultado
            SINO
                ESCRIBIR "Opción inválida"
            FIN SI
        FIN SI
    FIN MIENTRAS
    
    ESCRIBIR "¡Gracias por usar la calculadora!"
FIN
```

---

## ✅ Ejemplo 2: Fibonacci recursivo optimizado

### Problema
Implementar la secuencia de Fibonacci usando recursión con memoización.

### Solución paso a paso

#### Paso 1: Declarar array de memoización
```
DECLARAR memoria[100] : INTEGER
INICIALIZAR memoria con -1
```

#### Paso 2: Función recursiva con memoización
```
FUNCIÓN fibonacciMemoizado(n) : INTEGER
    SI n <= 1 ENTONCES
        memoria[n] ← n
        RETORNAR n
    FIN SI
    
    SI memoria[n] ≠ -1 ENTONCES
        RETORNAR memoria[n]
    FIN SI
    
    memoria[n] ← fibonacciMemoizado(n-1) + fibonacciMemoizado(n-2)
    RETORNAR memoria[n]
FIN FUNCIÓN
```

#### Paso 3: Programa principal
```
INICIO
    ESCRIBIR "=== FIBONACCI RECURSIVO OPTIMIZADO ==="
    ESCRIBIR "Ingresa la posición en la secuencia:"
    LEER posicion
    
    SI posicion >= 0 Y posicion < 100 ENTONCES
        resultado ← fibonacciMemoizado(posicion)
        ESCRIBIR "Fibonacci(" + posicion + ") = " + resultado
        
        ESCRIBIR "Secuencia completa:"
        PARA i ← 0 HASTA posicion HACER
            ESCRIBIR fibonacciMemoizado(i) + " " SIN_SALTO_LINEA
        FIN PARA
    SINO
        ESCRIBIR "Posición inválida (0-99)"
    FIN SI
FIN
```

---

## ✅ Ejemplo 3: Sistema de gestión de matrices

### Problema
Crear un sistema que permita realizar operaciones básicas con matrices.

### Solución paso a paso

#### Paso 1: Funciones para matrices
```
PROCEDIMIENTO llenarMatriz(matriz, filas, columnas)
    ESCRIBIR "Llenando matriz " + filas + "x" + columnas + ":"
    PARA i ← 0 HASTA filas-1 HACER
        PARA j ← 0 HASTA columnas-1 HACER
            ESCRIBIR "Elemento [" + i + "][" + j + "]:"
            LEER matriz[i][j]
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO mostrarMatriz(matriz, filas, columnas)
    PARA i ← 0 HASTA filas-1 HACER
        PARA j ← 0 HASTA columnas-1 HACER
            ESCRIBIR matriz[i][j] + " " SIN_SALTO_LINEA
        FIN PARA
        ESCRIBIR ""
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO sumarMatrices(matriz1, matriz2, resultado, filas, columnas)
    PARA i ← 0 HASTA filas-1 HACER
        PARA j ← 0 HASTA columnas-1 HACER
            resultado[i][j] ← matriz1[i][j] + matriz2[i][j]
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO multiplicarMatrices(matriz1, matriz2, resultado, filas1, columnas1, columnas2)
    PARA i ← 0 HASTA filas1-1 HACER
        PARA j ← 0 HASTA columnas2-1 HACER
            resultado[i][j] ← 0
            PARA k ← 0 HASTA columnas1-1 HACER
                resultado[i][j] ← resultado[i][j] + matriz1[i][k] * matriz2[k][j]
            FIN PARA
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO
```

#### Paso 2: Programa principal
```
INICIO
    filas ← 3
    columnas ← 3
    
    DECLARAR matrizA[3][3] : INTEGER
    DECLARAR matrizB[3][3] : INTEGER
    DECLARAR matrizC[3][3] : INTEGER
    
    ESCRIBIR "=== SISTEMA DE GESTIÓN DE MATRICES ==="
    
    ESCRIBIR "Llenar matriz A:"
    llenarMatriz(matrizA, filas, columnas)
    
    ESCRIBIR "Llenar matriz B:"
    llenarMatriz(matrizB, filas, columnas)
    
    ESCRIBIR "Matriz A:"
    mostrarMatriz(matrizA, filas, columnas)
    
    ESCRIBIR "Matriz B:"
    mostrarMatriz(matrizB, filas, columnas)
    
    ESCRIBIR "Suma de matrices (A + B):"
    sumarMatrices(matrizA, matrizB, matrizC, filas, columnas)
    mostrarMatriz(matrizC, filas, columnas)
    
    ESCRIBIR "Multiplicación de matrices (A × B):"
    multiplicarMatrices(matrizA, matrizB, matrizC, filas, columnas, columnas)
    mostrarMatriz(matrizC, filas, columnas)
FIN
```

---

## ✅ Ejemplo 4: Implementación de pila con funciones

### Problema
Crear una pila usando funciones para todas las operaciones.

### Solución paso a paso

#### Paso 1: Variables globales de la pila
```
DECLARAR pila[100] : INTEGER
tope ← -1
MAX_TAMAÑO ← 100
```

#### Paso 2: Funciones de la pila
```
FUNCIÓN pilaVacia() : BOOLEAN
    RETORNAR tope = -1
FIN FUNCIÓN

FUNCIÓN pilaLlena() : BOOLEAN
    RETORNAR tope = MAX_TAMAÑO - 1
FIN FUNCIÓN

PROCEDIMIENTO push(valor)
    SI pilaLlena() = FALSO ENTONCES
        tope ← tope + 1
        pila[tope] ← valor
        ESCRIBIR "Elemento " + valor + " agregado a la pila"
    SINO
        ESCRIBIR "Error: Pila llena"
    FIN SI
FIN PROCEDIMIENTO

FUNCIÓN pop() : INTEGER
    SI pilaVacia() = FALSO ENTONCES
        valor ← pila[tope]
        tope ← tope - 1
        RETORNAR valor
    SINO
        ESCRIBIR "Error: Pila vacía"
        RETORNAR -1
    FIN SI
FIN FUNCIÓN

FUNCIÓN top() : INTEGER
    SI pilaVacia() = FALSO ENTONCES
        RETORNAR pila[tope]
    SINO
        ESCRIBIR "Error: Pila vacía"
        RETORNAR -1
    FIN SI
FIN FUNCIÓN

PROCEDIMIENTO mostrarPila()
    SI pilaVacia() = FALSO ENTONCES
        ESCRIBIR "Pila (desde el tope):"
        PARA i ← tope HASTA 0 PASO -1 HACER
            ESCRIBIR pila[i]
        FIN PARA
    SINO
        ESCRIBIR "Pila vacía"
    FIN SI
FIN PROCEDIMIENTO
```

#### Paso 3: Programa principal
```
INICIO
    opcion ← ""
    
    ESCRIBIR "=== SISTEMA DE PILA ==="
    
    MIENTRAS opcion ≠ "5" HACER
        ESCRIBIR ""
        ESCRIBIR "1. Push (agregar)"
        ESCRIBIR "2. Pop (quitar)"
        ESCRIBIR "3. Top (ver tope)"
        ESCRIBIR "4. Mostrar pila"
        ESCRIBIR "5. Salir"
        ESCRIBIR "Selecciona una opción:"
        LEER opcion
        
        SI opcion = "1" ENTONCES
            ESCRIBIR "Ingresa el valor a agregar:"
            LEER valor
            push(valor)
        SINO SI opcion = "2" ENTONCES
            valor ← pop()
            SI valor ≠ -1 ENTONCES
                ESCRIBIR "Elemento quitado: " + valor
            FIN SI
        SINO SI opcion = "3" ENTONCES
            valor ← top()
            SI valor ≠ -1 ENTONCES
                ESCRIBIR "Elemento en el tope: " + valor
            FIN SI
        SINO SI opcion = "4" ENTONCES
            mostrarPila()
        SINO SI opcion = "5" ENTONCES
            ESCRIBIR "¡Hasta luego!"
        SINO
            ESCRIBIR "Opción inválida"
        FIN SI
    FIN MIENTRAS
FIN
```

---

## ✅ Ejemplo 5: QuickSort optimizado con análisis

### Problema
Implementar QuickSort con optimizaciones y análisis de rendimiento.

### Solución paso a paso

#### Paso 1: Función de partición optimizada
```
FUNCIÓN particionarOptimizado(array, inicio, fin) : INTEGER
    // Elegir pivote del medio para mejor rendimiento promedio
    medio ← (inicio + fin) / 2
    intercambiar(array, medio, fin)
    
    pivote ← array[fin]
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
```

#### Paso 2: QuickSort con optimización híbrida
```
PROCEDIMIENTO quickSortOptimizado(array, inicio, fin)
    SI inicio < fin ENTONCES
        // Para arrays pequeños, usar ordenamiento burbuja
        SI fin - inicio < 10 ENTONCES
            ordenamientoBurbuja(array, inicio, fin)
        SINO
            pivote ← particionarOptimizado(array, inicio, fin)
            quickSortOptimizado(array, inicio, pivote-1)
            quickSortOptimizado(array, pivote+1, fin)
        FIN SI
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO ordenamientoBurbuja(array, inicio, fin)
    PARA i ← inicio HASTA fin-1 HACER
        PARA j ← inicio HASTA fin-1-i HACER
            SI array[j] > array[j+1] ENTONCES
                intercambiar(array, j, j+1)
            FIN SI
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO
```

#### Paso 3: Programa con análisis de rendimiento
```
INICIO
    tamaño ← 1000
    DECLARAR array1[tamaño] : INTEGER
    DECLARAR array2[tamaño] : INTEGER
    
    PROCEDIMIENTO llenarArrayAleatorio(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← NUMERO_ALEATORIO(1, 10000)
        FIN PARA
    FIN PROCEDIMIENTO
    
    PROCEDIMIENTO copiarArray(origen, destino, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            destino[i] ← origen[i]
        FIN PARA
    FIN PROCEDIMIENTO
    
    PROCEDIMIENTO medirTiempo(algoritmo, array, tamaño, nombre)
        tiempoInicio ← OBTENER_TIEMPO_MILISEGUNDOS()
        algoritmo(array, 0, tamaño-1)
        tiempoFinal ← OBTENER_TIEMPO_MILISEGUNDOS()
        tiempoTotal ← tiempoFinal - tiempoInicio
        ESCRIBIR nombre + ": " + tiempoTotal + " ms"
    FIN PROCEDIMIENTO
    
    // Generar datos de prueba
    llenarArrayAleatorio(array1, tamaño)
    copiarArray(array1, array2, tamaño)
    
    ESCRIBIR "=== COMPARACIÓN DE ALGORITMOS DE ORDENAMIENTO ==="
    ESCRIBIR "Tamaño del array: " + tamaño
    
    ESCRIBIR "Array generado (primeros 10 elementos):"
    PARA i ← 0 HASTA 9 HACER
        ESCRIBIR array1[i] + " " SIN_SALTO_LINEA
    FIN PARA
    ESCRIBIR ""
    
    // Comparar rendimiento
    ESCRIBIR "Tiempos de ejecución:"
    medirTiempo(quickSortOptimizado, array1, tamaño, "QuickSort Optimizado")
    medirTiempo(quickSort, array2, tamaño, "QuickSort Estándar")
    
    ESCRIBIR ""
    ESCRIBIR "Array ordenado (primeros 10 elementos):"
    PARA i ← 0 HASTA 9 HACER
        ESCRIBIR array1[i] + " " SIN_SALTO_LINEA
    FIN PARA
FIN
```

---

## ✅ Ejemplo 6: Sistema de búsqueda avanzada

### Problema
Crear un sistema que use diferentes algoritmos de búsqueda según el contexto.

### Solución paso a paso

#### Paso 1: Funciones de búsqueda
```
FUNCIÓN busquedaLineal(array, tamaño, elemento) : INTEGER
    PARA i ← 0 HASTA tamaño-1 HACER
        SI array[i] = elemento ENTONCES
            RETORNAR i
        FIN SI
    FIN PARA
    RETORNAR -1
FIN FUNCIÓN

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
    
    RETORNAR -1
FIN FUNCIÓN

FUNCIÓN busquedaInterpolacion(array, tamaño, elemento) : INTEGER
    inicio ← 0
    fin ← tamaño - 1
    
    MIENTRAS inicio <= fin Y elemento >= array[inicio] Y elemento <= array[fin] HACER
        SI array[inicio] = array[fin] ENTONCES
            SI array[inicio] = elemento ENTONCES
                RETORNAR inicio
            SINO
                RETORNAR -1
            FIN SI
        FIN SI
        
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
```

#### Paso 2: Sistema de selección de algoritmo
```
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
    
    tiempoInicio ← OBTENER_TIEMPO_MICROSEGUNDOS()
    
    SI algoritmo = "Lineal" ENTONCES
        posicion ← busquedaLineal(array, tamaño, elemento)
    SINO SI algoritmo = "Binaria" ENTONCES
        posicion ← busquedaBinaria(array, tamaño, elemento)
    SINO
        posicion ← busquedaInterpolacion(array, tamaño, elemento)
    FIN SI
    
    tiempoTotal ← OBTENER_TIEMPO_MICROSEGUNDOS() - tiempoInicio
    
    SI posicion = -1 ENTONCES
        ESCRIBIR "Elemento no encontrado"
    SINO
        ESCRIBIR "Elemento encontrado en posición: " + posicion
    FIN SI
    
    ESCRIBIR "Tiempo de búsqueda: " + tiempoTotal + " microsegundos"
FIN PROCEDIMIENTO
```

#### Paso 3: Programa principal
```
INICIO
    tamaño ← 10000
    DECLARAR numeros[tamaño] : INTEGER
    
    PROCEDIMIENTO llenarArrayOrdenado(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← i * 2  // Números pares ordenados
        FIN PARA
    FIN PROCEDIMIENTO
    
    ESCRIBIR "=== SISTEMA DE BÚSQUEDA INTELIGENTE ==="
    
    llenarArrayOrdenado(numeros, tamaño)
    
    ESCRIBIR "Array generado: números pares del 0 al " + ((tamaño-1)*2)
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    buscarInteligente(numeros, tamaño, numeroBuscado)
    
    ESCRIBIR ""
    ESCRIBIR "Comparación de todos los algoritmos:"
    
    ESCRIBIR "1. Búsqueda lineal:"
    buscarInteligente(numeros, tamaño, numeroBuscado)
    
    ESCRIBIR "2. Búsqueda binaria:"
    buscarInteligente(numeros, tamaño, numeroBuscado)
    
    ESCRIBIR "3. Búsqueda por interpolación:"
    buscarInteligente(numeros, tamaño, numeroBuscado)
FIN
```

---

## 🎯 Consejos para resolver ejercicios del Nivel 3

### 1. **Funciones y procedimientos**
- Divide el problema en funciones específicas
- Usa nombres descriptivos para funciones
- Considera qué debe devolver cada función
- Mantén las funciones pequeñas y enfocadas

### 2. **Recursión**
- Identifica claramente el caso base
- Asegúrate de que el parámetro se reduzca en cada llamada
- Considera usar memoización para optimizar
- Visualiza el árbol de llamadas recursivas

### 3. **Estructuras de datos avanzadas**
- Elige la estructura apropiada según las operaciones necesarias
- Implementa todas las operaciones básicas
- Considera el rendimiento de cada operación
- Usa funciones para encapsular la lógica

### 4. **Algoritmos optimizados**
- Analiza la complejidad antes de implementar
- Considera casos límite y optimizaciones
- Mide el rendimiento real con diferentes tamaños
- Compara diferentes enfoques

### 5. **Análisis de complejidad**
- Identifica el algoritmo dominante en el tiempo total
- Considera tanto tiempo como espacio
- Evalúa el caso promedio y el peor caso
- Elige el algoritmo apropiado según el contexto

---

## ➡️ Siguiente paso

Ahora que has visto estos ejemplos resueltos, es tu turno de practicar con los [ejercicios propuestos](ejercicios-practica.md). ¡No olvides revisar las [soluciones paso a paso](soluciones-ejercicios.md) cuando termines!

**¡Recuerda**: Los conceptos del Nivel 3 son fundamentales para la programación profesional. La práctica constante te ayudará a dominarlos y aplicarlos en cualquier lenguaje de programación. 💪

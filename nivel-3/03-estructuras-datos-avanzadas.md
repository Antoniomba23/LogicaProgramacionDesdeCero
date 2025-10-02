# ⚡ Lección 3: Estructuras de datos avanzadas

## 📖 Concepto

Las **estructuras de datos avanzadas** son formas más complejas de organizar y almacenar información. Van más allá de los arrays simples y nos permiten manejar datos de manera más eficiente según el tipo de operaciones que necesitemos realizar.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué son las matrices y cómo usarlas
- Implementar operaciones con matrices
- Conocer conceptos básicos de listas enlazadas
- Entender pilas y colas (LIFO y FIFO)
- Aplicar estructuras de datos según el problema

## 📊 Matrices (Arrays bidimensionales)

### ¿Qué es una matriz?
Una **matriz** es un array de arrays, es decir, un array bidimensional. Se puede visualizar como una tabla con filas y columnas.

### Visualización:
```
Matriz 3x4:
┌─────┬─────┬─────┬─────┐
│  1  │  2  │  3  │  4  │ ← Fila 0
├─────┼─────┼─────┼─────┤
│  5  │  6  │  7  │  8  │ ← Fila 1
├─────┼─────┼─────┼─────┤
│  9  │ 10  │ 11  │ 12  │ ← Fila 2
└─────┴─────┴─────┴─────┘
  ↑     ↑     ↑     ↑
Col 0  Col 1 Col 2 Col 3
```

### Declaración en pseudocódigo
```
DECLARAR matriz[filas][columnas] : INTEGER
```

### Acceso a elementos
```
elemento ← matriz[fila][columna]
matriz[fila][columna] ← valor
```

## 🎯 Ejemplo básico: Crear y mostrar matriz

### Problema
Crear una matriz 3x3 y mostrar todos sus elementos.

### Pseudocódigo
```
INICIO
    DECLARAR matriz[3][3] : INTEGER
    
    // Llenar la matriz
    matriz[0][0] ← 1
    matriz[0][1] ← 2
    matriz[0][2] ← 3
    matriz[1][0] ← 4
    matriz[1][1] ← 5
    matriz[1][2] ← 6
    matriz[2][0] ← 7
    matriz[2][1] ← 8
    matriz[2][2] ← 9
    
    // Mostrar la matriz
    ESCRIBIR "Matriz 3x3:"
    PARA i ← 0 HASTA 2 HACER
        PARA j ← 0 HASTA 2 HACER
            ESCRIBIR matriz[i][j] + " " SIN_SALTO_LINEA
        FIN PARA
        ESCRIBIR ""  // Salto de línea
    FIN PARA
FIN
```

### Ejemplo de ejecución
```
Matriz 3x3:
1 2 3
4 5 6
7 8 9
```

## 🧮 Ejemplo: Suma de matrices

### Problema
Sumar dos matrices del mismo tamaño elemento por elemento.

### Pseudocódigo
```
PROCEDIMIENTO llenarMatriz(matriz, filas, columnas)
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

INICIO
    filas ← 2
    columnas ← 3
    
    DECLARAR matrizA[2][3] : INTEGER
    DECLARAR matrizB[2][3] : INTEGER
    DECLARAR matrizC[2][3] : INTEGER
    
    ESCRIBIR "Llenar matriz A:"
    llenarMatriz(matrizA, filas, columnas)
    
    ESCRIBIR "Llenar matriz B:"
    llenarMatriz(matrizB, filas, columnas)
    
    sumarMatrices(matrizA, matrizB, matrizC, filas, columnas)
    
    ESCRIBIR "Matriz A:"
    mostrarMatriz(matrizA, filas, columnas)
    
    ESCRIBIR "Matriz B:"
    mostrarMatriz(matrizB, filas, columnas)
    
    ESCRIBIR "Matriz C (A + B):"
    mostrarMatriz(matrizC, filas, columnas)
FIN
```

## 🎯 Ejemplo: Matriz transpuesta

### Problema
Crear la matriz transpuesta de una matriz dada.

**Transpuesta**: Intercambiar filas por columnas.

### Pseudocódigo
```
PROCEDIMIENTO transpuestaMatriz(original, transpuesta, filas, columnas)
    PARA i ← 0 HASTA filas-1 HACER
        PARA j ← 0 HASTA columnas-1 HACER
            transpuesta[j][i] ← original[i][j]
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

INICIO
    DECLARAR matriz[3][4] : INTEGER
    DECLARAR transpuesta[4][3] : INTEGER
    
    // Llenar matriz original
    contador ← 1
    PARA i ← 0 HASTA 2 HACER
        PARA j ← 0 HASTA 3 HACER
            matriz[i][j] ← contador
            contador ← contador + 1
        FIN PARA
    FIN PARA
    
    ESCRIBIR "Matriz original (3x4):"
    mostrarMatriz(matriz, 3, 4)
    
    transpuestaMatriz(matriz, transpuesta, 3, 4)
    
    ESCRIBIR "Matriz transpuesta (4x3):"
    mostrarMatriz(transpuesta, 4, 3)
FIN
```

## 📋 Listas enlazadas (concepto básico)

### ¿Qué es una lista enlazada?
Una **lista enlazada** es una estructura de datos donde cada elemento (nodo) contiene:
- **Datos** (el valor almacenado)
- **Puntero** (referencia al siguiente nodo)

### Visualización:
```
Lista enlazada:
[5] → [10] → [15] → [20] → NULL
 ↑
inicio
```

### Estructura de un nodo (en pseudocódigo)
```
ESTRUCTURA Nodo
    dato : INTEGER
    siguiente : PUNTERO_A_Nodo
FIN ESTRUCTURA
```

## 🎯 Ejemplo: Lista enlazada simple

### Pseudocódigo conceptual
```
PROCEDIMIENTO agregarAlInicio(lista, nuevoValor)
    nuevoNodo ← CREAR_NODO()
    nuevoNodo.dato ← nuevoValor
    nuevoNodo.siguiente ← lista.inicio
    lista.inicio ← nuevoNodo
FIN PROCEDIMIENTO

PROCEDIMIENTO mostrarLista(lista)
    actual ← lista.inicio
    MIENTRAS actual ≠ NULL HACER
        ESCRIBIR actual.dato + " "
        actual ← actual.siguiente
    FIN MIENTRAS
FIN PROCEDIMIENTO

INICIO
    // Crear lista vacía
    lista ← CREAR_LISTA_VACIA()
    
    // Agregar elementos
    agregarAlInicio(lista, 20)
    agregarAlInicio(lista, 15)
    agregarAlInicio(lista, 10)
    agregarAlInicio(lista, 5)
    
    // Mostrar lista
    ESCRIBIR "Lista: "
    mostrarLista(lista)
FIN
```

## 📚 Pilas (LIFO - Last In, First Out)

### ¿Qué es una pila?
Una **pila** es una estructura donde el último elemento que entra es el primero que sale, como una pila de platos.

### Operaciones básicas:
- **PUSH**: Agregar elemento al tope
- **POP**: Quitar elemento del tope
- **TOP**: Ver elemento del tope (sin quitarlo)
- **EMPTY**: Verificar si está vacía

### Visualización:
```
Operaciones:
PUSH(10) → [10]
PUSH(20) → [10, 20]
PUSH(30) → [10, 20, 30]
POP()    → [10, 20] (devuelve 30)
TOP()    → 20 (sin quitar)
```

## 🎯 Ejemplo: Implementación de pila con array

### Pseudocódigo
```
INICIO
    DECLARAR pila[100] : INTEGER
    tope ← -1  // Pila vacía
    
    PROCEDIMIENTO push(valor)
        SI tope < 99 ENTONCES
            tope ← tope + 1
            pila[tope] ← valor
            ESCRIBIR "Elemento " + valor + " agregado"
        SINO
            ESCRIBIR "Pila llena"
        FIN SI
    FIN PROCEDIMIENTO
    
    FUNCIÓN pop() : INTEGER
        SI tope >= 0 ENTONCES
            valor ← pila[tope]
            tope ← tope - 1
            RETORNAR valor
        SINO
            ESCRIBIR "Pila vacía"
            RETORNAR -1
        FIN SI
    FIN FUNCIÓN
    
    FUNCIÓN top() : INTEGER
        SI tope >= 0 ENTONCES
            RETORNAR pila[tope]
        SINO
            ESCRIBIR "Pila vacía"
            RETORNAR -1
        FIN SI
    FIN FUNCIÓN
    
    PROCEDIMIENTO mostrarPila()
        ESCRIBIR "Pila (desde el tope):"
        SI tope >= 0 ENTONCES
            PARA i ← tope HASTA 0 PASO -1 HACER
                ESCRIBIR pila[i]
            FIN PARA
        SINO
            ESCRIBIR "Pila vacía"
        FIN SI
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    ESCRIBIR "=== OPERACIONES CON PILA ==="
    push(10)
    push(20)
    push(30)
    mostrarPila()
    
    ESCRIBIR "Elemento en el tope: " + top()
    
    ESCRIBIR "Elemento quitado: " + pop()
    mostrarPila()
FIN
```

## 📋 Colas (FIFO - First In, First Out)

### ¿Qué es una cola?
Una **cola** es una estructura donde el primer elemento que entra es el primero que sale, como una fila de personas.

### Operaciones básicas:
- **ENQUEUE**: Agregar elemento al final
- **DEQUEUE**: Quitar elemento del frente
- **FRONT**: Ver elemento del frente (sin quitarlo)
- **EMPTY**: Verificar si está vacía

### Visualización:
```
Operaciones:
ENQUEUE(10) → [10]
ENQUEUE(20) → [10, 20]
ENQUEUE(30) → [10, 20, 30]
DEQUEUE()   → [20, 30] (devuelve 10)
FRONT()     → 20 (sin quitar)
```

## 🎯 Ejemplo: Implementación de cola con array

### Pseudocódigo
```
INICIO
    DECLARAR cola[100] : INTEGER
    frente ← 0
    final ← -1
    tamaño ← 0
    
    PROCEDIMIENTO enqueue(valor)
        SI tamaño < 100 ENTONCES
            final ← (final + 1) % 100
            cola[final] ← valor
            tamaño ← tamaño + 1
            ESCRIBIR "Elemento " + valor + " agregado"
        SINO
            ESCRIBIR "Cola llena"
        FIN SI
    FIN PROCEDIMIENTO
    
    FUNCIÓN dequeue() : INTEGER
        SI tamaño > 0 ENTONCES
            valor ← cola[frente]
            frente ← (frente + 1) % 100
            tamaño ← tamaño - 1
            RETORNAR valor
        SINO
            ESCRIBIR "Cola vacía"
            RETORNAR -1
        FIN SI
    FIN FUNCIÓN
    
    FUNCIÓN front() : INTEGER
        SI tamaño > 0 ENTONCES
            RETORNAR cola[frente]
        SINO
            ESCRIBIR "Cola vacía"
            RETORNAR -1
        FIN SI
    FIN FUNCIÓN
    
    PROCEDIMIENTO mostrarCola()
        ESCRIBIR "Cola (desde el frente):"
        SI tamaño > 0 ENTONCES
            i ← frente
            contador ← 0
            MIENTRAS contador < tamaño HACER
                ESCRIBIR cola[i]
                i ← (i + 1) % 100
                contador ← contador + 1
            FIN MIENTRAS
        SINO
            ESCRIBIR "Cola vacía"
        FIN SI
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    ESCRIBIR "=== OPERACIONES CON COLA ==="
    enqueue(10)
    enqueue(20)
    enqueue(30)
    mostrarCola()
    
    ESCRIBIR "Elemento en el frente: " + front()
    
    ESCRIBIR "Elemento quitado: " + dequeue()
    mostrarCola()
FIN
```

## 🌳 Árboles (concepto básico)

### ¿Qué es un árbol?
Un **árbol** es una estructura jerárquica donde cada elemento (nodo) puede tener varios hijos, pero solo un padre.

### Terminología:
- **Raíz**: Nodo superior (sin padre)
- **Hoja**: Nodo sin hijos
- **Altura**: Número de niveles
- **Padre/Hijo**: Relaciones entre nodos

### Visualización:
```
    Árbol binario:
        A
       / \
      B   C
     / \   \
    D   E   F
```

## 🎯 Ejemplo: Árbol binario de búsqueda (concepto)

### Pseudocódigo conceptual
```
ESTRUCTURA NodoArbol
    valor : INTEGER
    izquierdo : PUNTERO_A_NodoArbol
    derecho : PUNTERO_A_NodoArbol
FIN ESTRUCTURA

PROCEDIMIENTO insertar(raiz, valor)
    SI raiz = NULL ENTONCES
        raiz ← CREAR_NODO()
        raiz.valor ← valor
    SINO SI valor < raiz.valor ENTONCES
        insertar(raiz.izquierdo, valor)
    SINO
        insertar(raiz.derecho, valor)
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO recorrerInorden(raiz)
    SI raiz ≠ NULL ENTONCES
        recorrerInorden(raiz.izquierdo)
        ESCRIBIR raiz.valor + " "
        recorrerInorden(raiz.derecho)
    FIN SI
FIN PROCEDIMIENTO
```

## 🔍 Cuándo usar cada estructura

### Matrices:
- ✅ **Datos tabulares** (tablas, imágenes)
- ✅ **Operaciones matemáticas** (álgebra lineal)
- ✅ **Juegos** (tableros, mapas)
- ✅ **Grafos** (representación de conexiones)

### Listas enlazadas:
- ✅ **Tamaño dinámico** (crece/encoge según necesidad)
- ✅ **Inserción/eliminación** frecuente en el medio
- ✅ **No necesitas acceso aleatorio** por índice

### Pilas:
- ✅ **Deshacer operaciones** (Ctrl+Z)
- ✅ **Evaluación de expresiones** (notación polaca)
- ✅ **Recursión** (pila de llamadas)
- ✅ **Navegación** (historial del navegador)

### Colas:
- ✅ **Procesamiento en orden** (impresión, tareas)
- ✅ **Simulaciones** (fila de banco, semáforos)
- ✅ **Búsqueda en anchura** (BFS)
- ✅ **Buffers** (datos en tiempo real)

### Árboles:
- ✅ **Datos jerárquicos** (organigramas, sistemas de archivos)
- ✅ **Búsqueda eficiente** (árboles de búsqueda)
- ✅ **Decisiones** (árboles de decisión)
- ✅ **Compresión** (árboles Huffman)

## 🎯 Actividad práctica

### Ejercicio 1: Multiplicación de matrices
Implementa la multiplicación de dos matrices compatibles.

### Ejercicio 2: Calculadora con pila
Crea una calculadora que evalúe expresiones usando una pila.

### Ejercicio 3: Simulador de cola de banco
Simula una cola de banco con múltiples cajeros.

## 🔍 Consejos para elegir estructuras de datos

### ✅ Considera:
1. **Tipo de operaciones** que necesitas (insertar, buscar, eliminar)
2. **Frecuencia** de cada operación
3. **Orden de los datos** (ordenados, aleatorios)
4. **Tamaño** de los datos
5. **Memoria disponible**

### 📊 Comparación rápida:

| Operación | Array | Lista | Pila | Cola |
|-----------|-------|-------|------|------|
| Acceso por índice | O(1) | O(n) | - | - |
| Búsqueda | O(n) | O(n) | O(n) | O(n) |
| Inserción al inicio | O(n) | O(1) | O(1) | - |
| Inserción al final | O(1) | O(n) | - | O(1) |
| Eliminación al inicio | O(n) | O(1) | - | O(1) |
| Eliminación al final | O(1) | O(n) | O(1) | - |

## 📝 Ejemplo de programa completo

```
INICIO
    // Sistema de gestión de tareas usando cola
    DECLARAR colaTareas[50] : STRING
    frente ← 0
    final ← -1
    cantidadTareas ← 0
    
    PROCEDIMIENTO agregarTarea(tarea)
        SI cantidadTareas < 50 ENTONCES
            final ← (final + 1) % 50
            colaTareas[final] ← tarea
            cantidadTareas ← cantidadTareas + 1
            ESCRIBIR "Tarea agregada: " + tarea
        SINO
            ESCRIBIR "Cola de tareas llena"
        FIN SI
    FIN PROCEDIMIENTO
    
    FUNCIÓN procesarTarea() : STRING
        SI cantidadTareas > 0 ENTONCES
            tarea ← colaTareas[frente]
            frente ← (frente + 1) % 50
            cantidadTareas ← cantidadTareas - 1
            RETORNAR tarea
        SINO
            RETORNAR ""
        FIN SI
    FIN FUNCIÓN
    
    PROCEDIMIENTO mostrarTareasPendientes()
        ESCRIBIR "Tareas pendientes: " + cantidadTareas
        SI cantidadTareas > 0 ENTONCES
            i ← frente
            contador ← 0
            MIENTRAS contador < cantidadTareas HACER
                ESCRIBIR (contador+1) + ". " + colaTareas[i]
                i ← (i + 1) % 50
                contador ← contador + 1
            FIN MIENTRAS
        FIN SI
    FIN PROCEDIMIENTO
    
    // Ejemplo de uso
    ESCRIBIR "=== SISTEMA DE GESTIÓN DE TAREAS ==="
    agregarTarea("Revisar emails")
    agregarTarea("Completar informe")
    agregarTarea("Reunión con cliente")
    
    mostrarTareasPendientes()
    
    ESCRIBIR "Procesando tarea: " + procesarTarea()
    mostrarTareasPendientes()
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](04-ordenamiento-avanzado.md) aprenderemos sobre **algoritmos de ordenamiento avanzados** como Quicksort y Merge Sort.

---

📝 **Resumen**: Las estructuras de datos avanzadas nos permiten organizar información de manera más eficiente. Las matrices son ideales para datos tabulares, las pilas para LIFO, las colas para FIFO, y los árboles para datos jerárquicos. Elegir la estructura correcta es clave para un programa eficiente.

# ⚡ Lección 2: Recursión básica

## 📖 Concepto

La **recursión** es una técnica donde una **función se llama a sí misma** para resolver un problema. Es como una muñeca rusa: dentro de cada muñeca hay otra muñeca más pequeña, y así sucesivamente.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué es la recursión y cuándo usarla
- Identificar casos base y casos recursivos
- Implementar funciones recursivas básicas
- Evitar recursión infinita
- Visualizar el funcionamiento de la recursión

## 🔄 ¿Qué es la recursión?

### Concepto básico
Una función es **recursiva** cuando:
1. **Se llama a sí misma** con parámetros diferentes
2. Tiene un **caso base** que detiene la recursión
3. Tiene un **caso recursivo** que reduce el problema

### Estructura básica
```
FUNCIÓN funcionRecursiva(parametro) : tipo
    SI condicion_base ENTONCES
        RETORNAR valor_base
    SINO
        RETORNAR funcionRecursiva(parametro_modificado)
    FIN SI
FIN FUNCIÓN
```

## 🎯 Ejemplo básico: Factorial recursivo

### Problema
Calcular el factorial de un número usando recursión.

**Recordatorio**: n! = n × (n-1) × (n-2) × ... × 1

### Pseudocódigo
```
FUNCIÓN factorial(n) : INTEGER
    SI n <= 1 ENTONCES
        RETORNAR 1  // Caso base
    SINO
        RETORNAR n * factorial(n-1)  // Caso recursivo
    FIN SI
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa un número para calcular su factorial:"
    LEER numero
    resultado ← factorial(numero)
    ESCRIBIR numero + "! = " + resultado
FIN
```

### Visualización del proceso
```
factorial(5)
├── 5 * factorial(4)
    ├── 4 * factorial(3)
        ├── 3 * factorial(2)
            ├── 2 * factorial(1)
                └── 1 (caso base)
            └── 2 * 1 = 2
        └── 3 * 2 = 6
    └── 4 * 6 = 24
└── 5 * 24 = 120
```

### Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │n ← 5│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿n <= 1?   │
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼─────────────┐
   │RETORNAR│  │RETORNAR       │
   │1      │  │n * factorial( │
   └───┬──┘  │n-1)            │
       │     └──┬──────────────┘
       │        │
       └──┬─────┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

## 🎯 Ejemplo: Secuencia Fibonacci recursiva

### Problema
Calcular el n-ésimo número de Fibonacci usando recursión.

**Secuencia**: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34...

### Pseudocódigo
```
FUNCIÓN fibonacci(n) : INTEGER
    SI n <= 1 ENTONCES
        RETORNAR n  // Caso base: fibonacci(0)=0, fibonacci(1)=1
    SINO
        RETORNAR fibonacci(n-1) + fibonacci(n-2)  // Caso recursivo
    FIN SI
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa la posición en la secuencia Fibonacci:"
    LEER posicion
    resultado ← fibonacci(posicion)
    ESCRIBIR "El número en la posición " + posicion + " es: " + resultado
FIN
```

### Visualización del proceso (fibonacci(5))
```
fibonacci(5)
├── fibonacci(4) + fibonacci(3)
    ├── fibonacci(3) + fibonacci(2)
        ├── fibonacci(2) + fibonacci(1)
            ├── fibonacci(1) + fibonacci(0)
                ├── 1 + 0 = 1
            └── 1 + 1 = 2
        └── 2 + 1 = 3
    └── 3 + 2 = 5
└── 5 + 3 = 8
```

## 🧮 Ejemplo: Suma recursiva de array

### Problema
Calcular la suma de todos los elementos de un array usando recursión.

### Pseudocódigo
```
FUNCIÓN sumaRecursiva(array, indice, tamaño) : INTEGER
    SI indice >= tamaño ENTONCES
        RETORNAR 0  // Caso base: fin del array
    SINO
        RETORNAR array[indice] + sumaRecursiva(array, indice+1, tamaño)
    FIN SI
FIN FUNCIÓN

INICIO
    DECLARAR numeros[5] : INTEGER
    numeros[0] ← 10
    numeros[1] ← 25
    numeros[2] ← 7
    numeros[3] ← 42
    numeros[4] ← 15
    
    suma ← sumaRecursiva(numeros, 0, 5)
    ESCRIBIR "La suma de todos los números es: " + suma
FIN
```

### Visualización del proceso
```
sumaRecursiva([10,25,7,42,15], 0, 5)
├── 10 + sumaRecursiva([10,25,7,42,15], 1, 5)
    ├── 25 + sumaRecursiva([10,25,7,42,15], 2, 5)
        ├── 7 + sumaRecursiva([10,25,7,42,15], 3, 5)
            ├── 42 + sumaRecursiva([10,25,7,42,15], 4, 5)
                ├── 15 + sumaRecursiva([10,25,7,42,15], 5, 5)
                    └── 0 (caso base)
                └── 15 + 0 = 15
            └── 42 + 15 = 57
        └── 7 + 57 = 64
    └── 25 + 64 = 89
└── 10 + 89 = 99
```

## 🎯 Ejemplo: Búsqueda recursiva en array

### Problema
Buscar un elemento en un array usando recursión.

### Pseudocódigo
```
FUNCIÓN buscarRecursivo(array, indice, tamaño, elemento) : INTEGER
    SI indice >= tamaño ENTONCES
        RETORNAR -1  // Caso base: no encontrado
    SINO SI array[indice] = elemento ENTONCES
        RETORNAR indice  // Caso base: encontrado
    SINO
        RETORNAR buscarRecursivo(array, indice+1, tamaño, elemento)
    FIN SI
FIN FUNCIÓN

INICIO
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 45
    numeros[1] ← 12
    numeros[2] ← 78
    numeros[3] ← 23
    numeros[4] ← 56
    numeros[5] ← 89
    
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    posicion ← buscarRecursivo(numeros, 0, 6, numeroBuscado)
    
    SI posicion = -1 ENTONCES
        ESCRIBIR "Número no encontrado"
    SINO
        ESCRIBIR "Número encontrado en la posición: " + posicion
    FIN SI
FIN
```

## 🔄 Ejemplo: Potencia recursiva

### Problema
Calcular una potencia usando recursión.

### Pseudocódigo
```
FUNCIÓN potenciaRecursiva(base, exponente) : FLOAT
    SI exponente = 0 ENTONCES
        RETORNAR 1  // Caso base: cualquier número elevado a 0 es 1
    SINO
        RETORNAR base * potenciaRecursiva(base, exponente-1)
    FIN SI
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa la base:"
    LEER base
    ESCRIBIR "Ingresa el exponente:"
    LEER exponente
    
    resultado ← potenciaRecursiva(base, exponente)
    ESCRIBIR base + " elevado a " + exponente + " = " + resultado
FIN
```

## ⚠️ Recursión infinita: ¡Cuidado!

### ¿Qué es la recursión infinita?
Cuando una función se llama a sí misma **sin parar**, sin llegar nunca al caso base.

### Ejemplos de recursión infinita:

#### ❌ Sin caso base
```
FUNCIÓN malaRecursion(n) : INTEGER
    RETORNAR n + malaRecursion(n-1)  // ¡Nunca para!
FIN FUNCIÓN
```

#### ❌ Caso base incorrecto
```
FUNCIÓN factorialIncorrecto(n) : INTEGER
    SI n = 0 ENTONCES
        RETORNAR 1
    SINO
        RETORNAR n * factorialIncorrecto(n)  // ¡n no cambia!
    FIN SI
FIN FUNCIÓN
```

### ✅ Cómo evitar recursión infinita:
1. **Siempre define un caso base** claro
2. **Asegúrate de que el parámetro cambie** en cada llamada
3. **Verifica que el parámetro se acerque** al caso base
4. **Prueba con valores pequeños** primero

## 🔍 Recursión vs Iteración

### Comparación: Factorial

#### Versión iterativa (con bucle)
```
FUNCIÓN factorialIterativo(n) : INTEGER
    resultado ← 1
    PARA i ← 1 HASTA n HACER
        resultado ← resultado * i
    FIN PARA
    RETORNAR resultado
FIN FUNCIÓN
```

#### Versión recursiva
```
FUNCIÓN factorialRecursivo(n) : INTEGER
    SI n <= 1 ENTONCES
        RETORNAR 1
    SINO
        RETORNAR n * factorialRecursivo(n-1)
    FIN SI
FIN FUNCIÓN
```

### Ventajas y desventajas

#### Recursión:
- ✅ **Más elegante** para problemas naturales
- ✅ **Más fácil de entender** para ciertos problemas
- ❌ **Menos eficiente** (usa más memoria)
- ❌ **Puede causar overflow** de pila

#### Iteración:
- ✅ **Más eficiente** (menos memoria)
- ✅ **No hay riesgo** de overflow
- ❌ **Puede ser menos intuitiva** para ciertos problemas
- ❌ **Más código** para problemas complejos

## 🎯 Ejemplo avanzado: Torres de Hanoi

### Problema
Resolver el problema de las Torres de Hanoi usando recursión.

**Reglas**:
- Solo puedes mover un disco a la vez
- Solo puedes mover el disco superior
- No puedes colocar un disco grande sobre uno pequeño

### Pseudocódigo
```
PROCEDIMIENTO hanoi(discos, origen, destino, auxiliar)
    SI discos = 1 ENTONCES
        ESCRIBIR "Mover disco de " + origen + " a " + destino
    SINO
        hanoi(discos-1, origen, auxiliar, destino)
        ESCRIBIR "Mover disco de " + origen + " a " + destino
        hanoi(discos-1, auxiliar, destino, origen)
    FIN SI
FIN PROCEDIMIENTO

INICIO
    ESCRIBIR "Ingresa el número de discos:"
    LEER numeroDiscos
    ESCRIBIR "Secuencia de movimientos:"
    hanoi(numeroDiscos, "A", "C", "B")
FIN
```

### Ejemplo de ejecución (3 discos)
```
Mover disco de A a C
Mover disco de A a B
Mover disco de C a B
Mover disco de A a C
Mover disco de B a A
Mover disco de B a C
Mover disco de A a C
```

## 🎯 Actividad práctica

### Ejercicio 1: Suma de dígitos recursiva
Crea una función recursiva que sume todos los dígitos de un número.

### Ejercicio 2: Verificar palíndromo recursivo
Haz una función recursiva que determine si una palabra es palíndromo.

### Ejercicio 3: Máximo común divisor recursivo
Implementa el algoritmo de Euclides de forma recursiva.

## 🔍 Consejos para usar recursión

### ✅ Cuándo usar recursión:
1. **Problemas naturales recursivos** (factorial, Fibonacci)
2. **Estructuras de datos recursivas** (árboles, listas)
3. **Algoritmos de divide y vencerás**
4. **Cuando la recursión es más clara** que la iteración

### ❌ Cuándo NO usar recursión:
1. **Problemas simples** que se resuelven fácilmente con bucles
2. **Cuando la recursión es muy profunda** (riesgo de overflow)
3. **Cuando la eficiencia es crítica**
4. **Cuando la recursión no es natural** para el problema

### 📝 Mejores prácticas:
1. **Siempre identifica el caso base** primero
2. **Verifica que el parámetro se reduzca** en cada llamada
3. **Prueba con casos pequeños** antes de casos grandes
4. **Considera la versión iterativa** si hay problemas de rendimiento

## 📝 Ejemplo de programa completo

```
FUNCIÓN esPrimoRecursivo(numero, divisor) : BOOLEAN
    SI divisor * divisor > numero ENTONCES
        RETORNAR VERDADERO  // Caso base: es primo
    SINO SI numero % divisor = 0 ENTONCES
        RETORNAR FALSO  // Caso base: no es primo
    SINO
        RETORNAR esPrimoRecursivo(numero, divisor+1)  // Caso recursivo
    FIN SI
FIN FUNCIÓN

PROCEDIMIENTO mostrarPrimosRecursivo(actual, limite)
    SI actual <= limite ENTONCES
        SI esPrimoRecursivo(actual, 2) ENTONCES
            ESCRIBIR actual
        FIN SI
        mostrarPrimosRecursivo(actual+1, limite)
    FIN SI
FIN PROCEDIMIENTO

FUNCIÓN contarPrimosRecursivo(actual, limite) : INTEGER
    SI actual > limite ENTONCES
        RETORNAR 0  // Caso base
    SINO SI esPrimoRecursivo(actual, 2) ENTONCES
        RETORNAR 1 + contarPrimosRecursivo(actual+1, limite)
    SINO
        RETORNAR contarPrimosRecursivo(actual+1, limite)
    FIN SI
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa el límite para buscar números primos:"
    LEER limite
    
    ESCRIBIR "Números primos encontrados:"
    mostrarPrimosRecursivo(2, limite)
    
    cantidad ← contarPrimosRecursivo(2, limite)
    ESCRIBIR "Total: " + cantidad + " números primos"
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](03-estructuras-datos-avanzadas.md) aprenderemos sobre **estructuras de datos avanzadas** como matrices, listas enlazadas, pilas y colas.

---

📝 **Resumen**: La recursión es una técnica poderosa donde las funciones se llaman a sí mismas. Requiere un caso base para detener la recursión y un caso recursivo que reduzca el problema. Es elegante pero puede ser menos eficiente que la iteración.

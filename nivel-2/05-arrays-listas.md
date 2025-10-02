# 🚀 Lección 5: Arrays y listas básicas

## 📖 Concepto

Los **arrays** (o arreglos) son estructuras de datos que nos permiten **almacenar múltiples valores** del mismo tipo en una sola variable. Es como tener una caja con compartimentos numerados donde cada compartimento puede guardar un valor.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué son los arrays y para qué sirven
- Declarar y usar arrays en pseudocódigo
- Acceder a elementos usando índices
- Recorrer arrays con bucles
- Realizar operaciones básicas con arrays

## 📊 Conceptos básicos de arrays

### ¿Qué es un array?
- **Estructura de datos** que almacena múltiples valores
- **Mismo tipo** de datos (todos enteros, o todos texto, etc.)
- **Posiciones numeradas** (índices) empezando desde 0 o 1
- **Tamaño fijo** (en la mayoría de lenguajes)

### Ejemplo visual:
```
Array de 5 números:
┌─────┬─────┬─────┬─────┬─────┐
│  10 │  25 │  7  │  42 │  15 │
└─────┴─────┴─────┴─────┴─────┘
   0     1     2     3     4
```

## 🔧 Declaración y uso de arrays

### Declarar un array en pseudocódigo
```
DECLARAR numeros[5] : INTEGER
```

### Asignar valores
```
numeros[0] ← 10
numeros[1] ← 25
numeros[2] ← 7
numeros[3] ← 42
numeros[4] ← 15
```

### Leer un valor
```
valor ← numeros[2]  // Obtiene el valor 7
```

## 🎯 Ejemplo básico: Array de calificaciones

### Problema
Almacenar las calificaciones de 5 estudiantes y mostrar el promedio.

### Pseudocódigo
```
INICIO
    // Declarar array de calificaciones
    DECLARAR calificaciones[5] : FLOAT
    
    // Asignar valores
    calificaciones[0] ← 8.5
    calificaciones[1] ← 7.2
    calificaciones[2] ← 9.1
    calificaciones[3] ← 6.8
    calificaciones[4] ← 8.9
    
    // Calcular promedio
    suma ← 0
    PARA i ← 0 HASTA 4 HACER
        suma ← suma + calificaciones[i]
        ESCRIBIR "Estudiante " + (i+1) + ": " + calificaciones[i]
    FIN PARA
    
    promedio ← suma / 5
    ESCRIBIR "Promedio de la clase: " + promedio
FIN
```

### Ejemplo de ejecución
```
Estudiante 1: 8.5
Estudiante 2: 7.2
Estudiante 3: 9.1
Estudiante 4: 6.8
Estudiante 5: 8.9
Promedio de la clase: 8.1
```

## 🔄 Recorrer arrays con bucles

### Recorrido completo (lectura)
```
PARA i ← 0 HASTA TAMAÑO_ARRAY-1 HACER
    ESCRIBIR "Elemento " + i + ": " + array[i]
FIN PARA
```

### Recorrido con asignación
```
PARA i ← 0 HASTA TAMAÑO_ARRAY-1 HACER
    ESCRIBIR "Ingresa el valor para la posición " + i + ":"
    LEER array[i]
FIN PARA
```

## 🧮 Ejemplo: Buscar el número mayor

### Problema
Encontrar el número más grande en un array de números.

### Pseudocódigo
```
INICIO
    // Array con números
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 45
    numeros[1] ← 12
    numeros[2] ← 78
    numeros[3] ← 23
    numeros[4] ← 56
    numeros[5] ← 89
    
    // Buscar el mayor
    mayor ← numeros[0]  // Asumir que el primero es el mayor
    posicionMayor ← 0
    
    PARA i ← 1 HASTA 5 HACER
        SI numeros[i] > mayor ENTONCES
            mayor ← numeros[i]
            posicionMayor ← i
        FIN SI
    FIN PARA
    
    ESCRIBIR "El número mayor es: " + mayor
    ESCRIBIR "Se encuentra en la posición: " + posicionMayor
FIN
```

### Diagrama de flujo del algoritmo de búsqueda
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │mayor│
    │← array[0]│
    └──┬──┘
       │
    ┌──▼──┐
    │i ← 1│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿i < tamaño?│
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
    ┌──▼─────────┐  ┌──▼──┐
    │¿array[i] > │  │FIN  │
    │mayor?      │  │     │
    └──┬─────┬───┘  └──┬──┘
       │SÍ   │NO        │
    ┌──▼──┐  └──┬──┐    │
    │mayor│     │  │    │
    │← array[i]│  │    │
    └──┬──┘     │  │    │
       │        │  │    │
    ┌──▼──┐     │  │    │
    │i ← i+1│     │  │    │
    └──┬──┘     │  │    │
       │        │  │    │
       └──┬─────┼──┘    │
          │     │       │
          └──┬──┘       │
             │          │
             └──┬───────┘
                │
             ┌──▼──┐
             │ FIN │
             └─────┘
```

## 🎯 Ejemplo: Contar números pares

### Problema
Contar cuántos números pares hay en un array.

### Pseudocódigo
```
INICIO
    // Array de números
    DECLARAR numeros[7] : INTEGER
    numeros[0] ← 12
    numeros[1] ← 7
    numeros[2] ← 24
    numeros[3] ← 15
    numeros[4] ← 8
    numeros[5] ← 33
    numeros[6] ← 16
    
    // Contar pares
    contadorPares ← 0
    
    ESCRIBIR "Números en el array:"
    PARA i ← 0 HASTA 6 HACER
        ESCRIBIR numeros[i]
        SI numeros[i] % 2 = 0 ENTONCES
            contadorPares ← contadorPares + 1
        FIN SI
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Total de números pares: " + contadorPares
FIN
```

## 🔍 Ejemplo: Búsqueda de un elemento

### Problema
Buscar si un número específico existe en el array.

### Pseudocódigo
```
INICIO
    // Array de números
    DECLARAR numeros[5] : INTEGER
    numeros[0] ← 10
    numeros[1] ← 25
    numeros[2] ← 7
    numeros[3] ← 42
    numeros[4] ← 15
    
    // Buscar número
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    encontrado ← FALSO
    posicion ← -1
    
    PARA i ← 0 HASTA 4 HACER
        SI numeros[i] = numeroBuscado ENTONCES
            encontrado ← VERDADERO
            posicion ← i
            // Salir del bucle (en pseudocódigo no hay break, pero podemos usar una variable)
        FIN SI
    FIN PARA
    
    SI encontrado = VERDADERO ENTONCES
        ESCRIBIR "El número " + numeroBuscado + " fue encontrado en la posición " + posicion
    SINO
        ESCRIBIR "El número " + numeroBuscado + " no fue encontrado"
    FIN SI
FIN
```

## 🎯 Ejemplo: Array de strings

### Problema
Crear un array de nombres y mostrar todos los nombres que empiecen con 'A'.

### Pseudocódigo
```
INICIO
    // Array de nombres
    DECLARAR nombres[6] : STRING
    nombres[0] ← "Ana"
    nombres[1] ← "Carlos"
    nombres[2] ← "Antonio"
    nombres[3] ← "María"
    nombres[4] ← "Alejandro"
    nombres[5] ← "Laura"
    
    ESCRIBIR "Nombres que empiezan con 'A':"
    ESCRIBIR "=============================="
    
    PARA i ← 0 HASTA 5 HACER
        // Obtener el primer carácter (simplificado)
        primerCaracter ← OBTENER_CARACTER(nombres[i], 0)
        SI primerCaracter = "A" ENTONCES
            ESCRIBIR "- " + nombres[i]
        FIN SI
    FIN PARA
FIN
```

## 🔄 Ejemplo: Suma de arrays

### Problema
Sumar dos arrays elemento por elemento.

### Pseudocódigo
```
INICIO
    // Arrays originales
    DECLARAR array1[4] : INTEGER
    DECLARAR array2[4] : INTEGER
    DECLARAR suma[4] : INTEGER
    
    // Llenar array1
    array1[0] ← 5
    array1[1] ← 12
    array1[2] ← 8
    array1[3] ← 20
    
    // Llenar array2
    array2[0] ← 3
    array2[1] ← 7
    array2[2] ← 15
    array2[3] ← 4
    
    // Sumar arrays
    ESCRIBIR "Sumando arrays:"
    ESCRIBIR "Array1 + Array2 = Resultado"
    ESCRIBIR "=========================="
    
    PARA i ← 0 HASTA 3 HACER
        suma[i] ← array1[i] + array2[i]
        ESCRIBIR array1[i] + " + " + array2[i] + " = " + suma[i]
    FIN PARA
FIN
```

### Ejemplo de ejecución
```
Sumando arrays:
Array1 + Array2 = Resultado
==========================
5 + 3 = 8
12 + 7 = 19
8 + 15 = 23
20 + 4 = 24
```

## ⚠️ Errores comunes con arrays

### 1. Índice fuera de rango
```
❌ INCORRECTO:
DECLARAR numeros[5] : INTEGER
numeros[5] ← 10  // ¡Error! El índice máximo es 4

✅ CORRECTO:
DECLARAR numeros[5] : INTEGER
numeros[4] ← 10  // Índice válido
```

### 2. No inicializar el array
```
❌ INCORRECTO:
DECLARAR numeros[5] : INTEGER
ESCRIBIR numeros[0]  // Valor indefinido

✅ CORRECTO:
DECLARAR numeros[5] : INTEGER
numeros[0] ← 0  // Inicializar primero
ESCRIBIR numeros[0]
```

### 3. Confundir índice con valor
```
❌ INCORRECTO:
PARA i ← 0 HASTA 4 HACER
    ESCRIBIR numeros[i]  // Si i=2, muestra numeros[2]
FIN PARA

✅ CORRECTO:
PARA i ← 0 HASTA 4 HACER
    ESCRIBIR "Posición " + i + ": " + numeros[i]
FIN PARA
```

## 🎯 Actividad práctica

### Ejercicio 1: Promedio de temperaturas
Crea un programa que almacene las temperaturas de una semana y calcule el promedio.

### Ejercicio 2: Buscar el número menor
Encuentra el número más pequeño en un array de 8 números.

### Ejercicio 3: Array de productos
Crea un array con precios de productos y encuentra cuál es el más caro y el más barato.

## 🔍 Operaciones básicas con arrays

### ✅ Operaciones comunes:
1. **Leer elementos** - `valor ← array[indice]`
2. **Escribir elementos** - `array[indice] ← valor`
3. **Recorrer array** - Usar bucles PARA
4. **Buscar elementos** - Comparar con cada elemento
5. **Contar elementos** - Usar contadores en bucles

### 📊 Ejemplo: Estadísticas de array
```
INICIO
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 15
    numeros[1] ← 8
    numeros[2] ← 23
    numeros[3] ← 8
    numeros[4] ← 15
    numeros[5] ← 30
    
    // Calcular estadísticas
    suma ← 0
    mayor ← numeros[0]
    menor ← numeros[0]
    
    PARA i ← 0 HASTA 5 HACER
        suma ← suma + numeros[i]
        SI numeros[i] > mayor ENTONCES
            mayor ← numeros[i]
        FIN SI
        SI numeros[i] < menor ENTONCES
            menor ← numeros[i]
        FIN SI
    FIN PARA
    
    promedio ← suma / 6
    
    ESCRIBIR "Estadísticas del array:"
    ESCRIBIR "Suma: " + suma
    ESCRIBIR "Promedio: " + promedio
    ESCRIBIR "Mayor: " + mayor
    ESCRIBIR "Menor: " + menor
FIN
```

## 📝 Ejemplo de programa completo

```
INICIO
    // Variables
    DECLARAR calificaciones[10] : FLOAT
    totalEstudiantes ← 10
    suma ← 0
    aprobados ← 0
    reprobados ← 0
    
    ESCRIBIR "=== SISTEMA DE CALIFICACIONES ==="
    ESCRIBIR ""
    
    // Ingresar calificaciones
    ESCRIBIR "Ingresa las calificaciones de " + totalEstudiantes + " estudiantes:"
    PARA i ← 0 HASTA totalEstudiantes-1 HACER
        ESCRIBIR "Calificación del estudiante " + (i+1) + ":"
        LEER calificaciones[i]
    FIN PARA
    
    // Calcular estadísticas
    PARA i ← 0 HASTA totalEstudiantes-1 HACER
        suma ← suma + calificaciones[i]
        SI calificaciones[i] >= 7 ENTONCES
            aprobados ← aprobados + 1
        SINO
            reprobados ← reprobados + 1
        FIN SI
    FIN PARA
    
    promedio ← suma / totalEstudiantes
    
    // Mostrar resultados
    ESCRIBIR ""
    ESCRIBIR "=== REPORTE DE CALIFICACIONES ==="
    ESCRIBIR "Calificaciones ingresadas:"
    PARA i ← 0 HASTA totalEstudiantes-1 HACER
        estado ← ""
        SI calificaciones[i] >= 7 ENTONCES
            estado ← "✅ Aprobado"
        SINO
            estado ← "❌ Reprobado"
        FIN SI
        ESCRIBIR "Estudiante " + (i+1) + ": " + calificaciones[i] + " " + estado
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "=== ESTADÍSTICAS ==="
    ESCRIBIR "Promedio general: " + promedio
    ESCRIBIR "Estudiantes aprobados: " + aprobados
    ESCRIBIR "Estudiantes reprobados: " + reprobados
    ESCRIBIR "Porcentaje de aprobación: " + (aprobados * 100 / totalEstudiantes) + "%"
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](06-busqueda-ordenamiento.md) aprenderemos sobre **algoritmos de búsqueda y ordenamiento**, que nos permiten encontrar elementos y organizar arrays de manera eficiente.

---

📝 **Resumen**: Los arrays permiten almacenar múltiples valores del mismo tipo en posiciones numeradas. Son fundamentales para manejar listas de datos y realizar operaciones en conjunto. Es importante manejar correctamente los índices y usar bucles para recorrer los elementos.


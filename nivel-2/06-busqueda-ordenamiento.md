# 🚀 Lección 6: Algoritmos de búsqueda y ordenamiento

## 📖 Concepto

Los **algoritmos de búsqueda y ordenamiento** son técnicas fundamentales para **encontrar elementos** en arrays y **organizar datos** de manera eficiente. Son la base de muchos programas informáticos.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Implementar búsqueda lineal en arrays
- Aplicar el algoritmo de ordenamiento burbuja
- Entender la diferencia entre diferentes algoritmos
- Optimizar la búsqueda con arrays ordenados
- Elegir el algoritmo apropiado según el problema

## 🔍 Búsqueda lineal (Linear Search)

### ¿Qué es?
Recorrer el array **elemento por elemento** hasta encontrar lo que buscamos.

### Ventajas:
- ✅ **Simple de entender** e implementar
- ✅ **Funciona con arrays desordenados**
- ✅ **No requiere preparación** de datos

### Desventajas:
- ❌ **Lento** para arrays grandes
- ❌ **O(n)** - puede revisar todos los elementos

## 🎯 Ejemplo: Búsqueda lineal

### Problema
Buscar si un número existe en un array y en qué posición.

### Pseudocódigo
```
INICIO
    // Array de números
    DECLARAR numeros[8] : INTEGER
    numeros[0] ← 45
    numeros[1] ← 12
    numeros[2] ← 78
    numeros[3] ← 23
    numeros[4] ← 56
    numeros[5] ← 89
    numeros[6] ← 34
    numeros[7] ← 67
    
    // Buscar número
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    encontrado ← FALSO
    posicion ← -1
    
    // Búsqueda lineal
    PARA i ← 0 HASTA 7 HACER
        SI numeros[i] = numeroBuscado ENTONCES
            encontrado ← VERDADERO
            posicion ← i
            // En pseudocódigo no tenemos break, pero podemos usar una variable
        FIN SI
    FIN PARA
    
    // Mostrar resultado
    SI encontrado = VERDADERO ENTONCES
        ESCRIBIR "El número " + numeroBuscado + " fue encontrado en la posición " + posicion
    SINO
        ESCRIBIR "El número " + numeroBuscado + " no fue encontrado"
    FIN SI
FIN
```

### Diagrama de flujo de búsqueda lineal
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │i ← 0│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿i < tamaño?│
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
    ┌──▼─────────┐  ┌──▼──┐
    │¿array[i] = │  │No   │
    │buscado?    │  │encontrado│
    └──┬─────┬───┘  └──┬──┘
       │SÍ   │NO        │
    ┌──▼──┐  └──┬──┐    │
    │Encontrado│  │  │    │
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

## 🔍 Búsqueda lineal mejorada (con todas las ocurrencias)

### Problema
Encontrar todas las posiciones donde aparece un número en el array.

### Pseudocódigo
```
INICIO
    DECLARAR numeros[10] : INTEGER
    numeros[0] ← 5
    numeros[1] ← 12
    numeros[2] ← 5
    numeros[3] ← 23
    numeros[4] ← 5
    numeros[5] ← 45
    numeros[6] ← 5
    numeros[7] ← 67
    numeros[8] ← 5
    numeros[9] ← 89
    
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    encontrado ← FALSO
    ESCRIBIR "El número " + numeroBuscado + " aparece en las posiciones:"
    
    PARA i ← 0 HASTA 9 HACER
        SI numeros[i] = numeroBuscado ENTONCES
            encontrado ← VERDADERO
            ESCRIBIR "- Posición " + i
        FIN SI
    FIN PARA
    
    SI encontrado = FALSO ENTONCES
        ESCRIBIR "El número no fue encontrado"
    FIN SI
FIN
```

## 🔄 Ordenamiento burbuja (Bubble Sort)

### ¿Qué es?
Comparar elementos **adyacentes** y intercambiarlos si están en el orden incorrecto, repitiendo hasta que todo esté ordenado.

### ¿Cómo funciona?
1. **Compara** el primer elemento con el segundo
2. **Si están mal ordenados**, los intercambia
3. **Continúa** con el siguiente par
4. **Repite** todo el proceso hasta que no haya intercambios

### Ventajas:
- ✅ **Simple de entender** e implementar
- ✅ **Estable** (no cambia el orden de elementos iguales)
- ✅ **In-place** (no necesita espacio adicional)

### Desventajas:
- ❌ **Muy lento** para arrays grandes
- ❌ **O(n²)** - tiempo cuadrático

## 🎯 Ejemplo: Ordenamiento burbuja

### Problema
Ordenar un array de números de menor a mayor.

### Pseudocódigo
```
INICIO
    // Array a ordenar
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 64
    numeros[1] ← 34
    numeros[2] ← 25
    numeros[3] ← 12
    numeros[4] ← 22
    numeros[5] ← 11
    
    ESCRIBIR "Array original:"
    PARA i ← 0 HASTA 5 HACER
        ESCRIBIR numeros[i]
    FIN PARA
    
    // Ordenamiento burbuja
    PARA i ← 0 HASTA 4 HACER  // Pases externos
        PARA j ← 0 HASTA 4-i HACER  // Comparaciones internas
            SI numeros[j] > numeros[j+1] ENTONCES
                // Intercambiar elementos
                temp ← numeros[j]
                numeros[j] ← numeros[j+1]
                numeros[j+1] ← temp
            FIN SI
        FIN PARA
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Array ordenado:"
    PARA i ← 0 HASTA 5 HACER
        ESCRIBIR numeros[i]
    FIN PARA
FIN
```

### Ejemplo de ejecución paso a paso:
```
Array original:
64
34
25
12
22
11

Después del pase 1:
34 25 12 22 11 64

Después del pase 2:
25 12 22 11 34 64

Después del pase 3:
12 22 11 25 34 64

Después del pase 4:
12 11 22 25 34 64

Después del pase 5:
11 12 22 25 34 64

Array ordenado:
11
12
22
25
34
64
```

### Diagrama de flujo del algoritmo burbuja
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │i ← 0│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿i < n-1?  │
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
    ┌──▼──┐  ┌──▼──┐
    │j ← 0│  │FIN  │
    └──┬──┘  └──┬──┘
       │        │
    ┌──▼─────────┐  ┌──▼──┐
    │¿j < n-1-i?│  │FIN  │
    └──┬─────┬───┘  └──┬──┘
       │SÍ   │NO        │
    ┌──▼─────────┐     │
    │¿array[j] > │     │
    │array[j+1]? │     │
    └──┬─────┬───┘     │
       │SÍ   │NO        │
    ┌──▼──┐  └──┬──┐    │
    │Intercambiar│  │  │    │
    │array[j] y  │  │  │    │
    │array[j+1]  │  │  │    │
    └──┬──┘     │  │    │
       │        │  │    │
    ┌──▼──┐     │  │    │
    │j ← j+1│     │  │    │
    └──┬──┘     │  │    │
       │        │  │    │
       └──┬─────┼──┘    │
          │     │       │
          └──┬──┘       │
             │          │
             └──┬───────┘
                │
             ┌──▼──┐
             │i ← i+1│
             └──┬──┘
                │
                └──┬──┘
                   │
                   └──┬──┘
                      │
                   ┌──▼──┐
                   │ FIN │
                   └─────┘
```

## 🔍 Búsqueda en array ordenado

### Ventaja de arrays ordenados
Una vez que tenemos el array ordenado, podemos hacer búsquedas más eficientes.

### Ejemplo: Búsqueda con optimización
```
INICIO
    // Array ya ordenado
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 11
    numeros[1] ← 12
    numeros[2] ← 22
    numeros[3] ← 25
    numeros[4] ← 34
    numeros[5] ← 64
    
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    encontrado ← FALSO
    posicion ← -1
    
    // Búsqueda optimizada (se detiene si encuentra un número mayor)
    PARA i ← 0 HASTA 5 HACER
        SI numeros[i] = numeroBuscado ENTONCES
            encontrado ← VERDADERO
            posicion ← i
        SINO SI numeros[i] > numeroBuscado ENTONCES
            // Si el número actual es mayor al buscado,
            // no necesitamos seguir buscando
            ESCRIBIR "Número no encontrado (array ordenado)"
        FIN SI
    FIN PARA
    
    SI encontrado = VERDADERO ENTONCES
        ESCRIBIR "El número " + numeroBuscado + " fue encontrado en la posición " + posicion
    FIN SI
FIN
```

## 🎯 Ejemplo: Sistema de calificaciones con ordenamiento

### Problema
Ordenar las calificaciones de estudiantes de mayor a menor.

### Pseudocódigo
```
INICIO
    // Array de calificaciones
    DECLARAR calificaciones[5] : FLOAT
    calificaciones[0] ← 8.5
    calificaciones[1] ← 7.2
    calificaciones[2] ← 9.1
    calificaciones[3] ← 6.8
    calificaciones[4] ← 8.9
    
    // Array de nombres correspondientes
    DECLARAR nombres[5] : STRING
    nombres[0] ← "Ana"
    nombres[1] ← "Carlos"
    nombres[2] ← "María"
    nombres[3] ← "Luis"
    nombres[4] ← "Sofia"
    
    ESCRIBIR "Calificaciones originales:"
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR nombres[i] + ": " + calificaciones[i]
    FIN PARA
    
    // Ordenamiento burbuja (descendente)
    PARA i ← 0 HASTA 3 HACER
        PARA j ← 0 HASTA 3-i HACER
            SI calificaciones[j] < calificaciones[j+1] ENTONCES
                // Intercambiar calificaciones
                tempCalif ← calificaciones[j]
                calificaciones[j] ← calificaciones[j+1]
                calificaciones[j+1] ← tempCalif
                
                // Intercambiar nombres también
                tempNombre ← nombres[j]
                nombres[j] ← nombres[j+1]
                nombres[j+1] ← tempNombre
            FIN SI
        FIN PARA
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Calificaciones ordenadas (de mayor a menor):"
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR nombres[i] + ": " + calificaciones[i]
    FIN PARA
FIN
```

## 📊 Comparación de algoritmos

### Búsqueda lineal
- **Tiempo**: O(n) - peor caso
- **Espacio**: O(1)
- **Ventaja**: Funciona con arrays desordenados
- **Desventaja**: Lento para arrays grandes

### Ordenamiento burbuja
- **Tiempo**: O(n²) - peor caso
- **Espacio**: O(1)
- **Ventaja**: Simple de implementar
- **Desventaja**: Muy lento para arrays grandes

### Búsqueda en array ordenado
- **Tiempo**: O(n) - peor caso, pero optimizado
- **Espacio**: O(1)
- **Ventaja**: Se puede detener antes si encuentra un número mayor
- **Desventaja**: Requiere que el array esté ordenado

## 🎯 Actividad práctica

### Ejercicio 1: Buscar el número mayor y menor
Implementa un algoritmo que encuentre tanto el número mayor como el menor en un array.

### Ejercicio 2: Ordenamiento personalizado
Ordena un array de nombres alfabéticamente usando el algoritmo burbuja.

### Ejercicio 3: Estadísticas de array
Crea un programa que calcule la media, moda y mediana de un array de números.

## 🔍 Consejos para algoritmos de búsqueda y ordenamiento

### ✅ Mejores prácticas:
1. **Elige el algoritmo apropiado** según el tamaño del array
2. **Optimiza cuando sea posible** (arrays ordenados)
3. **Considera el tiempo vs espacio** de cada algoritmo
4. **Prueba con diferentes tamaños** de datos

### ❌ Evita:
- Usar algoritmos ineficientes en arrays grandes
- No considerar si el array ya está ordenado
- Implementaciones incorrectas que pueden causar bucles infinitos

## 📝 Ejemplo de programa completo

```
INICIO
    // Variables
    DECLARAR productos[5] : STRING
    DECLARAR precios[5] : FLOAT
    DECLARAR tempPrecio : FLOAT
    DECLARAR tempProducto : STRING
    
    // Llenar arrays
    productos[0] ← "Laptop"
    precios[0] ← 899.99
    
    productos[1] ← "Mouse"
    precios[1] ← 25.50
    
    productos[2] ← "Teclado"
    precios[2] ← 45.00
    
    productos[3] ← "Monitor"
    precios[3] ← 299.99
    
    productos[4] ← "Auriculares"
    precios[4] ← 79.99
    
    ESCRIBIR "=== CATÁLOGO DE PRODUCTOS ==="
    ESCRIBIR "Productos originales:"
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR productos[i] + ": " + precios[i] + "€"
    FIN PARA
    
    // Ordenar por precio (ascendente)
    PARA i ← 0 HASTA 3 HACER
        PARA j ← 0 HASTA 3-i HACER
            SI precios[j] > precios[j+1] ENTONCES
                // Intercambiar precios
                tempPrecio ← precios[j]
                precios[j] ← precios[j+1]
                precios[j+1] ← tempPrecio
                
                // Intercambiar productos
                tempProducto ← productos[j]
                productos[j] ← productos[j+1]
                productos[j+1] ← tempProducto
            FIN SI
        FIN PARA
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Productos ordenados por precio (menor a mayor):"
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR productos[i] + ": " + precios[i] + "€"
    FIN PARA
    
    // Buscar producto más caro
    productoMasCaro ← productos[4]  // El último después del ordenamiento
    precioMasCaro ← precios[4]
    
    ESCRIBIR ""
    ESCRIBIR "=== ESTADÍSTICAS ==="
    ESCRIBIR "Producto más barato: " + productos[0] + " (" + precios[0] + "€)"
    ESCRIBIR "Producto más caro: " + productoMasCaro + " (" + precioMasCaro + "€)"
    ESCRIBIR "Diferencia de precio: " + (precioMasCaro - precios[0]) + "€"
FIN
```

## ➡️ Fin del Nivel 2

¡Felicidades! Has completado el **Nivel 2 - Estructuras de Control**. Ahora puedes revisar los [ejercicios resueltos](ejercicios-resueltos.md) y practicar con los [ejercicios propuestos](ejercicios-practica.md).

En el próximo nivel aprenderás sobre:
- Funciones y procedimientos
- Recursión
- Estructuras de datos avanzadas
- Algoritmos más complejos

---

📝 **Resumen**: Los algoritmos de búsqueda lineal y ordenamiento burbuja son fundamentales en programación. Aunque no son los más eficientes, son excelentes para entender los conceptos básicos. La búsqueda en arrays ordenados puede ser optimizada, y el ordenamiento permite realizar búsquedas más eficientes.


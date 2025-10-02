# ⚡ Lección 1: Funciones y procedimientos

## 📖 Concepto

Las **funciones y procedimientos** son bloques de código **reutilizables** que nos permiten organizar nuestro programa en partes más pequeñas y manejables. Es como crear herramientas especializadas que podemos usar múltiples veces.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué son las funciones y procedimientos
- Crear funciones que reciban parámetros
- Usar funciones que devuelvan valores
- Diferenciar entre funciones y procedimientos
- Organizar código en módulos reutilizables

## 🔧 ¿Qué son las funciones y procedimientos?

### Función
Una **función** es un bloque de código que:
- **Recibe datos** (parámetros)
- **Procesa** esos datos
- **Devuelve un resultado**

### Procedimiento
Un **procedimiento** es un bloque de código que:
- **Recibe datos** (parámetros)
- **Realiza acciones** (como mostrar información)
- **NO devuelve** un valor

## 🔧 Sintaxis de funciones en pseudocódigo

### Declarar una función
```
FUNCIÓN nombre_funcion(parametro1, parametro2) : tipo_retorno
    // Código de la función
    RETORNAR valor
FIN FUNCIÓN
```

### Declarar un procedimiento
```
PROCEDIMIENTO nombre_procedimiento(parametro1, parametro2)
    // Código del procedimiento
FIN PROCEDIMIENTO
```

### Llamar una función
```
resultado ← nombre_funcion(valor1, valor2)
```

### Llamar un procedimiento
```
nombre_procedimiento(valor1, valor2)
```

## 🎯 Ejemplo básico: Función para calcular área

### Problema
Crear una función que calcule el área de un rectángulo.

### Pseudocódigo
```
FUNCIÓN calcularArea(base, altura) : FLOAT
    area ← base * altura
    RETORNAR area
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa la base:"
    LEER base
    ESCRIBIR "Ingresa la altura:"
    LEER altura
    
    resultado ← calcularArea(base, altura)
    ESCRIBIR "El área es: " + resultado
FIN
```

### Explicación paso a paso
1. **Declaramos la función** `calcularArea` que recibe dos parámetros
2. **La función calcula** el área y la devuelve
3. **En el programa principal** llamamos la función
4. **Guardamos el resultado** en una variable
5. **Mostramos el resultado**

## 🎯 Ejemplo: Procedimiento para mostrar información

### Problema
Crear un procedimiento que muestre información de un estudiante.

### Pseudocódigo
```
PROCEDIMIENTO mostrarEstudiante(nombre, edad, promedio)
    ESCRIBIR "=== INFORMACIÓN DEL ESTUDIANTE ==="
    ESCRIBIR "Nombre: " + nombre
    ESCRIBIR "Edad: " + edad
    ESCRIBIR "Promedio: " + promedio
    
    SI promedio >= 7 ENTONCES
        ESCRIBIR "Estado: Aprobado"
    SINO
        ESCRIBIR "Estado: Reprobado"
    FIN SI
    ESCRIBIR "================================"
FIN PROCEDIMIENTO

INICIO
    ESCRIBIR "Ingresa el nombre:"
    LEER nombre
    ESCRIBIR "Ingresa la edad:"
    LEER edad
    ESCRIBIR "Ingresa el promedio:"
    LEER promedio
    
    mostrarEstudiante(nombre, edad, promedio)
FIN
```

## 🧮 Ejemplo: Función para calcular potencia

### Problema
Crear una función que calcule una potencia (base elevada a un exponente).

### Pseudocódigo
```
FUNCIÓN potencia(base, exponente) : FLOAT
    resultado ← 1
    PARA i ← 1 HASTA exponente HACER
        resultado ← resultado * base
    FIN PARA
    RETORNAR resultado
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa la base:"
    LEER base
    ESCRIBIR "Ingresa el exponente:"
    LEER exponente
    
    resultado ← potencia(base, exponente)
    ESCRIBIR base + " elevado a " + exponente + " = " + resultado
FIN
```

## 🔍 Ejemplo: Función para buscar en array

### Problema
Crear una función que busque un número en un array y devuelva su posición.

### Pseudocódigo
```
FUNCIÓN buscarEnArray(array, tamaño, numeroBuscado) : INTEGER
    PARA i ← 0 HASTA tamaño-1 HACER
        SI array[i] = numeroBuscado ENTONCES
            RETORNAR i
        FIN SI
    FIN PARA
    RETORNAR -1  // No encontrado
FIN FUNCIÓN

INICIO
    DECLARAR numeros[5] : INTEGER
    numeros[0] ← 10
    numeros[1] ← 25
    numeros[2] ← 7
    numeros[3] ← 42
    numeros[4] ← 15
    
    ESCRIBIR "Ingresa el número a buscar:"
    LEER numeroBuscado
    
    posicion ← buscarEnArray(numeros, 5, numeroBuscado)
    
    SI posicion = -1 ENTONCES
        ESCRIBIR "Número no encontrado"
    SINO
        ESCRIBIR "Número encontrado en la posición: " + posicion
    FIN SI
FIN
```

## 🎯 Ejemplo: Procedimiento para ordenar array

### Problema
Crear un procedimiento que ordene un array usando el algoritmo burbuja.

### Pseudocódigo
```
PROCEDIMIENTO ordenarArray(array, tamaño)
    PARA i ← 0 HASTA tamaño-2 HACER
        PARA j ← 0 HASTA tamaño-2-i HACER
            SI array[j] > array[j+1] ENTONCES
                // Intercambiar elementos
                temp ← array[j]
                array[j] ← array[j+1]
                array[j+1] ← temp
            FIN SI
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO mostrarArray(array, tamaño)
    ESCRIBIR "Array:"
    PARA i ← 0 HASTA tamaño-1 HACER
        ESCRIBIR array[i]
    FIN PARA
FIN PROCEDIMIENTO

INICIO
    DECLARAR numeros[6] : INTEGER
    numeros[0] ← 64
    numeros[1] ← 34
    numeros[2] ← 25
    numeros[3] ← 12
    numeros[4] ← 22
    numeros[5] ← 11
    
    ESCRIBIR "Array original:"
    mostrarArray(numeros, 6)
    
    ordenarArray(numeros, 6)
    
    ESCRIBIR "Array ordenado:"
    mostrarArray(numeros, 6)
FIN
```

## 🔄 Funciones que llaman otras funciones

### Ejemplo: Calculadora completa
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
        RETORNAR 0  // Error de división por cero
    FIN SI
FIN FUNCIÓN

PROCEDIMIENTO mostrarMenu()
    ESCRIBIR "=== CALCULADORA ==="
    ESCRIBIR "1. Sumar"
    ESCRIBIR "2. Restar"
    ESCRIBIR "3. Multiplicar"
    ESCRIBIR "4. Dividir"
    ESCRIBIR "5. Salir"
FIN PROCEDIMIENTO

INICIO
    opcion ← ""
    MIENTRAS opcion ≠ "5" HACER
        mostrarMenu()
        ESCRIBIR "Selecciona una opción:"
        LEER opcion
        
        SI opcion ≠ "5" ENTONCES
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
                SI resultado = 0 Y num2 = 0 ENTONCES
                    ESCRIBIR "Error: No se puede dividir por cero"
                SINO
                    ESCRIBIR num1 + " ÷ " + num2 + " = " + resultado
                FIN SI
            FIN SI
        FIN SI
    FIN MIENTRAS
FIN
```

## ⚠️ Errores comunes con funciones

### 1. No devolver valor en función
```
❌ INCORRECTO:
FUNCIÓN calcularArea(base, altura) : FLOAT
    area ← base * altura
    // Falta RETORNAR
FIN FUNCIÓN

✅ CORRECTO:
FUNCIÓN calcularArea(base, altura) : FLOAT
    area ← base * altura
    RETORNAR area
FIN FUNCIÓN
```

### 2. Usar variable incorrecta en función
```
❌ INCORRECTO:
FUNCIÓN calcularArea(base, altura) : FLOAT
    resultado ← base * altura  // Variable incorrecta
    RETORNAR area  // Variable no definida
FIN FUNCIÓN

✅ CORRECTO:
FUNCIÓN calcularArea(base, altura) : FLOAT
    area ← base * altura
    RETORNAR area
FIN FUNCIÓN
```

### 3. Pasar parámetros incorrectos
```
❌ INCORRECTO:
resultado ← calcularArea(5)  // Falta un parámetro

✅ CORRECTO:
resultado ← calcularArea(5, 3)  // Ambos parámetros
```

## 🎯 Actividad práctica

### Ejercicio 1: Función para calcular factorial
Crea una función que calcule el factorial de un número.

### Ejercicio 2: Procedimiento para validar contraseña
Haz un procedimiento que valide si una contraseña cumple ciertos criterios.

### Ejercicio 3: Función para encontrar el número mayor
Crea una función que reciba un array y devuelva el número mayor.

## 🔍 Ventajas de usar funciones y procedimientos

### ✅ Beneficios:
1. **Reutilización de código** - Escribe una vez, usa muchas veces
2. **Organización** - Código más limpio y fácil de leer
3. **Mantenimiento** - Cambios en un solo lugar
4. **Modularidad** - Divide problemas complejos en partes simples
5. **Pruebas** - Puedes probar cada función por separado

### 📝 Ejemplo de código sin funciones:
```
// Código repetitivo y difícil de mantener
ESCRIBIR "El área del rectángulo 1 es: " + (5 * 3)
ESCRIBIR "El área del rectángulo 2 es: " + (4 * 7)
ESCRIBIR "El área del rectángulo 3 es: " + (6 * 2)
```

### 📝 Ejemplo de código con funciones:
```
// Código limpio y reutilizable
ESCRIBIR "El área del rectángulo 1 es: " + calcularArea(5, 3)
ESCRIBIR "El área del rectángulo 2 es: " + calcularArea(4, 7)
ESCRIBIR "El área del rectángulo 3 es: " + calcularArea(6, 2)
```

## 📝 Ejemplo de programa completo con funciones

```
FUNCIÓN esPrimo(numero) : BOOLEAN
    SI numero < 2 ENTONCES
        RETORNAR FALSO
    FIN SI
    
    PARA i ← 2 HASTA numero-1 HACER
        SI numero % i = 0 ENTONCES
            RETORNAR FALSO
        FIN SI
    FIN PARA
    
    RETORNAR VERDADERO
FIN FUNCIÓN

PROCEDIMIENTO mostrarPrimos(limite)
    ESCRIBIR "Números primos hasta " + limite + ":"
    PARA i ← 2 HASTA limite HACER
        SI esPrimo(i) ENTONCES
            ESCRIBIR i
        FIN SI
    FIN PARA
FIN PROCEDIMIENTO

FUNCIÓN contarPrimos(limite) : INTEGER
    contador ← 0
    PARA i ← 2 HASTA limite HACER
        SI esPrimo(i) ENTONCES
            contador ← contador + 1
        FIN SI
    FIN PARA
    RETORNAR contador
FIN FUNCIÓN

INICIO
    ESCRIBIR "Ingresa el límite para buscar números primos:"
    LEER limite
    
    mostrarPrimos(limite)
    
    cantidad ← contarPrimos(limite)
    ESCRIBIR "Total de números primos encontrados: " + cantidad
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](02-recursion-basica.md) aprenderemos sobre **recursión**, una técnica poderosa donde las funciones se llaman a sí mismas.

---

📝 **Resumen**: Las funciones y procedimientos permiten organizar el código en bloques reutilizables. Las funciones devuelven valores, los procedimientos realizan acciones. Esto hace el código más limpio, mantenible y modular.

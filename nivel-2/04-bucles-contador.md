# 🚀 Lección 4: Bucles con contador (PARA)

## 📖 Concepto

Los **bucles PARA** son una forma más eficiente de repetir acciones cuando **sabemos exactamente cuántas veces** queremos que se ejecute el código. Es como decir "haz esto 5 veces" o "repite esto desde 1 hasta 10".

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Usar la estructura PARA correctamente
- Crear bucles con contadores ascendentes y descendentes
- Manejar incrementos y decrementos personalizados
- Comparar bucles PARA vs MIENTRAS
- Crear programas con repetición controlada

## 🔄 Estructura PARA básica

### Sintaxis
```
PARA variable ← valor_inicial HASTA valor_final HACER
    // Código que se repite
    acciones
FIN PARA
```

### ¿Cómo funciona?
1. **Inicializa** la variable con valor_inicial
2. **Verifica** si variable <= valor_final
3. **Si es verdadero**: ejecuta el código y aumenta la variable en 1
4. **Repite** hasta que variable > valor_final
5. **Continúa** con el resto del programa

## 🎯 Ejemplo básico: Contador del 1 al 5

### Problema
Mostrar los números del 1 al 5 usando un bucle PARA.

### Pseudocódigo
```
INICIO
    PARA i ← 1 HASTA 5 HACER
        ESCRIBIR "Número: " + i
    FIN PARA
    ESCRIBIR "Fin del conteo"
FIN
```

### Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │i ← 1│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿i <= 5?   │
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼──┐
   │ESCRIBIR│  │FIN  │
   │i      │  │PARA │
   └───┬──┘  └──┬──┘
       │        │
   ┌───▼──┐     │
   │i ← i+1│     │
   └───┬──┘     │
       │        │
       └──┬─────┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

### Ejemplo de ejecución
```
Número: 1
Número: 2
Número: 3
Número: 4
Número: 5
Fin del conteo
```

## 🧮 Ejemplo: Tabla de multiplicar

### Problema
Mostrar la tabla de multiplicar del 7.

### Pseudocódigo
```
INICIO
    numero ← 7
    ESCRIBIR "Tabla de multiplicar del " + numero
    ESCRIBIR "========================"
    
    PARA i ← 1 HASTA 10 HACER
        resultado ← numero * i
        ESCRIBIR numero + " × " + i + " = " + resultado
    FIN PARA
FIN
```

### Ejemplo de ejecución
```
Tabla de multiplicar del 7
========================
7 × 1 = 7
7 × 2 = 14
7 × 3 = 21
7 × 4 = 28
7 × 5 = 35
7 × 6 = 42
7 × 7 = 49
7 × 8 = 56
7 × 9 = 63
7 × 10 = 70
```

## 🔄 Bucles PARA con decremento

### Sintaxis para decremento
```
PARA variable ← valor_inicial HASTA valor_final PASO -1 HACER
    // Código que se repite
    acciones
FIN PARA
```

### Ejemplo: Contador descendente
```
INICIO
    ESCRIBIR "Cuenta regresiva:"
    PARA i ← 10 HASTA 1 PASO -1 HACER
        ESCRIBIR i
    FIN PARA
    ESCRIBIR "¡Despegue!"
FIN
```

### Ejemplo de ejecución
```
Cuenta regresiva:
10
9
8
7
6
5
4
3
2
1
¡Despegue!
```

## 🎯 Ejemplo: Suma de números pares

### Problema
Sumar todos los números pares del 2 al 20.

### Pseudocódigo
```
INICIO
    suma ← 0
    ESCRIBIR "Sumando números pares del 2 al 20:"
    
    PARA i ← 2 HASTA 20 PASO 2 HACER
        suma ← suma + i
        ESCRIBIR "Sumando " + i + ". Suma actual: " + suma
    FIN PARA
    
    ESCRIBIR "Suma total: " + suma
FIN
```

### Ejemplo de ejecución
```
Sumando números pares del 2 al 20:
Sumando 2. Suma actual: 2
Sumando 4. Suma actual: 6
Sumando 6. Suma actual: 12
Sumando 8. Suma actual: 20
Sumando 10. Suma actual: 30
Sumando 12. Suma actual: 42
Sumando 14. Suma actual: 56
Sumando 16. Suma actual: 72
Sumando 18. Suma actual: 90
Sumando 20. Suma actual: 110
Suma total: 110
```

## 🔄 Bucles PARA con incremento personalizado

### Sintaxis
```
PARA variable ← valor_inicial HASTA valor_final PASO incremento HACER
    // Código que se repite
    acciones
FIN PARA
```

### Ejemplo: Números de 0 a 100 de 10 en 10
```
INICIO
    ESCRIBIR "Números de 0 a 100 de 10 en 10:"
    PARA i ← 0 HASTA 100 PASO 10 HACER
        ESCRIBIR i
    FIN PARA
FIN
```

### Ejemplo de ejecución
```
Números de 0 a 100 de 10 en 10:
0
10
20
30
40
50
60
70
80
90
100
```

## 🎯 Ejemplo avanzado: Calculadora de factorial

### Problema
Calcular el factorial de un número usando bucle PARA.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Ingresa un número para calcular su factorial:"
    LEER numero
    
    SI numero >= 0 ENTONCES
        factorial ← 1
        ESCRIBIR "Calculando " + numero + "!"
        
        PARA i ← 1 HASTA numero HACER
            factorial ← factorial * i
            ESCRIBIR i + "! = " + factorial
        FIN PARA
        
        ESCRIBIR "El factorial de " + numero + " es: " + factorial
    SINO
        ESCRIBIR "No se puede calcular factorial de números negativos"
    FIN SI
FIN
```

## 🔄 Bucles PARA anidados

### Concepto
Un bucle PARA dentro de otro bucle PARA. Útil para trabajar con tablas, matrices, etc.

### Ejemplo: Tabla de multiplicar completa
```
INICIO
    ESCRIBIR "Tablas de multiplicar del 1 al 5:"
    ESCRIBIR "================================="
    
    PARA tabla ← 1 HASTA 5 HACER
        ESCRIBIR ""
        ESCRIBIR "Tabla del " + tabla + ":"
        ESCRIBIR "-------------"
        
        PARA multiplicador ← 1 HASTA 10 HACER
            resultado ← tabla * multiplicador
            ESCRIBIR tabla + " × " + multiplicador + " = " + resultado
        FIN PARA
    FIN PARA
FIN
```

### Ejemplo de ejecución (fragmento)
```
Tablas de multiplicar del 1 al 5:
=================================

Tabla del 1:
-------------
1 × 1 = 1
1 × 2 = 2
...
1 × 10 = 10

Tabla del 2:
-------------
2 × 1 = 2
2 × 2 = 4
...
```

## 📊 Comparación: PARA vs MIENTRAS

### Cuándo usar PARA:
- ✅ **Sabes exactamente** cuántas veces repetir
- ✅ **Contador simple** (1, 2, 3...)
- ✅ **Incremento/decremento fijo**
- ✅ **Más legible** para casos simples

### Cuándo usar MIENTRAS:
- ✅ **No sabes** cuántas veces repetir
- ✅ **Condición compleja** (no solo contador)
- ✅ **Datos del usuario** (hasta que ingrese X)
- ✅ **Más flexible**

### Ejemplo comparativo:

#### Con PARA (cuando sabemos las repeticiones)
```
PARA i ← 1 HASTA 10 HACER
    ESCRIBIR "Número: " + i
FIN PARA
```

#### Con MIENTRAS (cuando no sabemos las repeticiones)
```
contador ← 1
MIENTRAS contador <= 10 HACER
    ESCRIBIR "Número: " + contador
    contador ← contador + 1
FIN MIENTRAS
```

## 🎯 Ejemplo: Generador de patrones

### Problema
Crear un patrón de asteriscos usando bucles anidados.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Patrón de asteriscos:"
    ESCRIBIR "===================="
    
    PARA fila ← 1 HASTA 5 HACER
        PARA columna ← 1 HASTA fila HACER
            ESCRIBIR "*" SIN_SALTO_LINEA
        FIN PARA
        ESCRIBIR ""  // Salto de línea
    FIN PARA
FIN
```

### Ejemplo de ejecución
```
Patrón de asteriscos:
====================
*
**
***
****
*****
```

## ⚠️ Errores comunes con bucles PARA

### 1. Usar la variable del bucle incorrectamente
```
❌ INCORRECTO:
PARA i ← 1 HASTA 5 HACER
    i ← 10  // ¡No modifiques la variable del bucle!
FIN PARA

✅ CORRECTO:
PARA i ← 1 HASTA 5 HACER
    valor ← 10  // Usa otra variable
FIN PARA
```

### 2. Confundir HASTA con HACER
```
❌ INCORRECTO:
PARA i ← 1 HACER 5  // Sintaxis incorrecta

✅ CORRECTO:
PARA i ← 1 HASTA 5 HACER  // Sintaxis correcta
```

### 3. Olvidar el PASO para decrementos
```
❌ INCORRECTO:
PARA i ← 10 HASTA 1 HACER  // Nunca se ejecutará

✅ CORRECTO:
PARA i ← 10 HASTA 1 PASO -1 HACER
```

## 🎯 Actividad práctica

### Ejercicio 1: Suma de cuadrados
Calcula la suma de los cuadrados de los números del 1 al 10.

### Ejercicio 2: Números primos
Crea un programa que muestre todos los números primos del 2 al 50.

### Ejercicio 3: Triángulo de números
Crea un patrón donde cada fila muestre números del 1 hasta el número de fila.

## 🔍 Consejos para usar bucles PARA

### ✅ Mejores prácticas:
1. **Usa nombres descriptivos** para la variable del bucle (i, j, k)
2. **Verifica los límites** (inicio y fin)
3. **Usa PASO** para incrementos/decrementos diferentes a 1
4. **Anida cuidadosamente** - no más de 3 niveles

### ❌ Evita:
- Modificar la variable del bucle dentro del bucle
- Bucles anidados muy profundos
- Confundir los límites (inicio vs fin)

## 📝 Ejemplo de programa completo

```
INICIO
    // Variables
    numeroEstudiantes ← 0
    totalNotas ← 0
    promedio ← 0
    aprobados ← 0
    
    ESCRIBIR "=== SISTEMA DE NOTAS DE ESTUDIANTES ==="
    ESCRIBIR ""
    
    ESCRIBIR "¿Cuántos estudiantes hay en la clase?"
    LEER numeroEstudiantes
    
    ESCRIBIR ""
    ESCRIBIR "Ingresa las notas de cada estudiante:"
    
    PARA estudiante ← 1 HASTA numeroEstudiantes HACER
        ESCRIBIR "Nota del estudiante " + estudiante + ":"
        LEER nota
        totalNotas ← totalNotas + nota
        
        SI nota >= 7 ENTONCES
            aprobados ← aprobados + 1
            ESCRIBIR "Estudiante " + estudiante + ": Aprobado"
        SINO
            ESCRIBIR "Estudiante " + estudiante + ": Reprobado"
        FIN SI
    FIN PARA
    
    promedio ← totalNotas / numeroEstudiantes
    
    ESCRIBIR ""
    ESCRIBIR "=== RESUMEN DE LA CLASE ==="
    ESCRIBIR "Total de estudiantes: " + numeroEstudiantes
    ESCRIBIR "Estudiantes aprobados: " + aprobados
    ESCRIBIR "Estudiantes reprobados: " + (numeroEstudiantes - aprobados)
    ESCRIBIR "Promedio de la clase: " + promedio
    ESCRIBIR "Porcentaje de aprobación: " + (aprobados * 100 / numeroEstudiantes) + "%"
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](05-arrays-listas.md) aprenderemos sobre **arrays y listas**, que nos permiten almacenar múltiples valores de manera organizada.

---

📝 **Resumen**: Los bucles PARA son ideales cuando sabemos exactamente cuántas veces queremos repetir algo. Son más eficientes y legibles que MIENTRAS para casos con contadores simples. Permiten incrementos, decrementos y pasos personalizados.


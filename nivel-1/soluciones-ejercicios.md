# 🔍 Soluciones paso a paso (Nivel 1)

Aquí encontrarás las **soluciones detalladas** de todos los ejercicios propuestos. Cada solución incluye el análisis del problema, el pseudocódigo completo, y explicaciones paso a paso.

---

## 🟢 Soluciones - Ejercicios Básicos

### ✅ Ejercicio 1: Calculadora de suma

#### Análisis del problema
- **Entrada**: Dos números
- **Proceso**: Sumar ambos números
- **Salida**: Mostrar el resultado de la suma

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE SUMA ==="
    ESCRIBIR "Ingresa el primer número:"
    LEER numero1
    ESCRIBIR "Ingresa el segundo número:"
    LEER numero2
    suma ← numero1 + numero2
    ESCRIBIR "La suma de " + numero1 + " + " + numero2 + " = " + suma
FIN
```

#### Explicación paso a paso
1. **Mostrar título** del programa
2. **Pedir primer número** y guardarlo en `numero1`
3. **Pedir segundo número** y guardarlo en `numero2`
4. **Calcular la suma** y guardarla en `suma`
5. **Mostrar el resultado** formateado

---

### ✅ Ejercicio 2: Perímetro de triángulo

#### Análisis del problema
- **Entrada**: Tres lados del triángulo
- **Proceso**: Sumar los tres lados
- **Salida**: Mostrar el perímetro

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE PERÍMETRO ==="
    ESCRIBIR "Ingresa el primer lado:"
    LEER lado1
    ESCRIBIR "Ingresa el segundo lado:"
    LEER lado2
    ESCRIBIR "Ingresa el tercer lado:"
    LEER lado3
    perimetro ← lado1 + lado2 + lado3
    ESCRIBIR "El perímetro del triángulo es: " + perimetro
FIN
```

---

### ✅ Ejercicio 3: Verificador de número positivo

#### Análisis del problema
- **Entrada**: Un número
- **Proceso**: Verificar si es mayor que 0
- **Salida**: Indicar si es positivo o negativo

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== VERIFICADOR DE SIGNO ==="
    ESCRIBIR "Ingresa un número:"
    LEER numero
    SI numero > 0 ENTONCES
        ESCRIBIR "El número es POSITIVO"
    SINO SI numero < 0 ENTONCES
        ESCRIBIR "El número es NEGATIVO"
    SINO
        ESCRIBIR "El número es CERO"
    FIN SI
FIN
```

#### Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │numero│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿numero > 0?│
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼─────────┐
   │ESCRIBIR│  │¿numero < 0?│
   │"POSITIVO"│ └──┬─────┬───┘
   └───┬──┘   │SÍ   │NO
       │      │     │
       │   ┌──▼──┐ ┌──▼──┐
       │   │ESCRIBIR│ │ESCRIBIR│
       │   │"NEGATIVO"│ │"CERO" │
       │   └──┬──┘ └──┬──┘
       │      │       │
       └──┬───┼───────┘
          │   │
          └───┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

---

### ✅ Ejercicio 4: Conversor de moneda

#### Análisis del problema
- **Entrada**: Cantidad en euros
- **Proceso**: Multiplicar por 1.1
- **Salida**: Mostrar cantidad en dólares

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CONVERSOR DE MONEDA ==="
    ESCRIBIR "Tipo de cambio: 1 euro = 1.1 dólares"
    ESCRIBIR "Ingresa la cantidad en euros:"
    LEER euros
    dolares ← euros * 1.1
    ESCRIBIR euros + " euros = " + dolares + " dólares"
FIN
```

---

## 🟡 Soluciones - Ejercicios Intermedios

### ✅ Ejercicio 5: Calculadora de promedio

#### Análisis del problema
- **Entrada**: Tres notas
- **Proceso**: Sumar y dividir entre 3
- **Salida**: Mostrar el promedio

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE PROMEDIO ==="
    ESCRIBIR "Ingresa la primera nota:"
    LEER nota1
    ESCRIBIR "Ingresa la segunda nota:"
    LEER nota2
    ESCRIBIR "Ingresa la tercera nota:"
    LEER nota3
    suma ← nota1 + nota2 + nota3
    promedio ← suma / 3
    ESCRIBIR "El promedio de las tres notas es: " + promedio
FIN
```

---

### ✅ Ejercicio 6: Verificador de edad para votar

#### Análisis del problema
- **Entrada**: Edad de la persona
- **Proceso**: Verificar si edad >= 18
- **Salida**: Indicar si puede votar

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== VERIFICADOR DE VOTACIÓN ==="
    ESCRIBIR "Ingresa tu edad:"
    LEER edad
    SI edad >= 18 ENTONCES
        ESCRIBIR "¡Puedes votar!"
    SINO
        ESCRIBIR "No puedes votar aún"
        ESCRIBIR "Necesitas " + (18 - edad) + " años más"
    FIN SI
FIN
```

---

### ✅ Ejercicio 7: Calculadora de área de círculo

#### Análisis del problema
- **Entrada**: Radio del círculo
- **Proceso**: Calcular π × r²
- **Salida**: Mostrar el área

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE ÁREA DE CÍRCULO ==="
    ESCRIBIR "Ingresa el radio del círculo:"
    LEER radio
    pi ← 3.14159
    area ← pi * radio * radio
    ESCRIBIR "El área del círculo es: " + area
FIN
```

---

### ✅ Ejercicio 8: Verificador de número par/impar

#### Análisis del problema
- **Entrada**: Un número entero
- **Proceso**: Verificar si número % 2 = 0
- **Salida**: Indicar si es par o impar

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== VERIFICADOR PAR/IMPAR ==="
    ESCRIBIR "Ingresa un número entero:"
    LEER numero
    SI numero % 2 = 0 ENTONCES
        ESCRIBIR "El número " + numero + " es PAR"
    SINO
        ESCRIBIR "El número " + numero + " es IMPAR"
    FIN SI
FIN
```

---

## 🔴 Soluciones - Ejercicios Avanzados

### ✅ Ejercicio 9: Calculadora de descuento avanzada

#### Análisis del problema
- **Entrada**: Precio del producto
- **Proceso**: Aplicar descuento según el rango de precio
- **Salida**: Mostrar precio original, descuento y precio final

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE DESCUENTO ==="
    ESCRIBIR "Ingresa el precio del producto:"
    LEER precio
    ESCRIBIR "Precio original: " + precio
    
    SI precio < 50 ENTONCES
        descuento ← 0
        porcentajeDescuento ← 0
    SINO SI precio >= 50 Y precio <= 100 ENTONCES
        descuento ← precio * 0.05
        porcentajeDescuento ← 5
    SINO
        descuento ← precio * 0.10
        porcentajeDescuento ← 10
    FIN SI
    
    precioFinal ← precio - descuento
    
    SI descuento > 0 ENTONCES
        ESCRIBIR "Descuento aplicado: " + porcentajeDescuento + "%"
        ESCRIBIR "Descuento: " + descuento
    SINO
        ESCRIBIR "Sin descuento aplicado"
    FIN SI
    
    ESCRIBIR "Precio final: " + precioFinal
FIN
```

#### Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │precio│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿precio < 50?│
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼─────────────┐
   │descuento│ │¿precio <= 100? │
   │← 0    │ └──┬─────┬───────┘
   └───┬──┘   │SÍ   │NO
       │      │     │
       │   ┌──▼──┐ ┌──▼──┐
       │   │descuento│ │descuento│
       │   │← 5%   │ │← 10%  │
       │   └──┬──┘ └──┬──┘
       │      │       │
       └──┬───┼───────┘
          │   │
          └───┘
          │
    ┌───▼──────┐
    │precioFinal│
    │← precio -│
    │descuento │
    └───┬──────┘
        │
    ┌───▼──┐
    │ESCRIBIR│
    │resultado│
    └───┬──┘
        │
    ┌───▼──┐
    │ FIN  │
    └──────┘
```

---

### ✅ Ejercicio 10: Verificador de triángulo válido

#### Análisis del problema
- **Entrada**: Tres lados del triángulo
- **Proceso**: Verificar que la suma de dos lados sea mayor que el tercero
- **Salida**: Indicar si es un triángulo válido

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== VERIFICADOR DE TRIÁNGULO ==="
    ESCRIBIR "Ingresa el primer lado:"
    LEER lado1
    ESCRIBIR "Ingresa el segundo lado:"
    LEER lado2
    ESCRIBIR "Ingresa el tercer lado:"
    LEER lado3
    
    SI (lado1 + lado2 > lado3) Y (lado1 + lado3 > lado2) Y (lado2 + lado3 > lado1) ENTONCES
        ESCRIBIR "Es un triángulo VÁLIDO"
    SINO
        ESCRIBIR "NO es un triángulo válido"
        ESCRIBIR "La suma de dos lados debe ser mayor que el tercer lado"
    FIN SI
FIN
```

---

### ✅ Ejercicio 11: Calculadora de salario con horas extra

#### Análisis del problema
- **Entrada**: Número de horas trabajadas
- **Proceso**: Calcular horas normales y extra por separado
- **Salida**: Mostrar desglose del salario

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE SALARIO ==="
    ESCRIBIR "Pago por hora normal: 15€"
    ESCRIBIR "Pago por hora extra: 20€"
    ESCRIBIR "Ingresa las horas trabajadas:"
    LEER horas
    
    SI horas <= 40 ENTONCES
        horasNormales ← horas
        horasExtra ← 0
    SINO
        horasNormales ← 40
        horasExtra ← horas - 40
    FIN SI
    
    salarioNormal ← horasNormales * 15
    salarioExtra ← horasExtra * 20
    salarioTotal ← salarioNormal + salarioExtra
    
    ESCRIBIR "════════════════════════════════════"
    ESCRIBIR "            DESGLOSE DE SALARIO"
    ESCRIBIR "════════════════════════════════════"
    ESCRIBIR "Horas normales: " + horasNormales + " (" + salarioNormal + "€)"
    ESCRIBIR "Horas extra: " + horasExtra + " (" + salarioExtra + "€)"
    ESCRIBIR "────────────────────────────────────"
    ESCRIBIR "SALARIO TOTAL: " + salarioTotal + "€"
    ESCRIBIR "════════════════════════════════════"
FIN
```

---

### ✅ Ejercicio 12: Sistema de calificaciones

#### Análisis del problema
- **Entrada**: Calificación numérica
- **Proceso**: Asignar letra según rango
- **Salida**: Mostrar calificación en letra

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== SISTEMA DE CALIFICACIONES ==="
    ESCRIBIR "90-100: A | 80-89: B | 70-79: C | 60-69: D | 0-59: F"
    ESCRIBIR "Ingresa tu calificación:"
    LEER calificacion
    
    SI calificacion >= 90 ENTONCES
        letra ← "A"
    SINO SI calificacion >= 80 ENTONCES
        letra ← "B"
    SINO SI calificacion >= 70 ENTONCES
        letra ← "C"
    SINO SI calificacion >= 60 ENTONCES
        letra ← "D"
    SINO
        letra ← "F"
    FIN SI
    
    ESCRIBIR "Tu calificación numérica: " + calificacion
    ESCRIBIR "Tu calificación en letra: " + letra
FIN
```

---

## 🎯 Soluciones - Proyectos

### ✅ Proyecto 1: Calculadora completa

#### Pseudocódigo
```
INICIO
    // Variables
    opcion: STRING
    numero1: FLOAT
    numero2: FLOAT
    resultado: FLOAT
    
    ESCRIBIR "╔══════════════════════════════════╗"
    ESCRIBIR "║        CALCULADORA COMPLETA      ║"
    ESCRIBIR "╚══════════════════════════════════╝"
    ESCRIBIR ""
    
    ESCRIBIR "Selecciona una operación:"
    ESCRIBIR "1. Sumar"
    ESCRIBIR "2. Restar"
    ESCRIBIR "3. Multiplicar"
    ESCRIBIR "4. Dividir"
    ESCRIBIR "5. Salir"
    ESCRIBIR ""
    
    LEER opcion
    
    SI opcion = "5" ENTONCES
        ESCRIBIR "¡Hasta luego!"
    SINO
        ESCRIBIR "Ingresa el primer número:"
        LEER numero1
        ESCRIBIR "Ingresa el segundo número:"
        LEER numero2
        
        SI opcion = "1" ENTONCES
            resultado ← numero1 + numero2
            ESCRIBIR numero1 + " + " + numero2 + " = " + resultado
        SINO SI opcion = "2" ENTONCES
            resultado ← numero1 - numero2
            ESCRIBIR numero1 + " - " + numero2 + " = " + resultado
        SINO SI opcion = "3" ENTONCES
            resultado ← numero1 * numero2
            ESCRIBIR numero1 + " × " + numero2 + " = " + resultado
        SINO SI opcion = "4" ENTONCES
            SI numero2 ≠ 0 ENTONCES
                resultado ← numero1 / numero2
                ESCRIBIR numero1 + " ÷ " + numero2 + " = " + resultado
            SINO
                ESCRIBIR "Error: No se puede dividir por cero"
            FIN SI
        SINO
            ESCRIBIR "Opción inválida"
        FIN SI
    FIN SI
FIN
```

---

### ✅ Proyecto 2: Sistema de registro de estudiantes

#### Pseudocódigo
```
INICIO
    // Variables
    nombre: STRING
    edad: INTEGER
    carrera: STRING
    nota1: FLOAT
    nota2: FLOAT
    nota3: FLOAT
    promedio: FLOAT
    aprobado: BOOLEAN
    
    ESCRIBIR "╔════════════════════════════════════════╗"
    ESCRIBIR "║    SISTEMA DE REGISTRO DE ESTUDIANTES  ║"
    ESCRIBIR "╚════════════════════════════════════════╝"
    ESCRIBIR ""
    
    // Datos personales
    ESCRIBIR "DATOS PERSONALES"
    ESCRIBIR "────────────────"
    ESCRIBIR "Nombre completo:"
    LEER nombre
    ESCRIBIR "Edad:"
    LEER edad
    ESCRIBIR "Carrera:"
    LEER carrera
    ESCRIBIR ""
    
    // Calificaciones
    ESCRIBIR "CALIFICACIONES"
    ESCRIBIR "──────────────"
    ESCRIBIR "Primera nota:"
    LEER nota1
    ESCRIBIR "Segunda nota:"
    LEER nota2
    ESCRIBIR "Tercera nota:"
    LEER nota3
    ESCRIBIR ""
    
    // Cálculos
    promedio ← (nota1 + nota2 + nota3) / 3
    SI promedio >= 7 ENTONCES
        aprobado ← VERDADERO
    SINO
        aprobado ← FALSO
    FIN SI
    
    // Mostrar resumen
    ESCRIBIR "════════════════════════════════════════"
    ESCRIBIR "              RESUMEN ACADÉMICO"
    ESCRIBIR "════════════════════════════════════════"
    ESCRIBIR "Nombre: " + nombre
    ESCRIBIR "Edad: " + edad + " años"
    ESCRIBIR "Carrera: " + carrera
    ESCRIBIR ""
    ESCRIBIR "Calificaciones:"
    ESCRIBIR "  Nota 1: " + nota1
    ESCRIBIR "  Nota 2: " + nota2
    ESCRIBIR "  Nota 3: " + nota3
    ESCRIBIR "  ──────────────────"
    ESCRIBIR "  Promedio: " + promedio
    ESCRIBIR ""
    SI aprobado = VERDADERO ENTONCES
        ESCRIBIR "Estado: ✅ APROBADO"
    SINO
        ESCRIBIR "Estado: ❌ REPROBADO"
    FIN SI
    ESCRIBIR "════════════════════════════════════════"
FIN
```

---

## 💡 Consejos adicionales de las soluciones

### 1. **Validación de entrada**
Siempre considera casos especiales como división por cero o valores negativos.

### 2. **Formato de salida**
Usa separadores visuales y estructura clara para hacer los resultados más legibles.

### 3. **Variables descriptivas**
Nombra las variables de manera que sea claro qué representan.

### 4. **Comentarios en pseudocódigo**
Aunque no siempre son necesarios, pueden ayudar a explicar secciones complejas.

### 5. **Prueba con diferentes valores**
Cada solución debe funcionar con múltiples casos de prueba.

---

## 🏆 ¡Felicidades!

Si has llegado hasta aquí, has completado exitosamente el **Nivel 1 - Fundamentos de Lógica de Programación**. Has aprendido:

- ✅ Conceptos básicos de lógica de programación
- ✅ Algoritmos y pseudocódigo
- ✅ Diagramas de flujo
- ✅ Tipos de datos básicos
- ✅ Operadores aritméticos, relacionales y lógicos
- ✅ Entrada y salida de datos
- ✅ Resolución de problemas paso a paso

**¡Estás listo para continuar con el Nivel 2!** 🚀


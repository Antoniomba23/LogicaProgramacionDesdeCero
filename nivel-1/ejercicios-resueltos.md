# 📝 Ejercicios resueltos (Nivel 1)

Aquí encontrarás **ejercicios completos** con sus soluciones paso a paso. Estos ejemplos te ayudarán a entender cómo aplicar todos los conceptos aprendidos en las lecciones.

## ✅ Ejemplo 1: Saludo personalizado

### Problema
Crear un programa que pida el nombre del usuario y lo salude de manera personalizada.

### Solución paso a paso

#### Paso 1: Identificar qué necesitamos
- **Entrada**: Nombre del usuario
- **Proceso**: Crear un mensaje de saludo
- **Salida**: Mostrar el saludo personalizado

#### Paso 2: Escribir el pseudocódigo
```
INICIO
    LEER nombre
    ESCRIBIR "Hola " + nombre
FIN
```

#### Paso 3: Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │nombre│
    └──┬──┘
       │
    ┌──▼──────┐
    │ESCRIBIR │
    │"Hola " +│
    │nombre   │
    └──┬──────┘
       │
    ┌──▼──┐
    │ FIN │
    └─────┘
```

#### Paso 4: Ejemplo de ejecución
- **Usuario escribe**: `Antonio`
- **Programa muestra**: `Hola Antonio`

---

## ✅ Ejemplo 2: Calculadora de área de rectángulo

### Problema
Crear un programa que calcule el área de un rectángulo pidiendo la base y la altura.

### Solución paso a paso

#### Paso 1: Identificar qué necesitamos
- **Entrada**: Base y altura del rectángulo
- **Proceso**: Calcular área = base × altura
- **Salida**: Mostrar el área calculada

#### Paso 2: Escribir el pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE ÁREA ==="
    ESCRIBIR "Ingresa la base:"
    LEER base
    ESCRIBIR "Ingresa la altura:"
    LEER altura
    area ← base * altura
    ESCRIBIR "El área es: " + area
FIN
```

#### Paso 3: Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │base │
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │altura│
    └──┬──┘
       │
    ┌──▼─────────┐
    │area ← base │
    │* altura    │
    └──┬─────────┘
       │
    ┌──▼──┐
    │ESCRIBIR│
    │area   │
    └──┬──┘
       │
    ┌──▼──┐
    │ FIN │
    └─────┘
```

#### Paso 4: Ejemplo de ejecución
- **Base**: `5`
- **Altura**: `3`
- **Resultado**: `El área es: 15`

---

## ✅ Ejemplo 3: Verificador de edad

### Problema
Crear un programa que determine si una persona es mayor de edad.

### Solución paso a paso

#### Paso 1: Identificar qué necesitamos
- **Entrada**: Edad de la persona
- **Proceso**: Verificar si edad >= 18
- **Salida**: Mostrar si es mayor o menor de edad

#### Paso 2: Escribir el pseudocódigo
```
INICIO
    ESCRIBIR "=== VERIFICADOR DE EDAD ==="
    ESCRIBIR "Ingresa tu edad:"
    LEER edad
    SI edad >= 18 ENTONCES
        ESCRIBIR "Eres mayor de edad"
    SINO
        ESCRIBIR "Eres menor de edad"
    FIN SI
FIN
```

#### Paso 3: Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │edad │
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿edad >= 18?│
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼──┐
   │ESCRIBIR│  │ESCRIBIR│
   │"Mayor"│  │"Menor"│
   └───┬──┘  └──┬──┘
       │        │
       └──┬─────┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

#### Paso 4: Ejemplos de ejecución
- **Edad 20**: `Eres mayor de edad`
- **Edad 16**: `Eres menor de edad`

---

## ✅ Ejemplo 4: Calculadora de IMC

### Problema
Crear un programa que calcule el Índice de Masa Corporal (IMC) de una persona.

**Fórmula**: IMC = peso / (altura)²

### Solución paso a paso

#### Paso 1: Identificar qué necesitamos
- **Entrada**: Peso (kg) y altura (m)
- **Proceso**: Calcular IMC = peso / (altura × altura)
- **Salida**: Mostrar el IMC calculado

#### Paso 2: Escribir el pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE IMC ==="
    ESCRIBIR "Ingresa tu peso (kg):"
    LEER peso
    ESCRIBIR "Ingresa tu altura (m):"
    LEER altura
    imc ← peso / (altura * altura)
    ESCRIBIR "Tu IMC es: " + imc
FIN
```

#### Paso 3: Ejemplo de ejecución
- **Peso**: `70`
- **Altura**: `1.75`
- **Resultado**: `Tu IMC es: 22.86`

---

## ✅ Ejemplo 5: Verificador de número par

### Problema
Crear un programa que determine si un número es par o impar.

### Solución paso a paso

#### Paso 1: Identificar qué necesitamos
- **Entrada**: Un número entero
- **Proceso**: Verificar si número % 2 = 0
- **Salida**: Mostrar si es par o impar

#### Paso 2: Escribir el pseudocódigo
```
INICIO
    ESCRIBIR "=== VERIFICADOR PAR/IMPAR ==="
    ESCRIBIR "Ingresa un número:"
    LEER numero
    SI numero % 2 = 0 ENTONCES
        ESCRIBIR "El número es PAR"
    SINO
        ESCRIBIR "El número es IMPAR"
    FIN SI
FIN
```

#### Paso 3: Diagrama de flujo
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
    ┌──▼─────────────┐
    │¿numero % 2 = 0?│
    └──┬─────┬───────┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼──┐
   │ESCRIBIR│  │ESCRIBIR│
   │"PAR"  │  │"IMPAR"│
   └───┬──┘  └──┬──┘
       │        │
       └──┬─────┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

#### Paso 4: Ejemplos de ejecución
- **Número 8**: `El número es PAR`
- **Número 7**: `El número es IMPAR`

---

## ✅ Ejemplo 6: Calculadora de descuento

### Problema
Crear un programa que calcule el precio final con descuento. Si el precio es mayor a 100, aplicar 10% de descuento.

### Solución paso a paso

#### Paso 1: Identificar qué necesitamos
- **Entrada**: Precio original
- **Proceso**: 
  - Si precio > 100: aplicar descuento del 10%
  - Si no: precio sin descuento
- **Salida**: Mostrar precio final

#### Paso 2: Escribir el pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE DESCUENTO ==="
    ESCRIBIR "Ingresa el precio:"
    LEER precio
    SI precio > 100 ENTONCES
        descuento ← precio * 0.10
        precioFinal ← precio - descuento
        ESCRIBIR "Precio original: " + precio
        ESCRIBIR "Descuento: " + descuento
        ESCRIBIR "Precio final: " + precioFinal
    SINO
        ESCRIBIR "Precio final: " + precio + " (sin descuento)"
    FIN SI
FIN
```

#### Paso 3: Ejemplos de ejecución
- **Precio 150**: 
  ```
  Precio original: 150
  Descuento: 15
  Precio final: 135
  ```
- **Precio 80**: 
  ```
  Precio final: 80 (sin descuento)
  ```

---

## 🎯 Consejos para resolver ejercicios

### 1. **Entiende el problema**
- Lee cuidadosamente qué se pide
- Identifica las entradas y salidas
- Piensa en los pasos necesarios

### 2. **Planifica la solución**
- Escribe el algoritmo en pseudocódigo
- Crea el diagrama de flujo
- Prueba con ejemplos

### 3. **Implementa paso a paso**
- Comienza con la estructura básica (INICIO-FIN)
- Agrega las entradas (LEER)
- Implementa el procesamiento
- Añade las salidas (ESCRIBIR)

### 4. **Prueba tu solución**
- Ejecuta mentalmente con datos de prueba
- Verifica que los resultados sean correctos
- Considera casos especiales

---

## ➡️ Siguiente paso

Ahora que has visto estos ejemplos resueltos, es tu turno de practicar con los [ejercicios propuestos](ejercicios-practica.md). ¡No olvides revisar las [soluciones paso a paso](soluciones-ejercicios.md) cuando termines!


# 🚀 Lección 1: Estructuras condicionales (SI-ENTONCES-SINO)

## 📖 Concepto

Las **estructuras condicionales** nos permiten que nuestro programa tome **decisiones** basadas en condiciones. Es como enseñarle a pensar al programa: "Si esto es cierto, haz esto; si no, haz otra cosa."

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué son las estructuras condicionales
- Usar la estructura SI-ENTONCES-SINO
- Crear condiciones complejas
- Evitar errores comunes en condicionales

## 🔀 Estructura básica: SI-ENTONCES-SINO

### Sintaxis en pseudocódigo
```
SI condición ENTONCES
    // Código si la condición es VERDADERA
    acciones_verdadero
SINO
    // Código si la condición es FALSA
    acciones_falso
FIN SI
```

### ¿Cómo funciona?
1. **Evalúa la condición** (debe ser VERDADERO o FALSO)
2. **Si es VERDADERO**: ejecuta el código después de ENTONCES
3. **Si es FALSO**: ejecuta el código después de SINO
4. **Continúa** con el resto del programa

## 🎯 Ejemplo básico: Verificar edad

### Problema
Crear un programa que determine si una persona es mayor de edad.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Ingresa tu edad:"
    LEER edad
    SI edad >= 18 ENTONCES
        ESCRIBIR "Eres mayor de edad"
    SINO
        ESCRIBIR "Eres menor de edad"
    FIN SI
FIN
```

### Diagrama de flujo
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

### Ejemplo de ejecución
- **Entrada**: `20`
- **Salida**: `Eres mayor de edad`

## 🧮 Ejemplo: Calculadora de descuento

### Problema
Aplicar un descuento del 10% si el precio es mayor a 100 euros.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Ingresa el precio:"
    LEER precio
    SI precio > 100 ENTONCES
        descuento ← precio * 0.10
        precioFinal ← precio - descuento
        ESCRIBIR "Descuento aplicado: " + descuento
        ESCRIBIR "Precio final: " + precioFinal
    SINO
        ESCRIBIR "Sin descuento. Precio: " + precio
    FIN SI
FIN
```

### Ejemplo de ejecución
- **Precio 150**: 
  ```
  Descuento aplicado: 15
  Precio final: 135
  ```
- **Precio 80**: 
  ```
  Sin descuento. Precio: 80
  ```

## 🔀 Estructura SI simple (sin SINO)

### Sintaxis
```
SI condición ENTONCES
    // Código solo si la condición es VERDADERA
    acciones
FIN SI
```

### Ejemplo: Mensaje de bienvenida para mayores de edad
```
INICIO
    ESCRIBIR "Ingresa tu edad:"
    LEER edad
    ESCRIBIR "Bienvenido al sistema"
    SI edad >= 18 ENTONCES
        ESCRIBIR "Acceso completo habilitado"
    FIN SI
FIN
```

## 🔍 Condiciones complejas

### Operadores lógicos en condiciones

#### Operador Y (AND)
```
SI edad >= 18 Y tieneLicencia = VERDADERO ENTONCES
    ESCRIBIR "Puedes conducir"
SINO
    ESCRIBIR "No puedes conducir"
FIN SI
```

#### Operador O (OR)
```
SI edad < 18 O edad > 65 ENTONCES
    ESCRIBIR "Tarifa especial aplicada"
SINO
    ESCRIBIR "Tarifa normal"
FIN SI
```

#### Operador NO (NOT)
```
SI NO (edad < 18) ENTONCES
    ESCRIBIR "Acceso permitido"
FIN SI
```

## 🎯 Ejemplo avanzado: Sistema de calificaciones

### Problema
Determinar el estado de un estudiante basado en su promedio.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Ingresa tu promedio:"
    LEER promedio
    SI promedio >= 7.0 ENTONCES
        ESCRIBIR "¡Felicidades! Estás aprobado"
        ESCRIBIR "Promedio: " + promedio
        SI promedio >= 9.0 ENTONCES
            ESCRIBIR "¡Excelente trabajo!"
        FIN SI
    SINO
        ESCRIBIR "Lo siento, estás reprobado"
        ESCRIBIR "Promedio: " + promedio
        ESCRIBIR "Necesitas estudiar más"
    FIN SI
FIN
```

## ⚠️ Errores comunes y cómo evitarlos

### 1. Usar = en lugar de == para comparar
```
❌ INCORRECTO:
SI numero = 5 ENTONCES  // Esto es asignación, no comparación

✅ CORRECTO:
SI numero == 5 ENTONCES  // Esto es comparación
```

### 2. Condiciones que nunca cambian
```
❌ INCORRECTO:
SI 5 > 3 ENTONCES  // Siempre será VERDADERO
    ESCRIBIR "Esto siempre se ejecuta"

✅ CORRECTO:
SI numero > 3 ENTONCES  // Depende del valor de la variable
    ESCRIBIR "Esto depende del número"
```

### 3. Olvidar el FIN SI
```
❌ INCORRECTO:
SI condicion ENTONCES
    acciones
// Falta FIN SI

✅ CORRECTO:
SI condicion ENTONCES
    acciones
FIN SI
```

## 🎯 Actividad práctica

### Ejercicio 1: Verificador de número positivo
Escribe un programa que determine si un número es positivo, negativo o cero.

### Ejercicio 2: Calculadora de IMC
Crea un programa que calcule el IMC y determine si está en peso normal (18.5-24.9).

### Ejercicio 3: Sistema de acceso
Haz un programa que verifique si una persona puede entrar a un club (edad >= 18 Y tiene invitación = VERDADERO).

## 🔍 Consejos para escribir buenas condiciones

### ✅ Mejores prácticas:
1. **Usa nombres descriptivos** para variables
2. **Agrupa condiciones complejas** con paréntesis
3. **Prueba con valores límite** (0, números negativos, etc.)
4. **Verifica la lógica** ejecutando mentalmente

### ❌ Evita:
- Condiciones demasiado complejas
- Comparaciones innecesarias
- Lógica confusa o contradictoria

## 📝 Ejemplo de programa completo

```
INICIO
    // Variables
    nombre: STRING
    edad: INTEGER
    tieneLicencia: BOOLEAN
    
    ESCRIBIR "=== SISTEMA DE VERIFICACIÓN DE CONDUCCIÓN ==="
    ESCRIBIR ""
    
    // Solicitar datos
    ESCRIBIR "Nombre:"
    LEER nombre
    ESCRIBIR "Edad:"
    LEER edad
    ESCRIBIR "¿Tienes licencia? (VERDADERO/FALSO):"
    LEER tieneLicencia
    
    ESCRIBIR ""
    ESCRIBIR "Resultado para " + nombre + ":"
    
    // Verificar condiciones
    SI edad >= 18 Y tieneLicencia = VERDADERO ENTONCES
        ESCRIBIR "✅ Puedes conducir legalmente"
    SINO
        ESCRIBIR "❌ No puedes conducir"
        SI edad < 18 ENTONCES
            ESCRIBIR "   - Razón: Eres menor de edad"
        FIN SI
        SI tieneLicencia = FALSO ENTONCES
            ESCRIBIR "   - Razón: No tienes licencia"
        FIN SI
    FIN SI
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](02-condicionales-multiples.md) aprenderemos sobre **condicionales múltiples** usando SI-SINO SI para manejar más de dos opciones.

---

📝 **Resumen**: Las estructuras condicionales SI-ENTONCES-SINO permiten que nuestros programas tomen decisiones. Son fundamentales para crear programas inteligentes que respondan de manera diferente según las circunstancias.


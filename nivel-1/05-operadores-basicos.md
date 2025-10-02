# 🔰 Lección 5: Operadores básicos

## 📖 Concepto

Los **operadores** son símbolos especiales que nos permiten realizar **operaciones** con los datos. Son como las herramientas que usamos para manipular información en nuestros programas.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Identificar los diferentes tipos de operadores
- Usar operadores aritméticos correctamente
- Comparar valores con operadores relacionales
- Combinar condiciones con operadores lógicos
- Aplicar operadores en pseudocódigo

## 🧮 1. Operadores Aritméticos

Permiten realizar **cálculos matemáticos**.

| Operador | Símbolo | Ejemplo | Resultado |
|----------|---------|---------|-----------|
| Suma | `+` | `5 + 3` | `8` |
| Resta | `-` | `10 - 4` | `6` |
| Multiplicación | `*` | `3 * 4` | `12` |
| División | `/` | `15 / 3` | `5` |
| Módulo | `%` | `7 % 2` | `1` |

### 🔍 Operador Módulo (%)

**¿Qué es?** Devuelve el **resto** de una división.

**Ejemplos:**
- `7 % 2 = 1` (porque 7 ÷ 2 = 3 con resto 1)
- `8 % 3 = 2` (porque 8 ÷ 3 = 2 con resto 2)
- `10 % 5 = 0` (porque 10 ÷ 5 = 2 con resto 0)

**Usos comunes:**
- Verificar si un número es par: `numero % 2 = 0`
- Verificar si un número es impar: `numero % 2 = 1`

## ⚖️ 2. Operadores Relacionales

Permiten **comparar** valores y devuelven VERDADERO o FALSO.

| Operador | Símbolo | Ejemplo | Resultado |
|----------|---------|---------|-----------|
| Igual a | `=` o `==` | `5 = 5` | `VERDADERO` |
| Diferente de | `≠` o `!=` | `3 ≠ 7` | `VERDADERO` |
| Mayor que | `>` | `8 > 3` | `VERDADERO` |
| Menor que | `<` | `2 < 9` | `VERDADERO` |
| Mayor o igual | `>=` | `5 >= 5` | `VERDADERO` |
| Menor o igual | `<=` | `4 <= 6` | `VERDADERO` |

### 🔍 Ejemplos de comparaciones

```
5 = 5      → VERDADERO
3 ≠ 7      → VERDADERO
8 > 3      → VERDADERO
2 < 9      → VERDADERO
5 >= 5     → VERDADERO
4 <= 6     → VERDADERO
10 < 5     → FALSO
3 = 8      → FALSO
```

## 🔗 3. Operadores Lógicos

Permiten **combinar** condiciones y devuelven VERDADERO o FALSO.

| Operador | Símbolo | Descripción |
|----------|---------|-------------|
| Y (AND) | `Y` o `&&` | Ambas condiciones deben ser verdaderas |
| O (OR) | `O` o `\|\|` | Al menos una condición debe ser verdadera |
| NO (NOT) | `NO` o `!` | Invierte el valor (VERDADERO→FALSO, FALSO→VERDADERO) |

### 🔍 Tablas de verdad

#### Operador Y (AND)
| A | B | A Y B |
|---|---|-------|
| VERDADERO | VERDADERO | VERDADERO |
| VERDADERO | FALSO | FALSO |
| FALSO | VERDADERO | FALSO |
| FALSO | FALSO | FALSO |

#### Operador O (OR)
| A | B | A O B |
|---|---|-------|
| VERDADERO | VERDADERO | VERDADERO |
| VERDADERO | FALSO | VERDADERO |
| FALSO | VERDADERO | VERDADERO |
| FALSO | FALSO | FALSO |

#### Operador NO (NOT)
| A | NO A |
|---|------|
| VERDADERO | FALSO |
| FALSO | VERDADERO |

## 🧮 Ejemplos prácticos en pseudocódigo

### Ejemplo 1: Calculadora básica
```
INICIO
    LEER numero1
    LEER numero2
    LEER operacion
    
    SI operacion = "+" ENTONCES
        resultado ← numero1 + numero2
    SINO SI operacion = "-" ENTONCES
        resultado ← numero1 - numero2
    SINO SI operacion = "*" ENTONCES
        resultado ← numero1 * numero2
    SINO SI operacion = "/" ENTONCES
        resultado ← numero1 / numero2
    FIN SI
    
    ESCRIBIR "Resultado: " + resultado
FIN
```

### Ejemplo 2: Verificar edad para conducir
```
INICIO
    LEER edad
    LEER tieneLicencia
    
    SI edad >= 18 Y tieneLicencia = VERDADERO ENTONCES
        ESCRIBIR "Puedes conducir"
    SINO
        ESCRIBIR "No puedes conducir"
    FIN SI
FIN
```

### Ejemplo 3: Determinar si un número es par y positivo
```
INICIO
    LEER numero
    
    SI numero % 2 = 0 Y numero > 0 ENTONCES
        ESCRIBIR "Es par y positivo"
    SINO
        ESCRIBIR "No cumple ambas condiciones"
    FIN SI
FIN
```

## 🎯 Ejercicios de práctica

### Ejercicio 1: Calculadora de área
Escribe el pseudocódigo para calcular el área de un rectángulo usando operadores aritméticos.

### Ejercicio 2: Verificador de notas
Crea un algoritmo que pida una nota y determine si está aprobada (>= 7) usando operadores relacionales.

### Ejercicio 3: Condiciones múltiples
Escribe un algoritmo que verifique si una persona puede votar (edad >= 18 Y ciudadano = VERDADERO).

## ⚠️ Precedencia de operadores

Cuando hay múltiples operadores, se evalúan en este orden:

1. **Paréntesis** `()` - Mayor prioridad
2. **Aritméticos**: `*`, `/`, `%`
3. **Aritméticos**: `+`, `-`
4. **Relacionales**: `=`, `≠`, `>`, `<`, `>=`, `<=`
5. **Lógicos**: `NO`, `Y`, `O`

### Ejemplo:
```
resultado ← 2 + 3 * 4    // Resultado: 14 (no 20)
resultado ← (2 + 3) * 4  // Resultado: 20
```

## 🔍 Consejos para usar operadores

### ✅ Mejores prácticas:
1. **Usa paréntesis** para clarificar el orden de operaciones
2. **Verifica los tipos** antes de hacer operaciones
3. **Prueba con valores** conocidos para validar
4. **Usa nombres descriptivos** para las variables

### ❌ Errores comunes:
- Dividir por cero
- Comparar tipos incompatibles
- Olvidar la precedencia de operadores
- Usar `=` en lugar de `=` para comparación

## ➡️ Siguiente lección

En la [próxima lección](06-entrada-salida-datos.md) aprenderemos sobre la **entrada y salida de datos**, que nos permite interactuar con el usuario del programa.

---

📝 **Resumen**: Los operadores son herramientas para manipular datos. Los aritméticos hacen cálculos, los relacionales comparan valores, y los lógicos combinan condiciones. Es importante entender la precedencia y usar paréntesis para clarificar el orden de operaciones.


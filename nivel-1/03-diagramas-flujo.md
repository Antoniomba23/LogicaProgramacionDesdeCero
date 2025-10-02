# 🔰 Lección 3: Diagramas de flujo

## 📖 Concepto

Los **diagramas de flujo** son representaciones gráficas que usan **símbolos** para mostrar los pasos de un algoritmo de manera visual.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Identificar los símbolos básicos de diagramas de flujo
- Crear diagramas de flujo simples
- Convertir pseudocódigo a diagrama de flujo
- Entender el flujo de un algoritmo visualmente

## 🔷 Símbolos básicos

### ⏹️ Óvalo (Terminal)
- **Uso**: Inicio y fin del algoritmo
- **Contenido**: "INICIO" o "FIN"

```
  ┌─────┐
  │INICIO│
  └─────┘
```

### ⬜ Rectángulo (Proceso)
- **Uso**: Operaciones, cálculos, asignaciones
- **Contenido**: Acciones como "LEER nombre", "area ← base * altura"

```
  ┌─────────────┐
  │LEER nombre  │
  └─────────────┘
```

### 🔶 Rombo (Decisión)
- **Uso**: Preguntas que tienen respuesta SÍ/NO
- **Contenido**: Condiciones como "¿edad >= 18?"

```
  ┌─────────────┐
  │¿edad >= 18? │
  └─────────────┘
```

### 📄 Paralelogramo (Entrada/Salida)
- **Uso**: Mostrar resultados o pedir datos
- **Contenido**: "ESCRIBIR resultado", "LEER datos"

```
  ┌─────────────┐
  │ESCRIBIR "Hola"│
  └─────────────┘
```

### ➡️ Flechas (Flujo)
- **Uso**: Conectar símbolos y mostrar la dirección
- **Especial**: Salidas del rombo deben estar etiquetadas (SÍ/NO)

## 🎯 Ejemplo: Decidir si un número es par

### Problema
Crear un algoritmo que determine si un número es par o impar.

### Pseudocódigo
```
INICIO
    LEER numero
    SI numero % 2 = 0 ENTONCES
        ESCRIBIR "Es par"
    SINO
        ESCRIBIR "Es impar"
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
   │"Es par"│  │"Es impar"│
   └───┬──┘  └──┬──┘
       │        │
       └──┬─────┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

## 🧮 Ejemplo: Calculadora simple

### Problema
Sumar dos números y mostrar el resultado.

### Diagrama de flujo

```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │num1 │
    └──┬──┘
       │
    ┌──▼──┐
    │LEER │
    │num2 │
    └──┬──┘
       │
    ┌──▼─────────┐
    │suma ← num1 │
    │+ num2      │
    └──┬─────────┘
       │
    ┌──▼──┐
    │ESCRIBIR│
    │suma   │
    └──┬──┘
       │
    ┌──▼──┐
    │ FIN │
    └─────┘
```

## 🔄 Ejemplo: Determinar si es mayor de edad

### Problema
Pedir la edad y mostrar si es mayor de edad.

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

## 📏 Reglas para crear diagramas de flujo

### ✅ Mejores prácticas:
1. **Siempre comienza** con un óvalo marcado "INICIO"
2. **Siempre termina** con un óvalo marcado "FIN"
3. **Usa flechas** para conectar todos los símbolos
4. **Etiqueta las salidas** del rombo (SÍ/NO, VERDADERO/FALSO)
5. **Mantén la dirección** de arriba hacia abajo
6. **Usa texto claro** dentro de cada símbolo

### ❌ Evita:
- Símbolos sin conectar
- Múltiples puntos de inicio
- Flujo confuso o cruzado
- Texto demasiado largo en los símbolos

## 🎨 Herramientas para crear diagramas

### Opciones gratuitas:
- **Lápiz y papel** - La más simple
- **Draw.io** - Herramienta web gratuita
- **Lucidchart** - Versión gratuita disponible
- **Visio** - De Microsoft (de pago)

## 🎯 Actividad práctica

**Crea diagramas de flujo** para estos algoritmos:

1. **Pedir nombre y edad**, mostrar "Hola [nombre], tienes [edad] años"
2. **Calcular el área de un círculo** (área = π × radio²)
3. **Determinar el número mayor** entre dos números

## 🔍 Ventajas de los diagramas de flujo

- ✅ **Visualización clara** del flujo del programa
- ✅ **Fácil comunicación** con otros programadores
- ✅ **Detección de errores** antes de programar
- ✅ **Documentación** del algoritmo
- ✅ **Comprensión rápida** de la lógica

## ➡️ Siguiente lección

En la [próxima lección](04-tipos-datos-basicos.md) aprenderemos sobre los **tipos de datos básicos** que usamos en programación.

---

📝 **Resumen**: Los diagramas de flujo son representaciones visuales de algoritmos usando símbolos específicos. Ayudan a entender y comunicar la lógica de manera clara antes de programar.


# 🔰 Lección 2: Algoritmo y Pseudocódigo

## 📖 Conceptos

### 🔢 Algoritmo
Un **algoritmo** es un conjunto de **pasos ordenados** para resolver un problema específico.

### 📝 Pseudocódigo
El **pseudocódigo** es una forma de escribir algoritmos usando un "lenguaje intermedio", parecido al código pero fácil de leer y entender.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Definir qué es un algoritmo
- Escribir pseudocódigo básico
- Reconocer las palabras clave del pseudocódigo
- Convertir problemas en algoritmos

## 📋 Palabras clave del pseudocódigo

### Palabras de control
- **INICIO** - Marca el comienzo del algoritmo
- **FIN** - Marca el final del algoritmo
- **LEER** - Pedir datos al usuario
- **ESCRIBIR** - Mostrar información al usuario

### Operadores de asignación
- **←** o **=** - Asignar un valor a una variable

## 🍵 Ejemplo: Algoritmo para saludar

### Problema
Crear un programa que pida el nombre del usuario y lo salude.

### Pseudocódigo
```
INICIO
    LEER nombre
    ESCRIBIR "Hola, " + nombre
FIN
```

### Explicación paso a paso
1. **INICIO** - Comenzamos el algoritmo
2. **LEER nombre** - Pedimos al usuario que escriba su nombre
3. **ESCRIBIR "Hola, " + nombre** - Mostramos el saludo con el nombre
4. **FIN** - Terminamos el algoritmo

### Ejemplo de ejecución
- Si el usuario escribe: **"Antonio"**
- El programa mostrará: **"Hola, Antonio"**

## 🧮 Ejemplo: Algoritmo para calcular área

### Problema
Calcular el área de un rectángulo.

### Pseudocódigo
```
INICIO
    LEER base
    LEER altura
    area ← base * altura
    ESCRIBIR "El área es: " + area
FIN
```

### Explicación paso a paso
1. **LEER base** - Pedimos la medida de la base
2. **LEER altura** - Pedimos la medida de la altura
3. **area ← base * altura** - Calculamos el área
4. **ESCRIBIR "El área es: " + area** - Mostramos el resultado

### Ejemplo de ejecución
- Si base = 5 y altura = 3
- El programa mostrará: **"El área es: 15"**

## 🔧 Características de un buen algoritmo

### ✅ Debe ser:
- **Claro** - Fácil de entender
- **Preciso** - Cada paso debe estar bien definido
- **Finito** - Debe terminar en algún momento
- **Efectivo** - Debe resolver el problema correctamente

### ❌ No debe ser:
- Vago o ambiguo
- Infinito (sin final)
- Incompleto

## 📝 Estructura básica de pseudocódigo

```
INICIO
    // Declaración de variables (si es necesario)
    // Pasos principales del algoritmo
    LEER datos_entrada
    // Procesamiento
    resultado ← operación_con_datos
    // Salida
    ESCRIBIR resultado
FIN
```

## 💡 Ejemplo avanzado: Calculadora simple

### Problema
Crear una calculadora que sume dos números.

### Pseudocódigo
```
INICIO
    LEER numero1
    LEER numero2
    suma ← numero1 + numero2
    ESCRIBIR "La suma es: " + suma
FIN
```

## 🎯 Actividad práctica

**Escribe el pseudocódigo** para estos problemas:

1. **Pedir la edad** del usuario y mostrar "Tienes X años"
2. **Calcular el perímetro** de un cuadrado (pedir el lado)
3. **Convertir grados Celsius a Fahrenheit** (F = C * 9/5 + 32)

## 🔍 Consejos para escribir pseudocódigo

1. **Usa palabras simples** - Evita jerga técnica
2. **Sé específico** - Cada paso debe ser claro
3. **Usa la indentación** - Para mostrar la estructura
4. **Prueba mentalmente** - Recorre el algoritmo paso a paso
5. **Comienza simple** - No intentes hacer todo de una vez

## ➡️ Siguiente lección

En la [próxima lección](03-diagramas-flujo.md) aprenderemos sobre **diagramas de flujo**, una forma visual de representar algoritmos.

---

📝 **Resumen**: Un algoritmo es una secuencia de pasos ordenados. El pseudocódigo es la forma de escribir algoritmos de manera clara y comprensible usando palabras clave específicas.


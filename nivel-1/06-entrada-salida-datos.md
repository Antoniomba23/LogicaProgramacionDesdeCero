# 🔰 Lección 6: Entrada y salida de datos

## 📖 Concepto

La **entrada y salida de datos** (I/O - Input/Output) es la forma en que nuestro programa se comunica con el usuario. Es como una conversación bidireccional: el programa puede recibir información del usuario y también mostrarle resultados.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Usar correctamente la instrucción LEER
- Usar correctamente la instrucción ESCRIBIR
- Formatear la salida de datos
- Crear programas interactivos
- Manejar diferentes tipos de entrada

## 📥 Entrada de datos (LEER)

### Sintaxis básica
```
LEER nombre_variable
```

### ¿Qué hace?
- **Pausa** la ejecución del programa
- **Espera** a que el usuario escriba algo
- **Almacena** lo que escribió en la variable

### Ejemplos de entrada

#### Ejemplo 1: Pedir nombre
```
INICIO
    LEER nombre
    ESCRIBIR "Hola " + nombre
FIN
```

**Ejecución:**
- Programa: (espera)
- Usuario escribe: `Antonio`
- Programa muestra: `Hola Antonio`

#### Ejemplo 2: Pedir múltiples datos
```
INICIO
    LEER nombre
    LEER edad
    LEER ciudad
    ESCRIBIR "Te llamas " + nombre + ", tienes " + edad + " años y vives en " + ciudad
FIN
```

## 📤 Salida de datos (ESCRIBIR)

### Sintaxis básica
```
ESCRIBIR texto_o_variable
ESCRIBIR "Texto literal"
ESCRIBIR variable
ESCRIBIR "Texto " + variable
```

### ¿Qué hace?
- **Muestra** información en pantalla
- **No pausa** la ejecución
- **Combina** texto y variables

### Ejemplos de salida

#### Ejemplo 1: Mostrar texto simple
```
ESCRIBIR "¡Hola mundo!"
```

#### Ejemplo 2: Mostrar variable
```
nombre ← "María"
ESCRIBIR nombre
```

#### Ejemplo 3: Combinar texto y variables
```
ESCRIBIR "El resultado es: " + resultado
```

## 🎯 Ejemplos completos

### Ejemplo 1: Calculadora de suma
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

**Ejecución:**
```
=== CALCULADORA DE SUMA ===
Ingresa el primer número: 5
Ingresa el segundo número: 3
La suma de 5 + 3 = 8
```

### Ejemplo 2: Registro de estudiante
```
INICIO
    ESCRIBIR "=== REGISTRO DE ESTUDIANTE ==="
    ESCRIBIR ""
    ESCRIBIR "Nombre:"
    LEER nombre
    ESCRIBIR "Edad:"
    LEER edad
    ESCRIBIR "Carrera:"
    LEER carrera
    ESCRIBIR ""
    ESCRIBIR "=== DATOS REGISTRADOS ==="
    ESCRIBIR "Nombre: " + nombre
    ESCRIBIR "Edad: " + edad + " años"
    ESCRIBIR "Carrera: " + carrera
    ESCRIBIR "¡Registro completado!"
FIN
```

**Ejecución:**
```
=== REGISTRO DE ESTUDIANTE ===

Nombre: Ana García
Edad: 22
Carrera: Ingeniería

=== DATOS REGISTRADOS ===
Nombre: Ana García
Edad: 22 años
Carrera: Ingeniería
¡Registro completado!
```

### Ejemplo 3: Calculadora de IMC
```
INICIO
    ESCRIBIR "=== CALCULADORA DE IMC ==="
    ESCRIBIR "Peso (kg):"
    LEER peso
    ESCRIBIR "Altura (m):"
    LEER altura
    imc ← peso / (altura * altura)
    ESCRIBIR ""
    ESCRIBIR "Tu IMC es: " + imc
FIN
```

## 💡 Formateo de salida

### Agregar saltos de línea
```
ESCRIBIR "Línea 1"
ESCRIBIR ""        // Línea vacía
ESCRIBIR "Línea 3"
```

### Separadores visuales
```
ESCRIBIR "================================"
ESCRIR "        MENÚ PRINCIPAL"
ESCRIBIR "================================"
```

### Mostrar múltiples valores
```
ESCRIBIR "Nombre: " + nombre + " | Edad: " + edad + " | Ciudad: " + ciudad
```

## ⚠️ Consideraciones importantes

### 1. Tipos de datos en entrada
- **LEER** siempre devuelve texto (STRING)
- Si necesitas números, debes convertirlos:

```
LEER numeroTexto        // "123" (STRING)
numero ← CONVERTIR_A_ENTERO(numeroTexto)  // 123 (INTEGER)
```

### 2. Validación de entrada
Es buena práctica verificar que el usuario ingrese datos válidos:

```
INICIO
    ESCRIBIR "Ingresa tu edad:"
    LEER edadTexto
    edad ← CONVERTIR_A_ENTERO(edadTexto)
    
    SI edad > 0 Y edad < 120 ENTONCES
        ESCRIBIR "Edad válida: " + edad
    SINO
        ESCRIBIR "Edad inválida"
    FIN SI
FIN
```

### 3. Mensajes de error amigables
```
ESCRIBIR "Error: Debes ingresar un número válido"
ESCRIBIR "Por favor, intenta de nuevo"
```

## 🎯 Actividad práctica

### Ejercicio 1: Calculadora completa
Crea un programa que pida dos números y una operación (+, -, *, /), luego muestre el resultado.

### Ejercicio 2: Perfil de usuario
Haz un programa que pida nombre, edad, ciudad y profesión, luego muestre un resumen bonito.

### Ejercicio 3: Conversor de moneda
Crea un programa que pida una cantidad en euros y la convierta a dólares (1 euro = 1.1 dólares).

## 🔍 Consejos para entrada y salida

### ✅ Mejores prácticas:
1. **Usa mensajes claros** - El usuario debe saber qué hacer
2. **Muestra ejemplos** cuando sea necesario
3. **Formatea la salida** - Haz que se vea bien
4. **Valida la entrada** - Verifica que los datos sean correctos
5. **Usa títulos y separadores** - Organiza la información

### ❌ Errores comunes:
- No explicar qué datos pedir
- Mostrar resultados confusos
- No validar la entrada del usuario
- Olvidar convertir tipos de datos
- Usar mensajes de error poco claros

## 🎨 Ejemplo de programa bien estructurado

```
INICIO
    // Título del programa
    ESCRIBIR "╔══════════════════════════════════╗"
    ESCRIBIR "║      CALCULADORA DE PROMEDIO     ║"
    ESCRIBIR "╚══════════════════════════════════╝"
    ESCRIBIR ""
    
    // Solicitar datos
    ESCRIBIR "Ingresa la primera nota:"
    LEER nota1Texto
    nota1 ← CONVERTIR_A_DECIMAL(nota1Texto)
    
    ESCRIBIR "Ingresa la segunda nota:"
    LEER nota2Texto
    nota2 ← CONVERTIR_A_DECIMAL(nota2Texto)
    
    ESCRIBIR "Ingresa la tercera nota:"
    LEER nota3Texto
    nota3 ← CONVERTIR_A_DECIMAL(nota3Texto)
    
    // Calcular promedio
    promedio ← (nota1 + nota2 + nota3) / 3
    
    // Mostrar resultados
    ESCRIBIR ""
    ESCRIBIR "════════════════════════════════════"
    ESCRIBIR "            RESULTADOS"
    ESCRIBIR "════════════════════════════════════"
    ESCRIBIR "Nota 1: " + nota1
    ESCRIBIR "Nota 2: " + nota2
    ESCRIBIR "Nota 3: " + nota3
    ESCRIBIR "────────────────────────────────────"
    ESCRIBIR "Promedio: " + promedio
    ESCRIBIR "════════════════════════════════════"
FIN
```

## ➡️ Próximo paso

¡Excelente! Ya has completado todas las lecciones del **Nivel 1 - Fundamentos**. Ahora puedes revisar los [ejercicios resueltos](ejercicios-resueltos.md) y practicar con los [ejercicios propuestos](ejercicios-practica.md).

---

📝 **Resumen**: LEER permite recibir datos del usuario, ESCRIBIR permite mostrar información. Es importante usar mensajes claros, validar la entrada y formatear bien la salida para crear programas fáciles de usar.


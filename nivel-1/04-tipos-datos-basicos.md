# 🔰 Lección 4: Tipos de datos básicos

## 📖 Concepto

Los **tipos de datos** son las diferentes clases de información que puede manejar un programa. Cada tipo tiene características específicas y operaciones que se pueden realizar con él.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Identificar los tipos de datos básicos
- Entender cuándo usar cada tipo
- Reconocer ejemplos de cada tipo
- Aplicar el tipo correcto según el problema

## 🔢 Tipos de datos fundamentales

### 1. 📊 Números Enteros (INTEGER)

**¿Qué son?** Números sin decimales (positivos, negativos o cero).

**Ejemplos:**
- `1, 2, 3, 100, -5, 0`
- `42` (la respuesta a todo)
- `-15` (temperatura bajo cero)

**Casos de uso:**
- Contar elementos
- Edades de personas
- Cantidades discretas
- Índices en listas

### 2. 🔢 Números Decimales (FLOAT/REAL)

**¿Qué son?** Números con parte decimal.

**Ejemplos:**
- `3.14` (pi)
- `2.7` (número de Euler)
- `99.9` (temperatura corporal)
- `0.5` (media hora)

**Casos de uso:**
- Medidas de peso, altura
- Precios con centavos
- Porcentajes
- Cálculos científicos

### 3. 📝 Texto/Cadenas (STRING)

**¿Qué son?** Secuencias de caracteres (letras, números, símbolos).

**Ejemplos:**
- `"Hola"` (saludo)
- `"Antonio"` (nombre)
- `"abc123"` (código)
- `"¡Hola mundo!"` (con espacios y símbolos)

**Características importantes:**
- Van entre comillas `" "` o `' '`
- Pueden estar vacías: `""`
- Distingue mayúsculas de minúsculas

**Casos de uso:**
- Nombres de personas
- Direcciones
- Mensajes al usuario
- Códigos de identificación

### 4. ✅ Booleanos (BOOLEAN)

**¿Qué son?** Valores que solo pueden ser VERDADERO o FALSO.

**Valores:**
- `VERDADERO` (TRUE)
- `FALSO` (FALSE)

**Ejemplos de uso:**
- `¿2 > 1?` → `VERDADERO`
- `¿5 = 3?` → `FALSO`
- `¿Es mayor de edad?` → `VERDADERO/FALSO`

**Casos de uso:**
- Verificar condiciones
- Estados de encendido/apagado
- Respuestas de sí/no
- Validaciones

## 🧮 Ejemplos prácticos

### Ejemplo 1: Información de una persona
```
nombre ← "María García"        // STRING
edad ← 25                      // INTEGER
altura ← 1.65                  // FLOAT
esEstudiante ← VERDADERO       // BOOLEAN
```

### Ejemplo 2: Producto en una tienda
```
nombreProducto ← "Laptop"      // STRING
precio ← 899.99                // FLOAT
cantidad ← 5                   // INTEGER
enStock ← VERDADERO            // BOOLEAN
```

## 🔄 Conversión entre tipos

### ¿Cuándo es necesario?
A veces necesitamos cambiar un tipo de dato a otro:

**Ejemplo:**
```
numeroTexto ← "25"             // STRING
edad ← CONVERTIR_A_ENTERO(numeroTexto)  // Ahora es INTEGER
```

### Conversiones comunes:
- **STRING → INTEGER**: `"123"` → `123`
- **STRING → FLOAT**: `"3.14"` → `3.14`
- **INTEGER → STRING**: `42` → `"42"`

## 📝 Pseudocódigo con tipos de datos

### Ejemplo: Registro de estudiante
```
INICIO
    // Declarar variables con sus tipos
    nombre: STRING
    edad: INTEGER
    promedio: FLOAT
    aprobado: BOOLEAN
    
    // Pedir datos
    LEER nombre
    LEER edad
    LEER promedio
    
    // Determinar si está aprobado
    SI promedio >= 7.0 ENTONCES
        aprobado ← VERDADERO
    SINO
        aprobado ← FALSO
    FIN SI
    
    // Mostrar información
    ESCRIBIR "Nombre: " + nombre
    ESCRIBIR "Edad: " + CONVERTIR_A_TEXTO(edad)
    ESCRIBIR "Promedio: " + CONVERTIR_A_TEXTO(promedio)
    ESCRIBIR "Aprobado: " + CONVERTIR_A_TEXTO(aprobado)
FIN
```

## ⚠️ Errores comunes con tipos

### 1. Confundir números con texto
```
❌ INCORRECTO:
numero ← "123"  // Es texto, no número
resultado ← numero + 5  // ¡Error! No se puede sumar texto

✅ CORRECTO:
numero ← 123    // Es número
resultado ← numero + 5  // Resultado: 128
```

### 2. Usar comillas incorrectamente
```
❌ INCORRECTO:
nombre ← Antonio    // Sin comillas = error

✅ CORRECTO:
nombre ← "Antonio"  // Con comillas = texto
```

## 🎯 Actividad práctica

**Identifica el tipo de dato** más apropiado para cada caso:

1. El nombre de tu mascota
2. Tu edad
3. Tu altura en metros
4. Si tienes hermanos (sí/no)
5. Tu número de teléfono
6. El precio de un producto
7. Si llueve hoy (sí/no)
8. Tu calificación en un examen

## 🔍 Consejos para elegir tipos

### Para números:
- **¿Tiene decimales?** → FLOAT
- **¿Es un conteo?** → INTEGER
- **¿Es una medida?** → FLOAT

### Para texto:
- **¿Contiene letras o símbolos?** → STRING
- **¿Es un identificador único?** → STRING

### Para decisiones:
- **¿Es una pregunta sí/no?** → BOOLEAN
- **¿Es un estado activo/inactivo?** → BOOLEAN

## ➡️ Siguiente lección

En la [próxima lección](05-operadores-basicos.md) aprenderemos sobre los **operadores básicos** que nos permiten realizar operaciones con estos tipos de datos.

---

📝 **Resumen**: Los tipos de datos básicos son INTEGER (números enteros), FLOAT (decimales), STRING (texto) y BOOLEAN (verdadero/falso). Elegir el tipo correcto es fundamental para que el programa funcione adecuadamente.


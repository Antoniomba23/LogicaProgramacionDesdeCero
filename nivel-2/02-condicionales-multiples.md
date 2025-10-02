# 🚀 Lección 2: Condicionales múltiples (SI-SINO SI)

## 📖 Concepto

Las **condicionales múltiples** nos permiten manejar **más de dos opciones** en nuestras decisiones. Es como tener una escalera de condiciones donde cada escalón verifica una condición diferente.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Usar la estructura SI-SINO SI-ENTONCES
- Crear menús de opciones múltiples
- Manejar casos especiales con condiciones anidadas
- Optimizar la lógica de decisiones complejas

## 🔀 Estructura SI-SINO SI-ENTONCES

### Sintaxis básica
```
SI condición1 ENTONCES
    // Acciones si condición1 es VERDADERA
    acciones1
SINO SI condición2 ENTONCES
    // Acciones si condición2 es VERDADERA
    acciones2
SINO SI condición3 ENTONCES
    // Acciones si condición3 es VERDADERA
    acciones3
SINO
    // Acciones por defecto (ninguna condición se cumplió)
    acciones_por_defecto
FIN SI
```

### ¿Cómo funciona?
1. **Evalúa condición1** - Si es VERDADERA, ejecuta acciones1 y termina
2. **Si no, evalúa condición2** - Si es VERDADERA, ejecuta acciones2 y termina
3. **Continúa evaluando** hasta encontrar una condición VERDADERA
4. **Si ninguna es VERDADERA**, ejecuta las acciones por defecto

## 🎯 Ejemplo básico: Sistema de calificaciones

### Problema
Convertir una calificación numérica a letra según rangos específicos.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Ingresa tu calificación (0-100):"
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
    ESCRIBIR "Tu calificación en letra es: " + letra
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
    │calif│
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿calif >= 90?│
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼─────────┐
   │letra │  │¿calif >= 80?│
   │← "A" │  └──┬─────┬───┘
   └───┬──┘   │SÍ   │NO
       │      │     │
       │   ┌──▼──┐ ┌──▼─────────┐
       │   │letra│ │¿calif >= 70?│
       │   │← "B"│ └──┬─────┬───┘
       │   └──┬──┘   │SÍ   │NO
       │      │      │     │
       │      │   ┌──▼──┐ ┌──▼─────────┐
       │      │   │letra│ │¿calif >= 60?│
       │      │   │← "C"│ └──┬─────┬───┘
       │      │   └──┬──┘   │SÍ   │NO
       │      │      │      │     │
       │      │      │   ┌──▼──┐ ┌──▼──┐
       │      │      │   │letra│ │letra│
       │      │      │   │← "D"│ │← "F"│
       │      │      │   └──┬──┘ └──┬──┘
       │      │      │      │       │
       └──┬───┼──────┼──────┼───────┘
          │   │      │      │
          └───┼──────┼──────┘
              │      │
              └──┬───┘
                 │
              ┌──▼──┐
              │ESCRIBIR│
              │letra │
              └──┬──┘
                 │
              ┌──▼──┐
              │ FIN │
              └─────┘
```

### Ejemplo de ejecución
- **Calificación 85**: `Tu calificación en letra es: B`
- **Calificación 45**: `Tu calificación en letra es: F`

## 🧮 Ejemplo: Calculadora de descuento avanzada

### Problema
Aplicar diferentes descuentos según el rango de precio del producto.

### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE DESCUENTOS ==="
    ESCRIBIR "Ingresa el precio del producto:"
    LEER precio
    ESCRIBIR "Precio original: " + precio
    
    SI precio < 50 ENTONCES
        descuento ← 0
        porcentaje ← 0
        categoria ← "Sin descuento"
    SINO SI precio >= 50 Y precio < 100 ENTONCES
        descuento ← precio * 0.05
        porcentaje ← 5
        categoria ← "Descuento básico"
    SINO SI precio >= 100 Y precio < 200 ENTONCES
        descuento ← precio * 0.10
        porcentaje ← 10
        categoria ← "Descuento estándar"
    SINO SI precio >= 200 Y precio < 500 ENTONCES
        descuento ← precio * 0.15
        porcentaje ← 15
        categoria ← "Descuento premium"
    SINO
        descuento ← precio * 0.20
        porcentaje ← 20
        categoria ← "Descuento VIP"
    FIN SI
    
    precioFinal ← precio - descuento
    
    ESCRIBIR "Categoría: " + categoria
    ESCRIBIR "Descuento: " + porcentaje + "% (" + descuento + "€)"
    ESCRIBIR "Precio final: " + precioFinal + "€"
FIN
```

## 🎯 Ejemplo: Sistema de horarios

### Problema
Mostrar un mensaje diferente según la hora del día.

### Pseudocódigo
```
INICIO
    ESCRIBIR "Ingresa la hora (0-23):"
    LEER hora
    SI hora >= 6 Y hora < 12 ENTONCES
        saludo ← "Buenos días"
    SINO SI hora >= 12 Y hora < 18 ENTONCES
        saludo ← "Buenas tardes"
    SINO SI hora >= 18 Y hora < 22 ENTONCES
        saludo ← "Buenas noches"
    SINO
        saludo ← "Buenas noches (madrugada)"
    FIN SI
    ESCRIBIR saludo + ", son las " + hora + ":00"
FIN
```

## 🔄 Condicionales múltiples vs Condicionales anidadas

### ❌ Condicionales anidadas (menos eficiente)
```
SI condicion1 ENTONCES
    SI condicion2 ENTONCES
        SI condicion3 ENTONCES
            acciones1
        SINO
            acciones2
        FIN SI
    SINO
        acciones3
    FIN SI
SINO
    acciones4
FIN SI
```

### ✅ Condicionales múltiples (más eficiente)
```
SI condicion1 Y condicion2 Y condicion3 ENTONCES
    acciones1
SINO SI condicion1 Y condicion2 Y NO condicion3 ENTONCES
    acciones2
SINO SI condicion1 Y NO condicion2 ENTONCES
    acciones3
SINO
    acciones4
FIN SI
```

## 🎯 Ejemplo avanzado: Sistema de acceso por roles

### Problema
Crear un sistema que otorgue diferentes permisos según el rol del usuario.

### Pseudocódigo
```
INICIO
    ESCRIBIR "=== SISTEMA DE ACCESO ==="
    ESCRIBIR "Selecciona tu rol:"
    ESCRIBIR "1. Administrador"
    ESCRIBIR "2. Editor"
    ESCRIBIR "3. Usuario"
    ESCRIBIR "4. Invitado"
    LEER rol
    
    SI rol = 1 ENTONCES
        ESCRIBIR "Bienvenido, Administrador"
        ESCRIBIR "Permisos: Lectura, Escritura, Eliminación, Configuración"
    SINO SI rol = 2 ENTONCES
        ESCRIBIR "Bienvenido, Editor"
        ESCRIBIR "Permisos: Lectura, Escritura, Edición"
    SINO SI rol = 3 ENTONCES
        ESCRIBIR "Bienvenido, Usuario"
        ESCRIBIR "Permisos: Lectura, Comentarios"
    SINO SI rol = 4 ENTONCES
        ESCRIBIR "Bienvenido, Invitado"
        ESCRIBIR "Permisos: Solo lectura"
    SINO
        ESCRIBIR "Rol inválido. Acceso denegado."
    FIN SI
FIN
```

## ⚠️ Errores comunes y cómo evitarlos

### 1. Orden incorrecto de condiciones
```
❌ INCORRECTO:
SI edad >= 18 ENTONCES
    categoria ← "Adulto"
SINO SI edad >= 65 ENTONCES  // Nunca se ejecutará
    categoria ← "Adulto mayor"
FIN SI

✅ CORRECTO:
SI edad >= 65 ENTONCES
    categoria ← "Adulto mayor"
SINO SI edad >= 18 ENTONCES
    categoria ← "Adulto"
FIN SI
```

### 2. Condiciones solapadas
```
❌ INCORRECTO:
SI precio > 100 ENTONCES
    descuento ← 0.10
SINO SI precio > 50 ENTONCES  // Incluye precios > 100
    descuento ← 0.05
FIN SI

✅ CORRECTO:
SI precio > 100 ENTONCES
    descuento ← 0.10
SINO SI precio > 50 ENTONCES
    descuento ← 0.05
FIN SI
```

### 3. Falta de caso por defecto
```
❌ INCORRECTO:
SI calificacion >= 90 ENTONCES
    letra ← "A"
SINO SI calificacion >= 80 ENTONCES
    letra ← "B"
// ¿Qué pasa si calificacion < 80?

✅ CORRECTO:
SI calificacion >= 90 ENTONCES
    letra ← "A"
SINO SI calificacion >= 80 ENTONCES
    letra ← "B"
SINO
    letra ← "F"  // Caso por defecto
FIN SI
```

## 🎯 Actividad práctica

### Ejercicio 1: Calculadora de tarifas de taxi
Crea un programa que calcule el precio según la distancia:
- 0-5 km: 2€ base
- 5-15 km: 2€ + 1€ por km extra
- 15-30 km: 12€ + 0.8€ por km extra
- Más de 30 km: 24€ + 0.5€ por km extra

### Ejercicio 2: Sistema de recomendación de películas
Haz un programa que recomiende películas según la edad:
- Menos de 13: Películas infantiles
- 13-17: Películas adolescentes
- 18-25: Películas para adultos jóvenes
- 26-40: Películas para adultos
- Más de 40: Películas clásicas

### Ejercicio 3: Calculadora de bonificaciones
Crea un programa que calcule bonificaciones según años de servicio:
- Menos de 1 año: 0%
- 1-3 años: 5%
- 4-6 años: 10%
- 7-10 años: 15%
- Más de 10 años: 20%

## 🔍 Consejos para optimizar condicionales múltiples

### ✅ Mejores prácticas:
1. **Ordena por frecuencia** - Pon las condiciones más comunes primero
2. **Usa rangos apropiados** - Asegúrate de que no se solapen
3. **Incluye caso por defecto** - Maneja todos los casos posibles
4. **Simplifica condiciones** - Evita lógica innecesariamente compleja

### 📊 Ejemplo de optimización:
```
// Menos eficiente (condición menos común primero)
SI edad > 65 ENTONCES
    categoria ← "Adulto mayor"
SINO SI edad >= 18 ENTONCES
    categoria ← "Adulto"
FIN SI

// Más eficiente (condición más común primero)
SI edad >= 18 Y edad <= 65 ENTONCES
    categoria ← "Adulto"
SINO SI edad > 65 ENTONCES
    categoria ← "Adulto mayor"
FIN SI
```

## ➡️ Siguiente lección

En la [próxima lección](03-bucles.md) aprenderemos sobre **bucles**, que nos permiten repetir acciones múltiples veces.

---

📝 **Resumen**: Las condicionales múltiples SI-SINO SI-ENTONCES permiten manejar múltiples opciones de manera eficiente. Es importante ordenar las condiciones correctamente y siempre incluir un caso por defecto.


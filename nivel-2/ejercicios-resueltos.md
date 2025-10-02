# 📝 Ejercicios resueltos (Nivel 2)

Aquí encontrarás **ejercicios completos** del Nivel 2 con sus soluciones paso a paso. Estos ejemplos te ayudarán a entender cómo aplicar las estructuras de control y algoritmos aprendidos.

## ✅ Ejemplo 1: Calculadora de descuentos con condicionales múltiples

### Problema
Crear un programa que calcule descuentos según el tipo de cliente y el monto de compra.

**Reglas de descuento:**
- Cliente VIP + compra > 100€: 20% descuento
- Cliente VIP + compra ≤ 100€: 15% descuento
- Cliente regular + compra > 100€: 10% descuento
- Cliente regular + compra ≤ 100€: 5% descuento

### Solución paso a paso

#### Paso 1: Identificar entradas y salidas
- **Entradas**: Tipo de cliente, monto de compra
- **Procesamiento**: Aplicar reglas de descuento
- **Salida**: Monto original, descuento, monto final

#### Paso 2: Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE DESCUENTOS ==="
    ESCRIBIR "Tipos de cliente: VIP, REGULAR"
    ESCRIBIR ""
    
    ESCRIBIR "Ingresa el tipo de cliente (VIP/REGULAR):"
    LEER tipoCliente
    ESCRIBIR "Ingresa el monto de la compra:"
    LEER montoCompra
    
    ESCRIBIR ""
    ESCRIBIR "Monto original: " + montoCompra + "€"
    
    SI tipoCliente = "VIP" Y montoCompra > 100 ENTONCES
        porcentajeDescuento ← 20
    SINO SI tipoCliente = "VIP" Y montoCompra <= 100 ENTONCES
        porcentajeDescuento ← 15
    SINO SI tipoCliente = "REGULAR" Y montoCompra > 100 ENTONCES
        porcentajeDescuento ← 10
    SINO SI tipoCliente = "REGULAR" Y montoCompra <= 100 ENTONCES
        porcentajeDescuento ← 5
    FIN SI
    
    descuento ← montoCompra * (porcentajeDescuento / 100)
    montoFinal ← montoCompra - descuento
    
    ESCRIBIR "Descuento aplicado: " + porcentajeDescuento + "%"
    ESCRIBIR "Descuento: " + descuento + "€"
    ESCRIBIR "Monto final: " + montoFinal + "€"
FIN
```

#### Paso 3: Ejemplo de ejecución
```
=== CALCULADORA DE DESCUENTOS ===
Tipos de cliente: VIP, REGULAR

Ingresa el tipo de cliente (VIP/REGULAR): VIP
Ingresa el monto de la compra: 150

Monto original: 150€
Descuento aplicado: 20%
Descuento: 30€
Monto final: 120€
```

---

## ✅ Ejemplo 2: Menú interactivo con bucles MIENTRAS

### Problema
Crear un menú que permita al usuario realizar diferentes operaciones hasta que decida salir.

### Solución paso a paso

#### Pseudocódigo
```
INICIO
    opcion ← ""
    
    ESCRIBIR "=== MENÚ INTERACTIVO ==="
    
    MIENTRAS opcion ≠ "4" HACER
        ESCRIBIR ""
        ESCRIBIR "1. Calcular área de rectángulo"
        ESCRIBIR "2. Calcular área de círculo"
        ESCRIBIR "3. Calcular promedio de números"
        ESCRIBIR "4. Salir"
        ESCRIBIR ""
        ESCRIBIR "Selecciona una opción (1-4):"
        LEER opcion
        
        SI opcion = "1" ENTONCES
            ESCRIBIR "Ingresa la base del rectángulo:"
            LEER base
            ESCRIBIR "Ingresa la altura del rectángulo:"
            LEER altura
            area ← base * altura
            ESCRIBIR "El área del rectángulo es: " + area
        SINO SI opcion = "2" ENTONCES
            ESCRIBIR "Ingresa el radio del círculo:"
            LEER radio
            pi ← 3.14159
            area ← pi * radio * radio
            ESCRIBIR "El área del círculo es: " + area
        SINO SI opcion = "3" ENTONCES
            ESCRIBIR "Ingresa tres números:"
            LEER num1
            LEER num2
            LEER num3
            promedio ← (num1 + num2 + num3) / 3
            ESCRIBIR "El promedio es: " + promedio
        SINO SI opcion = "4" ENTONCES
            ESCRIBIR "¡Hasta luego!"
        SINO
            ESCRIBIR "Opción inválida. Intenta de nuevo."
        FIN SI
    FIN MIENTRAS
FIN
```

---

## ✅ Ejemplo 3: Tabla de multiplicar con bucle PARA

### Problema
Crear un programa que genere tablas de multiplicar del 1 al 10.

### Solución paso a paso

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== TABLAS DE MULTIPLICAR ==="
    ESCRIBIR "Generando tablas del 1 al 10"
    ESCRIBIR ""
    
    PARA tabla ← 1 HASTA 10 HACER
        ESCRIBIR "Tabla del " + tabla + ":"
        ESCRIBIR "=================="
        
        PARA multiplicador ← 1 HASTA 10 HACER
            resultado ← tabla * multiplicador
            ESCRIBIR tabla + " × " + multiplicador + " = " + resultado
        FIN PARA
        
        ESCRIBIR ""  // Línea vacía entre tablas
    FIN PARA
    
    ESCRIBIR "¡Todas las tablas generadas!"
FIN
```

#### Ejemplo de ejecución (fragmento)
```
=== TABLAS DE MULTIPLICAR ===
Generando tablas del 1 al 10

Tabla del 1:
==================
1 × 1 = 1
1 × 2 = 2
...
1 × 10 = 10

Tabla del 2:
==================
2 × 1 = 2
2 × 2 = 4
...
2 × 10 = 20
```

---

## ✅ Ejemplo 4: Array con búsqueda y estadísticas

### Problema
Crear un array de calificaciones, encontrar la mayor y menor, y contar aprobados.

### Solución paso a paso

#### Pseudocódigo
```
INICIO
    // Declarar array
    DECLARAR calificaciones[8] : FLOAT
    calificaciones[0] ← 8.5
    calificaciones[1] ← 6.2
    calificaciones[2] ← 9.1
    calificaciones[3] ← 7.8
    calificaciones[4] ← 5.5
    calificaciones[5] ← 8.9
    calificaciones[6] ← 6.7
    calificaciones[7] ← 9.5
    
    // Variables para estadísticas
    mayor ← calificaciones[0]
    menor ← calificaciones[0]
    suma ← 0
    aprobados ← 0
    
    ESCRIBIR "=== ANÁLISIS DE CALIFICACIONES ==="
    ESCRIBIR "Calificaciones:"
    
    // Recorrer array y calcular estadísticas
    PARA i ← 0 HASTA 7 HACER
        ESCRIBIR "Estudiante " + (i+1) + ": " + calificaciones[i]
        suma ← suma + calificaciones[i]
        
        SI calificaciones[i] > mayor ENTONCES
            mayor ← calificaciones[i]
        FIN SI
        
        SI calificaciones[i] < menor ENTONCES
            menor ← calificaciones[i]
        FIN SI
        
        SI calificaciones[i] >= 7 ENTONCES
            aprobados ← aprobados + 1
        FIN SI
    FIN PARA
    
    promedio ← suma / 8
    
    ESCRIBIR ""
    ESCRIBIR "=== ESTADÍSTICAS ==="
    ESCRIBIR "Calificación mayor: " + mayor
    ESCRIBIR "Calificación menor: " + menor
    ESCRIBIR "Promedio: " + promedio
    ESCRIBIR "Estudiantes aprobados: " + aprobados
    ESCRIBIR "Estudiantes reprobados: " + (8 - aprobados)
FIN
```

---

## ✅ Ejemplo 5: Ordenamiento de productos por precio

### Problema
Ordenar un array de productos por precio usando el algoritmo burbuja.

### Solución paso a paso

#### Pseudocódigo
```
INICIO
    // Arrays de productos y precios
    DECLARAR productos[5] : STRING
    DECLARAR precios[5] : FLOAT
    
    productos[0] ← "Laptop"
    precios[0] ← 899.99
    
    productos[1] ← "Mouse"
    precios[1] ← 25.50
    
    productos[2] ← "Teclado"
    precios[2] ← 45.00
    
    productos[3] ← "Monitor"
    precios[3] ← 299.99
    
    productos[4] ← "Auriculares"
    precios[4] ← 79.99
    
    ESCRIBIR "=== PRODUCTOS ORIGINALES ==="
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR productos[i] + ": " + precios[i] + "€"
    FIN PARA
    
    // Ordenamiento burbuja (ascendente por precio)
    PARA i ← 0 HASTA 3 HACER
        PARA j ← 0 HASTA 3-i HACER
            SI precios[j] > precios[j+1] ENTONCES
                // Intercambiar precios
                tempPrecio ← precios[j]
                precios[j] ← precios[j+1]
                precios[j+1] ← tempPrecio
                
                // Intercambiar productos
                tempProducto ← productos[j]
                productos[j] ← productos[j+1]
                productos[j+1] ← tempProducto
            FIN SI
        FIN PARA
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "=== PRODUCTOS ORDENADOS POR PRECIO ==="
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR productos[i] + ": " + precios[i] + "€"
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Producto más barato: " + productos[0] + " (" + precios[0] + "€)"
    ESCRIBIR "Producto más caro: " + productos[4] + " (" + precios[4] + "€)"
FIN
```

#### Ejemplo de ejecución
```
=== PRODUCTOS ORIGINALES ===
Laptop: 899.99€
Mouse: 25.50€
Teclado: 45.00€
Monitor: 299.99€
Auriculares: 79.99€

=== PRODUCTOS ORDENADOS POR PRECIO ===
Mouse: 25.50€
Teclado: 45.00€
Auriculares: 79.99€
Monitor: 299.99€
Laptop: 899.99€

Producto más barato: Mouse (25.50€)
Producto más caro: Laptop (899.99€)
```

---

## ✅ Ejemplo 6: Sistema de validación con bucle HACER-MIENTRAS

### Problema
Crear un sistema que valide una contraseña con máximo 3 intentos.

### Solución paso a paso

#### Pseudocódigo
```
INICIO
    contraseñaCorrecta ← "1234"
    contraseñaUsuario ← ""
    intentos ← 0
    maxIntentos ← 3
    accesoPermitido ← FALSO
    
    ESCRIBIR "=== SISTEMA DE ACCESO ==="
    ESCRIBIR "Tienes " + maxIntentos + " intentos para ingresar la contraseña"
    ESCRIBIR ""
    
    HACER
        intentos ← intentos + 1
        ESCRIBIR "Intento " + intentos + " de " + maxIntentos
        ESCRIBIR "Ingresa la contraseña:"
        LEER contraseñaUsuario
        
        SI contraseñaUsuario = contraseñaCorrecta ENTONCES
            accesoPermitido ← VERDADERO
            ESCRIBIR "¡Contraseña correcta! Acceso permitido."
        SINO
            ESCRIBIR "Contraseña incorrecta."
            SI intentos < maxIntentos ENTONCES
                ESCRIBIR "Intenta de nuevo."
            FIN SI
        FIN SI
        
        ESCRIBIR ""
    MIENTRAS accesoPermitido = FALSO Y intentos < maxIntentos
    
    SI accesoPermitido = FALSO ENTONCES
        ESCRIBIR "Acceso denegado. Demasiados intentos fallidos."
        ESCRIBIR "El sistema se bloqueará temporalmente."
    FIN SI
FIN
```

#### Ejemplo de ejecución (caso de éxito)
```
=== SISTEMA DE ACCESO ===
Tienes 3 intentos para ingresar la contraseña

Intento 1 de 3
Ingresa la contraseña: 1234
¡Contraseña correcta! Acceso permitido.
```

#### Ejemplo de ejecución (caso de fallo)
```
=== SISTEMA DE ACCESO ===
Tienes 3 intentos para ingresar la contraseña

Intento 1 de 3
Ingresa la contraseña: 1111
Contraseña incorrecta.
Intenta de nuevo.

Intento 2 de 3
Ingresa la contraseña: 2222
Contraseña incorrecta.
Intenta de nuevo.

Intento 3 de 3
Ingresa la contraseña: 3333
Contraseña incorrecta.

Acceso denegado. Demasiados intentos fallidos.
El sistema se bloqueará temporalmente.
```

---

## 🎯 Consejos para resolver ejercicios del Nivel 2

### 1. **Estructuras condicionales**
- Identifica todas las condiciones posibles
- Usa SI-SINO SI-ENTONCES para múltiples opciones
- Siempre incluye un caso por defecto

### 2. **Bucles MIENTRAS**
- Asegúrate de que la condición cambie dentro del bucle
- Evita bucles infinitos
- Usa contadores para limitar repeticiones

### 3. **Bucles PARA**
- Ideal cuando conoces el número exacto de repeticiones
- Usa índices apropiados (0 a n-1 o 1 a n)
- Considera incrementos/decrementos personalizados

### 4. **Arrays**
- Inicializa correctamente los índices
- Usa bucles PARA para recorrer arrays
- Mantén sincronizados arrays relacionados

### 5. **Algoritmos de ordenamiento**
- Implementa correctamente el intercambio de elementos
- Considera arrays relacionados (productos y precios)
- Prueba con diferentes tamaños de datos

---

## ➡️ Siguiente paso

Ahora que has visto estos ejemplos resueltos, es tu turno de practicar con los [ejercicios propuestos](ejercicios-practica.md). ¡No olvides revisar las [soluciones paso a paso](soluciones-ejercicios.md) cuando termines!

**¡Recuerda**: La práctica constante es clave para dominar las estructuras de control y algoritmos. ¡Sigue practicando! 💪


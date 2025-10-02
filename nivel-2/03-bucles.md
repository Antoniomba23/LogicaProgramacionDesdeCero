# 🚀 Lección 3: Bucles (MIENTRAS - HACER-MIENTRAS)

## 📖 Concepto

Los **bucles** (o ciclos) nos permiten **repetir** una o más acciones múltiples veces. Es como enseñarle al programa a hacer la misma tarea una y otra vez hasta que se cumpla una condición específica.

## 🎯 Objetivos de esta lección

Al final de esta lección serás capaz de:
- Entender qué son los bucles y cuándo usarlos
- Usar la estructura MIENTRAS
- Usar la estructura HACER-MIENTRAS
- Evitar bucles infinitos
- Crear programas que repitan acciones

## 🔄 Estructura MIENTRAS

### Sintaxis
```
MIENTRAS condición HACER
    // Código que se repite mientras la condición sea VERDADERA
    acciones
FIN MIENTRAS
```

### ¿Cómo funciona?
1. **Evalúa la condición** antes de ejecutar
2. **Si es VERDADERA**: ejecuta el código y vuelve a evaluar
3. **Si es FALSA**: sale del bucle y continúa
4. **Importante**: La condición debe cambiar dentro del bucle

## 🎯 Ejemplo básico: Contador ascendente

### Problema
Mostrar los números del 1 al 5.

### Pseudocódigo
```
INICIO
    contador ← 1
    MIENTRAS contador <= 5 HACER
        ESCRIBIR "Número: " + contador
        contador ← contador + 1
    FIN MIENTRAS
    ESCRIBIR "Fin del conteo"
FIN
```

### Diagrama de flujo
```
    ┌─────┐
    │INICIO│
    └──┬──┘
       │
    ┌──▼──┐
    │contador│
    │← 1   │
    └──┬──┘
       │
    ┌──▼─────────┐
    │¿contador <=│
    │5?         │
    └──┬─────┬───┘
       │SÍ   │NO
       │     │
   ┌───▼──┐  ┌──▼──┐
   │ESCRIBIR│  │FIN  │
   │contador│  │MIENTRAS│
   └───┬──┘  └──┬──┘
       │        │
   ┌───▼──┐     │
   │contador│     │
   │← contador│   │
   │+ 1    │     │
   └───┬──┘     │
       │        │
       └──┬─────┘
          │
       ┌──▼──┐
       │ FIN │
       └─────┘
```

### Ejemplo de ejecución
```
Número: 1
Número: 2
Número: 3
Número: 4
Número: 5
Fin del conteo
```

## 🧮 Ejemplo: Suma de números

### Problema
Sumar números ingresados por el usuario hasta que ingrese 0.

### Pseudocódigo
```
INICIO
    suma ← 0
    ESCRIBIR "Ingresa números para sumar (0 para terminar):"
    LEER numero
    MIENTRAS numero ≠ 0 HACER
        suma ← suma + numero
        ESCRIBIR "Suma actual: " + suma
        ESCRIBIR "Ingresa otro número (0 para terminar):"
        LEER numero
    FIN MIENTRAS
    ESCRIBIR "Suma total: " + suma
FIN
```

### Ejemplo de ejecución
```
Ingresa números para sumar (0 para terminar): 5
Suma actual: 5
Ingresa otro número (0 para terminar): 3
Suma actual: 8
Ingresa otro número (0 para terminar): 7
Suma actual: 15
Ingresa otro número (0 para terminar): 0
Suma total: 15
```

## 🔄 Estructura HACER-MIENTRAS

### Sintaxis
```
HACER
    // Código que se ejecuta al menos una vez
    acciones
MIENTRAS condición
```

### ¿Cuál es la diferencia?
- **MIENTRAS**: Evalúa la condición **antes** de ejecutar
- **HACER-MIENTRAS**: Evalúa la condición **después** de ejecutar (se ejecuta al menos una vez)

## 🎯 Ejemplo: Validación de entrada

### Problema
Pedir al usuario que ingrese un número entre 1 y 10 hasta que sea válido.

### Pseudocódigo con MIENTRAS
```
INICIO
    ESCRIBIR "Ingresa un número entre 1 y 10:"
    LEER numero
    MIENTRAS numero < 1 O numero > 10 HACER
        ESCRIBIR "Número inválido. Ingresa un número entre 1 y 10:"
        LEER numero
    FIN MIENTRAS
    ESCRIBIR "¡Número válido! Ingresaste: " + numero
FIN
```

### Pseudocódigo con HACER-MIENTRAS
```
INICIO
    HACER
        ESCRIBIR "Ingresa un número entre 1 y 10:"
        LEER numero
        SI numero < 1 O numero > 10 ENTONCES
            ESCRIBIR "Número inválido. Intenta de nuevo."
        FIN SI
    MIENTRAS numero < 1 O numero > 10
    ESCRIBIR "¡Número válido! Ingresaste: " + numero
FIN
```

## 🎯 Ejemplo: Menú interactivo

### Problema
Crear un menú que se repita hasta que el usuario elija salir.

### Pseudocódigo
```
INICIO
    opcion ← ""
    MIENTRAS opcion ≠ "4" HACER
        ESCRIBIR ""
        ESCRIBIR "=== MENÚ PRINCIPAL ==="
        ESCRIBIR "1. Ver saludo"
        ESCRIBIR "2. Calcular suma"
        ESCRIBIR "3. Ver hora actual"
        ESCRIBIR "4. Salir"
        ESCRIBIR "Selecciona una opción:"
        LEER opcion
        
        SI opcion = "1" ENTONCES
            ESCRIBIR "¡Hola! Bienvenido al sistema"
        SINO SI opcion = "2" ENTONCES
            ESCRIBIR "Ingresa dos números:"
            LEER num1
            LEER num2
            suma ← num1 + num2
            ESCRIBIR "La suma es: " + suma
        SINO SI opcion = "3" ENTONCES
            ESCRIBIR "La hora actual es: 14:30"
        SINO SI opcion = "4" ENTONCES
            ESCRIBIR "¡Hasta luego!"
        SINO
            ESCRIBIR "Opción inválida. Intenta de nuevo."
        FIN SI
    FIN MIENTRAS
FIN
```

## 🎯 Ejemplo avanzado: Juego de adivinanza

### Problema
Crear un juego donde el usuario debe adivinar un número entre 1 y 100.

### Pseudocódigo
```
INICIO
    numeroSecreto ← 42  // Número fijo para este ejemplo
    intentos ← 0
    adivinado ← FALSO
    
    ESCRIBIR "¡Bienvenido al juego de adivinanza!"
    ESCRIBIR "He pensado en un número entre 1 y 100"
    ESCRIBIR "¿Puedes adivinarlo?"
    
    MIENTRAS adivinado = FALSO HACER
        ESCRIBIR "Ingresa tu número:"
        LEER numeroUsuario
        intentos ← intentos + 1
        
        SI numeroUsuario = numeroSecreto ENTONCES
            adivinado ← VERDADERO
            ESCRIBIR "¡Correcto! Has adivinado en " + intentos + " intentos"
        SINO SI numeroUsuario < numeroSecreto ENTONCES
            ESCRIBIR "El número es mayor. Intenta de nuevo."
        SINO
            ESCRIBIR "El número es menor. Intenta de nuevo."
        FIN SI
    FIN MIENTRAS
FIN
```

## ⚠️ Bucles infinitos: ¡Cuidado!

### ¿Qué es un bucle infinito?
Un bucle que **nunca termina** porque la condición nunca se vuelve FALSA.

### Ejemplos de bucles infinitos:

#### ❌ Condición que nunca cambia
```
contador ← 1
MIENTRAS contador <= 5 HACER
    ESCRIBIR "Número: " + contador
    // ¡Olvidamos incrementar contador!
FIN MIENTRAS
```

#### ❌ Condición siempre verdadera
```
MIENTRAS VERDADERO HACER
    ESCRIBIR "Este bucle nunca termina"
FIN MIENTRAS
```

#### ❌ Condición incorrecta
```
contador ← 10
MIENTRAS contador >= 1 HACER
    ESCRIBIR "Contador: " + contador
    contador ← contador + 1  // ¡Incrementa en lugar de decrementar!
FIN MIENTRAS
```

### ✅ Cómo evitar bucles infinitos:
1. **Asegúrate de que la condición cambie** dentro del bucle
2. **Verifica la lógica** de la condición
3. **Prueba con valores pequeños** primero
4. **Usa contadores** para limitar repeticiones

## 🎯 Ejemplo: Validación con límite de intentos

### Problema
Pedir contraseña con máximo 3 intentos.

### Pseudocódigo
```
INICIO
    contraseñaCorrecta ← "1234"
    contraseñaUsuario ← ""
    intentos ← 0
    maxIntentos ← 3
    accesoPermitido ← FALSO
    
    MIENTRAS intentos < maxIntentos Y accesoPermitido = FALSO HACER
        intentos ← intentos + 1
        ESCRIBIR "Intento " + intentos + " de " + maxIntentos
        ESCRIBIR "Ingresa la contraseña:"
        LEER contraseñaUsuario
        
        SI contraseñaUsuario = contraseñaCorrecta ENTONCES
            accesoPermitido ← VERDADERO
            ESCRIBIR "¡Acceso permitido!"
        SINO
            ESCRIBIR "Contraseña incorrecta"
            SI intentos < maxIntentos ENTONCES
                ESCRIBIR "Intenta de nuevo"
            FIN SI
        FIN SI
    FIN MIENTRAS
    
    SI accesoPermitido = FALSO ENTONCES
        ESCRIBIR "Acceso denegado. Demasiados intentos fallidos."
    FIN SI
FIN
```

## 🎯 Actividad práctica

### Ejercicio 1: Calculadora de promedio
Crea un programa que pida números hasta que se ingrese -1, luego calcule el promedio.

### Ejercicio 2: Factorial de un número
Haz un programa que calcule el factorial de un número usando un bucle MIENTRAS.

### Ejercicio 3: Tabla de multiplicar
Crea un programa que muestre la tabla de multiplicar de un número del 1 al 10.

## 🔍 Consejos para usar bucles efectivamente

### ✅ Mejores prácticas:
1. **Inicializa variables** antes del bucle
2. **Actualiza la condición** dentro del bucle
3. **Usa contadores** para controlar repeticiones
4. **Prueba casos límite** (0 repeticiones, 1 repetición)

### ❌ Errores comunes:
- Bucles infinitos
- No inicializar variables
- Condiciones mal escritas
- Olvidar actualizar contadores

## 📝 Ejemplo de programa completo

```
INICIO
    // Variables
    totalVentas ← 0
    numeroVentas ← 0
    venta ← 0
    continuar ← "S"
    
    ESCRIBIR "=== SISTEMA DE VENTAS ==="
    ESCRIBIR "Registra las ventas del día"
    ESCRIBIR ""
    
    MIENTRAS continuar = "S" HACER
        ESCRIBIR "Ingresa el monto de la venta:"
        LEER venta
        
        SI venta > 0 ENTONCES
            totalVentas ← totalVentas + venta
            numeroVentas ← numeroVentas + 1
            ESCRIBIR "Venta registrada: " + venta + "€"
        SINO
            ESCRIBIR "Monto inválido. Intenta de nuevo."
        FIN SI
        
        ESCRIBIR ""
        ESCRIBIR "¿Deseas registrar otra venta? (S/N):"
        LEER continuar
    FIN MIENTRAS
    
    ESCRIBIR ""
    ESCRIBIR "=== RESUMEN DEL DÍA ==="
    ESCRIBIR "Total de ventas: " + totalVentas + "€"
    ESCRIBIR "Número de ventas: " + numeroVentas
    SI numeroVentas > 0 ENTONCES
        promedio ← totalVentas / numeroVentas
        ESCRIBIR "Promedio por venta: " + promedio + "€"
    FIN SI
FIN
```

## ➡️ Siguiente lección

En la [próxima lección](04-bucles-contador.md) aprenderemos sobre **bucles con contador (PARA)**, que son más eficientes cuando sabemos exactamente cuántas veces queremos repetir algo.

---

📝 **Resumen**: Los bucles MIENTRAS y HACER-MIENTRAS permiten repetir acciones. MIENTRAS evalúa la condición antes, HACER-MIENTRAS evalúa después. Es crucial evitar bucles infinitos asegurándose de que la condición cambie dentro del bucle.


# 🔍 Soluciones paso a paso (Nivel 2)

Aquí encontrarás las **soluciones detalladas** de todos los ejercicios propuestos del Nivel 2. Cada solución incluye el análisis del problema, el pseudocódigo completo, y explicaciones paso a paso.

---

## 🟢 Soluciones - Ejercicios Básicos (Condicionales)

### ✅ Ejercicio 1: Calculadora de tarifas de taxi

#### Análisis del problema
- **Entrada**: Distancia en km
- **Procesamiento**: Aplicar tarifas según rangos de distancia
- **Salida**: Precio total del viaje

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE TARIFAS DE TAXI ==="
    ESCRIBIR "Ingresa la distancia del viaje (km):"
    LEER distancia
    
    SI distancia <= 5 ENTONCES
        precio ← 2 + (distancia * 0.5)
    SINO SI distancia <= 15 ENTONCES
        precio ← 4.5 + ((distancia - 5) * 0.8)
    SINO SI distancia <= 30 ENTONCES
        precio ← 12.5 + ((distancia - 15) * 0.6)
    SINO
        precio ← 21.5 + ((distancia - 30) * 0.4)
    FIN SI
    
    ESCRIBIR "Distancia: " + distancia + " km"
    ESCRIBIR "Precio total: " + precio + "€"
FIN
```

#### Ejemplo de ejecución
- **Distancia**: 12 km
- **Cálculo**: 4.5 + ((12-5) * 0.8) = 4.5 + (7 * 0.8) = 4.5 + 5.6 = 10.1€
- **Salida**: `Precio total: 10.1€`

---

### ✅ Ejercicio 2: Sistema de recomendación de películas

#### Análisis del problema
- **Entrada**: Edad y género preferido
- **Procesamiento**: Aplicar reglas de edad y género
- **Salida**: Categoría de películas recomendadas

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== SISTEMA DE RECOMENDACIÓN DE PELÍCULAS ==="
    ESCRIBIR "Ingresa tu edad:"
    LEER edad
    ESCRIBIR "Ingresa tu género preferido (ACCION/COMEDIA/DRAMA/TERROR):"
    LEER genero
    
    SI edad < 13 ENTONCES
        ESCRIBIR "Películas recomendadas: INFANTILES"
        ESCRIBIR "Géneros disponibles: Animación, Aventura familiar"
    SINO SI edad >= 13 Y edad < 18 ENTONCES
        ESCRIBIR "Películas recomendadas: ADOLESCENTES + INFANTILES"
        ESCRIBIR "Géneros disponibles: Acción ligera, Comedia, Animación"
    SINO
        ESCRIBIR "Películas recomendadas: TODAS LAS CATEGORÍAS"
        ESCRIBIR "Género seleccionado: " + genero
        SI genero = "TERROR" ENTONCES
            ESCRIBIR "⚠️ Contenido para mayores de 18 años"
        FIN SI
    FIN SI
FIN
```

---

### ✅ Ejercicio 3: Calculadora de IMC con categorías

#### Análisis del problema
- **Entrada**: Peso y altura
- **Procesamiento**: Calcular IMC y categorizar
- **Salida**: IMC y categoría

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE IMC ==="
    ESCRIBIR "Ingresa tu peso (kg):"
    LEER peso
    ESCRIBIR "Ingresa tu altura (m):"
    LEER altura
    
    imc ← peso / (altura * altura)
    
    SI imc < 18.5 ENTONCES
        categoria ← "BAJO PESO"
    SINO SI imc < 25 ENTONCES
        categoria ← "PESO NORMAL"
    SINO SI imc < 30 ENTONCES
        categoria ← "SOBREPESO"
    SINO
        categoria ← "OBESIDAD"
    FIN SI
    
    ESCRIBIR "Tu IMC es: " + imc
    ESCRIBIR "Categoría: " + categoria
FIN
```

---

## 🟡 Soluciones - Ejercicios Intermedios (Bucles)

### ✅ Ejercicio 4: Contador de números pares e impares

#### Análisis del problema
- **Entrada**: Números enteros hasta ingresar 0
- **Procesamiento**: Contar pares e impares usando bucle MIENTRAS
- **Salida**: Cantidades de pares, impares y total

#### Pseudocódigo
```
INICIO
    numero ← 1  // Inicializar con valor diferente a 0
    pares ← 0
    impares ← 0
    total ← 0
    
    ESCRIBIR "=== CONTADOR DE NÚMEROS ==="
    ESCRIBIR "Ingresa números enteros (0 para terminar):"
    
    MIENTRAS numero ≠ 0 HACER
        ESCRIBIR "Número:"
        LEER numero
        
        SI numero ≠ 0 ENTONCES
            total ← total + 1
            SI numero % 2 = 0 ENTONCES
                pares ← pares + 1
                ESCRIBIR "Par"
            SINO
                impares ← impares + 1
                ESCRIBIR "Impar"
            FIN SI
        FIN SI
    FIN MIENTRAS
    
    ESCRIBIR ""
    ESCRIBIR "=== RESUMEN ==="
    ESCRIBIR "Total de números: " + total
    ESCRIBIR "Números pares: " + pares
    ESCRIBIR "Números impares: " + impares
FIN
```

---

### ✅ Ejercicio 5: Generador de secuencia Fibonacci

#### Análisis del problema
- **Entrada**: Número de términos a mostrar
- **Procesamiento**: Generar secuencia Fibonacci usando bucle PARA
- **Salida**: Secuencia completa

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== GENERADOR DE SECUENCIA FIBONACCI ==="
    ESCRIBIR "Ingresa cuántos términos mostrar:"
    LEER n
    
    SI n >= 1 ENTONCES
        ESCRIBIR "Secuencia Fibonacci:"
        
        SI n = 1 ENTONCES
            ESCRIBIR "0"
        SINO SI n = 2 ENTONCES
            ESCRIBIR "0, 1"
        SINO
            anterior ← 0
            actual ← 1
            ESCRIBIR "0, 1"
            
            PARA i ← 3 HASTA n HACER
                siguiente ← anterior + actual
                ESCRIBIR ", " + siguiente
                anterior ← actual
                actual ← siguiente
            FIN PARA
        FIN SI
    SINO
        ESCRIBIR "Debes ingresar al menos 1 término"
    FIN SI
FIN
```

#### Ejemplo de ejecución (n=8)
```
Secuencia Fibonacci:
0, 1, 1, 2, 3, 5, 8, 13
```

---

### ✅ Ejercicio 6: Juego de adivinanza mejorado

#### Análisis del problema
- **Entrada**: Números del 1 al 100 (máximo 7 intentos)
- **Procesamiento**: Comparar con número secreto y dar pistas
- **Salida**: Resultado del juego

#### Pseudocódigo
```
INICIO
    numeroSecreto ← 42  // Número fijo para este ejemplo
    intentos ← 0
    maxIntentos ← 7
    adivinado ← FALSO
    
    ESCRIBIR "=== JUEGO DE ADIVINANZA MEJORADO ==="
    ESCRIBIR "He pensado en un número entre 1 y 100"
    ESCRIBIR "Tienes " + maxIntentos + " intentos"
    ESCRIBIR "Pistas: MUY BAJO, BAJO, ALTO, MUY ALTO"
    ESCRIBIR ""
    
    MIENTRAS intentos < maxIntentos Y adivinado = FALSO HACER
        intentos ← intentos + 1
        intentosRestantes ← maxIntentos - intentos
        
        ESCRIBIR "Intento " + intentos + " de " + maxIntentos + " (Quedan " + intentosRestantes + "):"
        LEER numeroUsuario
        
        SI numeroUsuario = numeroSecreto ENTONCES
            adivinado ← VERDADERO
            ESCRIBIR "¡Correcto! Has adivinado en " + intentos + " intentos"
        SINO SI numeroUsuario < numeroSecreto - 20 ENTONCES
            ESCRIBIR "MUY BAJO"
        SINO SI numeroUsuario < numeroSecreto ENTONCES
            ESCRIBIR "BAJO"
        SINO SI numeroUsuario > numeroSecreto + 20 ENTONCES
            ESCRIBIR "MUY ALTO"
        SINO
            ESCRIBIR "ALTO"
        FIN SI
        
        ESCRIBIR ""
    FIN MIENTRAS
    
    SI adivinado = FALSO ENTONCES
        ESCRIBIR "¡Se acabaron los intentos!"
        ESCRIBIR "El número era: " + numeroSecreto
    FIN SI
FIN
```

---

### ✅ Ejercicio 7: Calculadora de promedio con validación

#### Análisis del problema
- **Entrada**: Cantidad de notas y valores (0-10)
- **Procesamiento**: Validar y calcular promedio
- **Salida**: Promedio y estado

#### Pseudocódigo
```
INICIO
    ESCRIBIR "=== CALCULADORA DE PROMEDIO CON VALIDACIÓN ==="
    ESCRIBIR "Ingresa la cantidad de notas:"
    LEER cantidadNotas
    
    SI cantidadNotas > 0 ENTONCES
        suma ← 0
        notasValidas ← 0
        
        ESCRIBIR "Ingresa las notas (0-10):"
        
        PARA i ← 1 HASTA cantidadNotas HACER
            ESCRIBIR "Nota " + i + ":"
            LEER nota
            
            SI nota >= 0 Y nota <= 10 ENTONCES
                suma ← suma + nota
                notasValidas ← notasValidas + 1
                ESCRIBIR "Nota válida: " + nota
            SINO
                ESCRIBIR "Nota inválida. Debe estar entre 0 y 10"
            FIN SI
        FIN PARA
        
        SI notasValidas > 0 ENTONCES
            promedio ← suma / notasValidas
            
            ESCRIBIR ""
            ESCRIBIR "=== RESULTADO ==="
            ESCRIBIR "Notas válidas ingresadas: " + notasValidas
            ESCRIBIR "Promedio: " + promedio
            
            SI promedio >= 7 ENTONCES
                ESCRIBIR "Estado: ✅ APROBADO"
            SINO
                ESCRIBIR "Estado: ❌ REPROBADO"
            FIN SI
        SINO
            ESCRIBIR "No se ingresaron notas válidas"
        FIN SI
    SINO
        ESCRIBIR "Debes ingresar al menos 1 nota"
    FIN SI
FIN
```

---

## 🔴 Soluciones - Ejercicios Avanzados (Arrays)

### ✅ Ejercicio 8: Array de temperaturas

#### Análisis del problema
- **Entrada**: 7 temperaturas
- **Procesamiento**: Calcular estadísticas usando arrays
- **Salida**: Estadísticas completas

#### Pseudocódigo
```
INICIO
    DECLARAR temperaturas[7] : FLOAT
    
    ESCRIBIR "=== REGISTRO DE TEMPERATURAS SEMANALES ==="
    ESCRIBIR "Ingresa las temperaturas de los 7 días:"
    
    // Ingresar temperaturas
    PARA i ← 0 HASTA 6 HACER
        ESCRIBIR "Día " + (i+1) + ":"
        LEER temperaturas[i]
    FIN PARA
    
    // Calcular estadísticas
    mayor ← temperaturas[0]
    menor ← temperaturas[0]
    suma ← 0
    diasCalurosos ← 0
    
    PARA i ← 0 HASTA 6 HACER
        suma ← suma + temperaturas[i]
        
        SI temperaturas[i] > mayor ENTONCES
            mayor ← temperaturas[i]
        FIN SI
        
        SI temperaturas[i] < menor ENTONCES
            menor ← temperaturas[i]
        FIN SI
        
        SI temperaturas[i] > 25 ENTONCES
            diasCalurosos ← diasCalurosos + 1
        FIN SI
    FIN PARA
    
    promedio ← suma / 7
    
    // Mostrar resultados
    ESCRIBIR ""
    ESCRIBIR "=== ESTADÍSTICAS SEMANALES ==="
    ESCRIBIR "Temperaturas registradas:"
    PARA i ← 0 HASTA 6 HACER
        ESCRIBIR "Día " + (i+1) + ": " + temperaturas[i] + "°C"
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Temperatura máxima: " + mayor + "°C"
    ESCRIBIR "Temperatura mínima: " + menor + "°C"
    ESCRIBIR "Temperatura promedio: " + promedio + "°C"
    ESCRIBIR "Días con temperatura > 25°C: " + diasCalurosos
FIN
```

---

### ✅ Ejercicio 9: Búsqueda en array de productos

#### Análisis del problema
- **Entrada**: Array de productos y búsqueda
- **Procesamiento**: Buscar productos y calcular total
- **Salida**: Resultados de búsqueda

#### Pseudocódigo
```
INICIO
    DECLARAR productos[5] : STRING
    DECLARAR precios[5] : FLOAT
    
    // Llenar inventario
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
    
    ESCRIBIR "=== BÚSQUEDA EN INVENTARIO ==="
    ESCRIBIR "Inventario disponible:"
    PARA i ← 0 HASTA 4 HACER
        ESCRIBIR "- " + productos[i] + ": " + precios[i] + "€"
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Ingresa el nombre del producto a buscar:"
    LEER productoBuscado
    
    encontrado ← FALSO
    precioTotal ← 0
    productosEncontrados ← 0
    
    ESCRIBIR ""
    ESCRIBIR "Resultados de búsqueda:"
    
    PARA i ← 0 HASTA 4 HACER
        // Búsqueda parcial (contiene el texto)
        SI CONTIENE(productos[i], productoBuscado) ENTONCES
            encontrado ← VERDADERO
            productosEncontrados ← productosEncontrados + 1
            precioTotal ← precioTotal + precios[i]
            ESCRIBIR "✓ " + productos[i] + ": " + precios[i] + "€"
        FIN SI
    FIN PARA
    
    SI encontrado = VERDADERO ENTONCES
        ESCRIBIR ""
        ESCRIBIR "Productos encontrados: " + productosEncontrados
        ESCRIBIR "Precio total: " + precioTotal + "€"
    SINO
        ESCRIBIR "No se encontraron productos con ese nombre"
    FIN SI
FIN
```

---

### ✅ Ejercicio 10: Ordenamiento de estudiantes por promedio

#### Análisis del problema
- **Entrada**: Arrays de nombres y promedios
- **Procesamiento**: Ordenar por promedio usando algoritmo burbuja
- **Salida**: Ranking ordenado

#### Pseudocódigo
```
INICIO
    DECLARAR nombres[6] : STRING
    DECLARAR promedios[6] : FLOAT
    
    // Datos de estudiantes
    nombres[0] ← "Ana García"
    promedios[0] ← 8.5
    
    nombres[1] ← "Carlos López"
    promedios[1] ← 7.2
    
    nombres[2] ← "María Rodríguez"
    promedios[2] ← 9.1
    
    nombres[3] ← "Luis Martínez"
    promedios[3] ← 6.8
    
    nombres[4] ← "Sofia González"
    promedios[4] ← 8.9
    
    nombres[5] ← "Diego Pérez"
    promedios[5] ← 7.5
    
    ESCRIBIR "=== RANKING DE ESTUDIANTES ==="
    ESCRIBIR "Promedios originales:"
    PARA i ← 0 HASTA 5 HACER
        ESCRIBIR nombres[i] + ": " + promedios[i]
    FIN PARA
    
    // Ordenamiento burbuja (descendente)
    PARA i ← 0 HASTA 4 HACER
        PARA j ← 0 HASTA 4-i HACER
            SI promedios[j] < promedios[j+1] ENTONCES
                // Intercambiar promedios
                tempPromedio ← promedios[j]
                promedios[j] ← promedios[j+1]
                promedios[j+1] ← tempPromedio
                
                // Intercambiar nombres
                tempNombre ← nombres[j]
                nombres[j] ← nombres[j+1]
                nombres[j+1] ← tempNombre
            FIN SI
        FIN PARA
    FIN PARA
    
    // Calcular promedio general
    sumaTotal ← 0
    PARA i ← 0 HASTA 5 HACER
        sumaTotal ← sumaTotal + promedios[i]
    FIN PARA
    promedioGeneral ← sumaTotal / 6
    
    ESCRIBIR ""
    ESCRIBIR "=== RANKING FINAL ==="
    PARA i ← 0 HASTA 5 HACER
        posicion ← i + 1
        ESCRIBIR posicion + "° lugar: " + nombres[i] + " - " + promedios[i]
    FIN PARA
    
    ESCRIBIR ""
    ESCRIBIR "Promedio general del grupo: " + promedioGeneral
FIN
```

---

## 🎯 Soluciones - Proyectos Integradores

### ✅ Proyecto 1: Sistema de gestión de biblioteca

#### Pseudocódigo
```
INICIO
    DECLARAR titulos[10] : STRING
    DECLARAR autores[10] : STRING
    DECLARAR anios[10] : INTEGER
    cantidadLibros ← 0
    opcion ← ""
    
    ESCRIBIR "=== SISTEMA DE GESTIÓN DE BIBLIOTECA ==="
    
    MIENTRAS opcion ≠ "5" HACER
        ESCRIBIR ""
        ESCRIBIR "1. Agregar libro"
        ESCRIBIR "2. Buscar libro por título"
        ESCRIBIR "3. Mostrar todos los libros"
        ESCRIBIR "4. Ordenar libros por año"
        ESCRIBIR "5. Salir"
        ESCRIBIR ""
        ESCRIBIR "Selecciona una opción:"
        LEER opcion
        
        SI opcion = "1" ENTONCES
            SI cantidadLibros < 10 ENTONCES
                ESCRIBIR "Título del libro:"
                LEER titulos[cantidadLibros]
                ESCRIBIR "Autor del libro:"
                LEER autores[cantidadLibros]
                ESCRIBIR "Año de publicación:"
                LEER anios[cantidadLibros]
                cantidadLibros ← cantidadLibros + 1
                ESCRIBIR "Libro agregado exitosamente"
            SINO
                ESCRIBIR "Biblioteca llena (máximo 10 libros)"
            FIN SI
            
        SINO SI opcion = "2" ENTONCES
            ESCRIBIR "Ingresa el título a buscar:"
            LEER tituloBuscado
            
            encontrado ← FALSO
            PARA i ← 0 HASTA cantidadLibros-1 HACER
                SI titulos[i] = tituloBuscado ENTONCES
                    encontrado ← VERDADERO
                    ESCRIBIR "Libro encontrado:"
                    ESCRIBIR "Título: " + titulos[i]
                    ESCRIBIR "Autor: " + autores[i]
                    ESCRIBIR "Año: " + anios[i]
                FIN SI
            FIN PARA
            
            SI encontrado = FALSO ENTONCES
                ESCRIBIR "Libro no encontrado"
            FIN SI
            
        SINO SI opcion = "3" ENTONCES
            ESCRIBIR "=== CATÁLOGO COMPLETO ==="
            SI cantidadLibros > 0 ENTONCES
                PARA i ← 0 HASTA cantidadLibros-1 HACER
                    ESCRIBIR (i+1) + ". " + titulos[i] + " - " + autores[i] + " (" + anios[i] + ")"
                FIN PARA
            SINO
                ESCRIBIR "No hay libros en la biblioteca"
            FIN SI
            
        SINO SI opcion = "4" ENTONCES
            SI cantidadLibros > 1 ENTONCES
                // Ordenamiento burbuja por año (ascendente)
                PARA i ← 0 HASTA cantidadLibros-2 HACER
                    PARA j ← 0 HASTA cantidadLibros-2-i HACER
                        SI anios[j] > anios[j+1] ENTONCES
                            // Intercambiar años
                            tempAnio ← anios[j]
                            anios[j] ← anios[j+1]
                            anios[j+1] ← tempAnio
                            
                            // Intercambiar títulos
                            tempTitulo ← titulos[j]
                            titulos[j] ← titulos[j+1]
                            titulos[j+1] ← tempTitulo
                            
                            // Intercambiar autores
                            tempAutor ← autores[j]
                            autores[j] ← autores[j+1]
                            autores[j+1] ← tempAutor
                        FIN SI
                    FIN PARA
                FIN PARA
                
                ESCRIBIR "Libros ordenados por año:"
                PARA i ← 0 HASTA cantidadLibros-1 HACER
                    ESCRIBIR anios[i] + " - " + titulos[i] + " (" + autores[i] + ")"
                FIN PARA
            SINO
                ESCRIBIR "Se necesitan al menos 2 libros para ordenar"
            FIN SI
            
        SINO SI opcion = "5" ENTONCES
            ESCRIBIR "¡Gracias por usar el sistema de biblioteca!"
        SINO
            ESCRIBIR "Opción inválida. Intenta de nuevo."
        FIN SI
    FIN MIENTRAS
FIN
```

---

## 💡 Consejos adicionales de las soluciones

### 1. **Estructuras condicionales complejas**
- Usa SI-SINO SI para múltiples opciones
- Siempre incluye casos por defecto
- Verifica la lógica con ejemplos

### 2. **Bucles eficientes**
- MIENTRAS para condiciones complejas
- PARA para repeticiones conocidas
- Evita bucles infinitos

### 3. **Arrays y algoritmos**
- Mantén sincronizados arrays relacionados
- Implementa correctamente el intercambio en ordenamiento
- Usa índices apropiados (0 a n-1)

### 4. **Validación de entrada**
- Siempre valida datos del usuario
- Proporciona mensajes de error claros
- Maneja casos límite

### 5. **Programas modulares**
- Usa menús para organizar funcionalidades
- Separa lógica de presentación
- Mantén el código legible

---

## 🏆 ¡Felicidades!

Si has llegado hasta aquí, has completado exitosamente el **Nivel 2 - Estructuras de Control**. Has aprendido:

- ✅ Estructuras condicionales simples y múltiples
- ✅ Bucles MIENTRAS, HACER-MIENTRAS y PARA
- ✅ Manejo de arrays y listas
- ✅ Algoritmos de búsqueda y ordenamiento
- ✅ Programas interactivos y modulares

**¡Estás listo para continuar con el Nivel 3 - Programación Avanzada!** 🚀

En el próximo nivel aprenderás sobre:
- Funciones y procedimientos
- Recursión
- Estructuras de datos avanzadas
- Algoritmos más complejos
- Optimización de código

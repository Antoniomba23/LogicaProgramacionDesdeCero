# 🔍 Soluciones paso a paso (Nivel 3)

Aquí encontrarás las **soluciones detalladas** de todos los ejercicios propuestos del Nivel 3. Cada solución incluye el análisis del problema, el pseudocódigo completo, análisis de complejidad y explicaciones paso a paso.

---

## 🟢 Soluciones - Ejercicios Básicos (Funciones)

### ✅ Ejercicio 1: Biblioteca de funciones matemáticas

#### Análisis del problema
- **Entrada**: Números y operación a realizar
- **Procesamiento**: Aplicar función matemática correspondiente
- **Salida**: Resultado de la operación

#### Pseudocódigo
```
FUNCIÓN factorialIterativo(n) : INTEGER
    SI n < 0 ENTONCES
        RETORNAR -1  // Error
    FIN SI
    
    resultado ← 1
    PARA i ← 1 HASTA n HACER
        resultado ← resultado * i
    FIN PARA
    RETORNAR resultado
FIN FUNCIÓN

FUNCIÓN factorialRecursivo(n) : INTEGER
    SI n < 0 ENTONCES
        RETORNAR -1  // Error
    FIN SI
    
    SI n <= 1 ENTONCES
        RETORNAR 1
    SINO
        RETORNAR n * factorialRecursivo(n-1)
    FIN SI
FIN FUNCIÓN

FUNCIÓN mcd(a, b) : INTEGER
    MIENTRAS b ≠ 0 HACER
        temp ← b
        b ← a % b
        a ← temp
    FIN MIENTRAS
    RETORNAR a
FIN FUNCIÓN

FUNCIÓN esPrimo(n) : BOOLEAN
    SI n < 2 ENTONCES
        RETORNAR FALSO
    FIN SI
    
    PARA i ← 2 HASTA n-1 HACER
        SI n % i = 0 ENTONCES
            RETORNAR FALSO
        FIN SI
    FIN PARA
    RETORNAR VERDADERO
FIN FUNCIÓN

FUNCIÓN potencia(base, exponente) : FLOAT
    SI exponente = 0 ENTONCES
        RETORNAR 1
    FIN SI
    
    resultado ← 1
    PARA i ← 1 HASTA exponente HACER
        resultado ← resultado * base
    FIN PARA
    RETORNAR resultado
FIN FUNCIÓN

INICIO
    opcion ← ""
    
    MIENTRAS opcion ≠ "6" HACER
        ESCRIBIR "=== BIBLIOTECA DE FUNCIONES MATEMÁTICAS ==="
        ESCRIBIR "1. Factorial (iterativo)"
        ESCRIBIR "2. Factorial (recursivo)"
        ESCRIBIR "3. MCD"
        ESCRIBIR "4. Número primo"
        ESCRIBIR "5. Potencia"
        ESCRIBIR "6. Salir"
        ESCRIBIR "Selecciona una opción:"
        LEER opcion
        
        SI opcion = "1" ENTONCES
            ESCRIBIR "Ingresa un número:"
            LEER numero
            resultado ← factorialIterativo(numero)
            SI resultado = -1 ENTONCES
                ESCRIBIR "Error: No se puede calcular factorial de números negativos"
            SINO
                ESCRIBIR numero + "! = " + resultado
            FIN SI
            
        SINO SI opcion = "2" ENTONCES
            ESCRIBIR "Ingresa un número:"
            LEER numero
            resultado ← factorialRecursivo(numero)
            SI resultado = -1 ENTONCES
                ESCRIBIR "Error: No se puede calcular factorial de números negativos"
            SINO
                ESCRIBIR numero + "! = " + resultado
            FIN SI
            
        SINO SI opcion = "3" ENTONCES
            ESCRIBIR "Ingresa dos números:"
            LEER num1
            LEER num2
            resultado ← mcd(num1, num2)
            ESCRIBIR "MCD(" + num1 + ", " + num2 + ") = " + resultado
            
        SINO SI opcion = "4" ENTONCES
            ESCRIBIR "Ingresa un número:"
            LEER numero
            SI esPrimo(numero) ENTONCES
                ESCRIBIR numero + " es primo"
            SINO
                ESCRIBIR numero + " no es primo"
            FIN SI
            
        SINO SI opcion = "5" ENTONCES
            ESCRIBIR "Ingresa la base:"
            LEER base
            ESCRIBIR "Ingresa el exponente:"
            LEER exponente
            resultado ← potencia(base, exponente)
            ESCRIBIR base + "^" + exponente + " = " + resultado
        FIN SI
    FIN MIENTRAS
FIN
```

#### Análisis de complejidad:
- **Factorial iterativo**: O(n) tiempo, O(1) espacio
- **Factorial recursivo**: O(n) tiempo, O(n) espacio
- **MCD**: O(log min(a,b)) tiempo, O(1) espacio
- **Es primo**: O(n) tiempo, O(1) espacio
- **Potencia**: O(exponente) tiempo, O(1) espacio

---

### ✅ Ejercicio 2: Sistema de validación modular

#### Pseudocódigo
```
FUNCIÓN validarEmail(email) : BOOLEAN
    SI email CONTIENE "@" Y email CONTIENE "." ENTONCES
        RETORNAR VERDADERO
    SINO
        RETORNAR FALSO
    FIN SI
FIN FUNCIÓN

FUNCIÓN validarTelefono(telefono) : BOOLEAN
    SI LONGITUD(telefono) = 10 Y telefono SOLO_CONTIENE_NUMEROS ENTONCES
        RETORNAR VERDADERO
    SINO
        RETORNAR FALSO
    FIN SI
FIN FUNCIÓN

FUNCIÓN validarEdad(edad) : BOOLEAN
    SI edad >= 0 Y edad <= 120 ENTONCES
        RETORNAR VERDADERO
    SINO
        RETORNAR FALSO
    FIN SI
FIN FUNCIÓN

FUNCIÓN validarContraseña(contraseña) : BOOLEAN
    SI LONGITUD(contraseña) < 8 ENTONCES
        RETORNAR FALSO
    FIN SI
    
    tieneMayuscula ← FALSO
    tieneNumero ← FALSO
    
    PARA i ← 0 HASTA LONGITUD(contraseña)-1 HACER
        caracter ← OBTENER_CARACTER(contraseña, i)
        SI caracter >= "A" Y caracter <= "Z" ENTONCES
            tieneMayuscula ← VERDADERO
        FIN SI
        SI caracter >= "0" Y caracter <= "9" ENTONCES
            tieneNumero ← VERDADERO
        FIN SI
    FIN PARA
    
    RETORNAR tieneMayuscula Y tieneNumero
FIN FUNCIÓN

PROCEDIMIENTO mostrarResultadoValidacion(campo, esValido)
    SI esValido ENTONCES
        ESCRIBIR campo + ": ✅ Válido"
    SINO
        ESCRIBIR campo + ": ❌ Inválido"
    FIN SI
FIN PROCEDIMIENTO

INICIO
    ESCRIBIR "=== SISTEMA DE VALIDACIÓN ==="
    
    ESCRIBIR "Ingresa tu email:"
    LEER email
    mostrarResultadoValidacion("Email", validarEmail(email))
    
    ESCRIBIR "Ingresa tu teléfono:"
    LEER telefono
    mostrarResultadoValidacion("Teléfono", validarTelefono(telefono))
    
    ESCRIBIR "Ingresa tu edad:"
    LEER edad
    mostrarResultadoValidacion("Edad", validarEdad(edad))
    
    ESCRIBIR "Ingresa tu contraseña:"
    LEER contraseña
    mostrarResultadoValidacion("Contraseña", validarContraseña(contraseña))
FIN
```

---

## 🟡 Soluciones - Ejercicios Intermedios (Recursión)

### ✅ Ejercicio 4: Torres de Hanoi interactivo

#### Pseudocódigo
```
DECLARAR torreA[10] : INTEGER
DECLARAR torreB[10] : INTEGER
DECLARAR torreC[10] : INTEGER
DECLARAR topeA : INTEGER
DECLARAR topeB : INTEGER
DECLARAR topeC : INTEGER
movimientos ← 0

PROCEDIMIENTO inicializarTorres(discos)
    topeA ← discos - 1
    topeB ← -1
    topeC ← -1
    
    PARA i ← 0 HASTA discos-1 HACER
        torreA[i] ← discos - i
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO mostrarTorres()
    ESCRIBIR "=== ESTADO DE LAS TORRES ==="
    ESCRIBIR "Torre A:"
    PARA i ← topeA HASTA 0 PASO -1 HACER
        ESCRIBIR "  " + torreA[i]
    FIN PARA
    SI topeA = -1 ENTONCES
        ESCRIBIR "  (vacía)"
    FIN SI
    
    ESCRIBIR "Torre B:"
    PARA i ← topeB HASTA 0 PASO -1 HACER
        ESCRIBIR "  " + torreB[i]
    FIN PARA
    SI topeB = -1 ENTONCES
        ESCRIBIR "  (vacía)"
    FIN SI
    
    ESCRIBIR "Torre C:"
    PARA i ← topeC HASTA 0 PASO -1 HACER
        ESCRIBIR "  " + torreC[i]
    FIN PARA
    SI topeC = -1 ENTONCES
        ESCRIBIR "  (vacía)"
    FIN SI
    ESCRIBIR "Movimientos realizados: " + movimientos
    ESCRIBIR "=========================="
FIN PROCEDIMIENTO

PROCEDIMIENTO moverDisco(desde, hacia)
    SI desde = "A" Y hacia = "B" ENTONCES
        SI topeA >= 0 ENTONCES
            topeB ← topeB + 1
            torreB[topeB] ← torreA[topeA]
            topeA ← topeA - 1
            movimientos ← movimientos + 1
            ESCRIBIR "Movimiento: " + torreB[topeB] + " de A a B"
        FIN SI
    // Similar para otros movimientos...
FIN PROCEDIMIENTO

PROCEDIMIENTO hanoiRecursivo(discos, origen, destino, auxiliar)
    SI discos = 1 ENTONCES
        moverDisco(origen, destino)
        mostrarTorres()
    SINO
        hanoiRecursivo(discos-1, origen, auxiliar, destino)
        moverDisco(origen, destino)
        mostrarTorres()
        hanoiRecursivo(discos-1, auxiliar, destino, origen)
    FIN SI
FIN PROCEDIMIENTO

INICIO
    ESCRIBIR "=== TORRES DE HANOI INTERACTIVO ==="
    ESCRIBIR "Ingresa el número de discos (1-10):"
    LEER discos
    
    SI discos >= 1 Y discos <= 10 ENTONCES
        inicializarTorres(discos)
        ESCRIBIR "Estado inicial:"
        mostrarTorres()
        
        ESCRIBIR "Resolviendo automáticamente..."
        hanoiRecursivo(discos, "A", "C", "B")
        
        ESCRIBIR "¡Completado! Total de movimientos: " + movimientos
    SINO
        ESCRIBIR "Número de discos inválido"
    FIN SI
FIN
```

#### Análisis de complejidad:
- **Tiempo**: O(2ⁿ) - donde n es el número de discos
- **Espacio**: O(n) - altura de la pila de recursión
- **Movimientos**: 2ⁿ - 1 (fórmula matemática)

---

### ✅ Ejercicio 5: Generador de permutaciones

#### Pseudocódigo
```
PROCEDIMIENTO intercambiar(array, i, j)
    temp ← array[i]
    array[i] ← array[j]
    array[j] ← temp
FIN PROCEDIMIENTO

PROCEDIMIENTO mostrarPermutacion(array, tamaño)
    PARA i ← 0 HASTA tamaño-1 HACER
        ESCRIBIR array[i] + " " SIN_SALTO_LINEA
    FIN PARA
    ESCRIBIR ""
FIN PROCEDIMIENTO

PROCEDIMIENTO generarPermutaciones(array, inicio, fin)
    SI inicio = fin ENTONCES
        mostrarPermutacion(array, fin+1)
    SINO
        PARA i ← inicio HASTA fin HACER
            intercambiar(array, inicio, i)
            generarPermutaciones(array, inicio+1, fin)
            intercambiar(array, inicio, i)  // Backtrack
        FIN PARA
    FIN SI
FIN PROCEDIMIENTO

INICIO
    DECLARAR numeros[5] : INTEGER
    numeros[0] ← 1
    numeros[1] ← 2
    numeros[2] ← 3
    numeros[3] ← 4
    numeros[4] ← 5
    
    ESCRIBIR "=== GENERADOR DE PERMUTACIONES ==="
    ESCRIBIR "Array original:"
    mostrarPermutacion(numeros, 5)
    
    ESCRIBIR "Todas las permutaciones:"
    generarPermutaciones(numeros, 0, 4)
    
    ESCRIBIR "Total de permutaciones: 5! = 120"
FIN
```

---

## 🔴 Soluciones - Ejercicios Avanzados (Algoritmos)

### ✅ Ejercicio 10: Ordenamiento híbrido inteligente

#### Pseudocódigo
```
PROCEDIMIENTO intercambiar(array, i, j)
    temp ← array[i]
    array[i] ← array[j]
    array[j] ← temp
FIN PROCEDIMIENTO

PROCEDIMIENTO ordenamientoBurbuja(array, inicio, fin)
    PARA i ← inicio HASTA fin-1 HACER
        PARA j ← inicio HASTA fin-1-i HACER
            SI array[j] > array[j+1] ENTONCES
                intercambiar(array, j, j+1)
            FIN SI
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

FUNCIÓN particionar(array, inicio, fin) : INTEGER
    pivote ← array[fin]
    i ← inicio - 1
    
    PARA j ← inicio HASTA fin-1 HACER
        SI array[j] <= pivote ENTONCES
            i ← i + 1
            intercambiar(array, i, j)
        FIN SI
    FIN PARA
    
    intercambiar(array, i+1, fin)
    RETORNAR i+1
FIN FUNCIÓN

PROCEDIMIENTO quickSort(array, inicio, fin)
    SI inicio < fin ENTONCES
        pivote ← particionar(array, inicio, fin)
        quickSort(array, inicio, pivote-1)
        quickSort(array, pivote+1, fin)
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO mergeSort(array, inicio, fin)
    SI inicio < fin ENTONCES
        medio ← (inicio + fin) / 2
        mergeSort(array, inicio, medio)
        mergeSort(array, medio+1, fin)
        mezclar(array, inicio, medio, fin)
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO mezclar(array, inicio, medio, fin)
    DECLARAR izquierda[medio-inicio+1] : INTEGER
    DECLARAR derecha[fin-medio] : INTEGER
    
    PARA i ← 0 HASTA medio-inicio HACER
        izquierda[i] ← array[inicio + i]
    FIN PARA
    
    PARA j ← 0 HASTA fin-medio-1 HACER
        derecha[j] ← array[medio + 1 + j]
    FIN PARA
    
    i ← 0
    j ← 0
    k ← inicio
    
    MIENTRAS i < (medio-inicio+1) Y j < (fin-medio) HACER
        SI izquierda[i] <= derecha[j] ENTONCES
            array[k] ← izquierda[i]
            i ← i + 1
        SINO
            array[k] ← derecha[j]
            j ← j + 1
        FIN SI
        k ← k + 1
    FIN MIENTRAS
    
    MIENTRAS i < (medio-inicio+1) HACER
        array[k] ← izquierda[i]
        i ← i + 1
        k ← k + 1
    FIN MIENTRAS
    
    MIENTRAS j < (fin-medio) HACER
        array[k] ← derecha[j]
        j ← j + 1
        k ← k + 1
    FIN MIENTRAS
FIN PROCEDIMIENTO

FUNCIÓN elegirAlgoritmo(tamaño) : STRING
    SI tamaño <= 10 ENTONCES
        RETORNAR "Burbuja"
    SINO SI tamaño <= 100 ENTONCES
        RETORNAR "QuickSort"
    SINO
        RETORNAR "Merge Sort"
    FIN SI
FIN FUNCIÓN

PROCEDIMIENTO ordenamientoHibrido(array, tamaño)
    algoritmo ← elegirAlgoritmo(tamaño)
    
    tiempoInicio ← OBTENER_TIEMPO_MILISEGUNDOS()
    
    ESCRIBIR "Algoritmo seleccionado: " + algoritmo + " (tamaño: " + tamaño + ")"
    
    SI algoritmo = "Burbuja" ENTONCES
        ordenamientoBurbuja(array, 0, tamaño-1)
    SINO SI algoritmo = "QuickSort" ENTONCES
        quickSort(array, 0, tamaño-1)
    SINO
        mergeSort(array, 0, tamaño-1)
    FIN SI
    
    tiempoFinal ← OBTENER_TIEMPO_MILISEGUNDOS()
    tiempoTotal ← tiempoFinal - tiempoInicio
    
    ESCRIBIR "Tiempo de ejecución: " + tiempoTotal + " ms"
FIN PROCEDIMIENTO

INICIO
    DECLARAR array1[50] : INTEGER
    DECLARAR array2[500] : INTEGER
    DECLARAR array3[5000] : INTEGER
    
    PROCEDIMIENTO llenarArrayAleatorio(array, tamaño)
        PARA i ← 0 HASTA tamaño-1 HACER
            array[i] ← NUMERO_ALEATORIO(1, 1000)
        FIN PARA
    FIN PROCEDIMIENTO
    
    ESCRIBIR "=== ORDENAMIENTO HÍBRIDO INTELIGENTE ==="
    
    llenarArrayAleatorio(array1, 50)
    llenarArrayAleatorio(array2, 500)
    llenarArrayAleatorio(array3, 5000)
    
    ESCRIBIR "Array pequeño (50 elementos):"
    ordenamientoHibrido(array1, 50)
    
    ESCRIBIR "Array mediano (500 elementos):"
    ordenamientoHibrido(array2, 500)
    
    ESCRIBIR "Array grande (5000 elementos):"
    ordenamientoHibrido(array3, 5000)
FIN
```

#### Análisis de complejidad:
- **Array pequeño**: O(n²) - Burbuja
- **Array mediano**: O(n log n) promedio - QuickSort
- **Array grande**: O(n log n) garantizado - Merge Sort

---

## 🎯 Soluciones - Proyectos Integradores

### ✅ Proyecto 1: Sistema de gestión de biblioteca avanzado

#### Pseudocódigo (estructura básica)
```
ESTRUCTURA Libro
    id : INTEGER
    titulo : STRING
    autor : STRING
    año : INTEGER
    disponible : BOOLEAN
FIN ESTRUCTURA

ESTRUCTURA Prestamo
    idLibro : INTEGER
    idUsuario : INTEGER
    fechaPrestamo : STRING
    fechaDevolucion : STRING
FIN ESTRUCTURA

DECLARAR arbolLibros[1000] : Libro
DECLARAR hashAutores[1000] : INTEGER
DECLARAR colaReservas[100] : INTEGER
DECLARAR pilaHistorial[1000] : Prestamo
cantidadLibros ← 0

PROCEDIMIENTO insertarLibro(libro)
    // Insertar en árbol binario ordenado por título
    posicion ← buscarPosicionInsertar(libro.titulo)
    arbolLibros[posicion] ← libro
    
    // Insertar en hash table por autor
    hashPosicion ← calcularHash(libro.autor)
    hashAutores[hashPosicion] ← cantidadLibros
    
    cantidadLibros ← cantidadLibros + 1
    ESCRIBIR "Libro agregado: " + libro.titulo
FIN PROCEDIMIENTO

FUNCIÓN buscarPorTitulo(titulo) : INTEGER
    // Búsqueda en árbol binario
    inicio ← 0
    fin ← cantidadLibros - 1
    
    MIENTRAS inicio <= fin HACER
        medio ← (inicio + fin) / 2
        SI arbolLibros[medio].titulo = titulo ENTONCES
            RETORNAR medio
        SINO SI arbolLibros[medio].titulo < titulo ENTONCES
            inicio ← medio + 1
        SINO
            fin ← medio - 1
        FIN SI
    FIN MIENTRAS
    
    RETORNAR -1
FIN FUNCIÓN

FUNCIÓN buscarPorAutor(autor) : INTEGER
    // Búsqueda en hash table
    hashPosicion ← calcularHash(autor)
    RETORNAR hashAutores[hashPosicion]
FIN FUNCIÓN

PROCEDIMIENTO prestarLibro(idLibro, idUsuario)
    SI arbolLibros[idLibro].disponible = VERDADERO ENTONCES
        arbolLibros[idLibro].disponible ← FALSO
        
        // Agregar a historial (pila)
        nuevoPrestamo.idLibro ← idLibro
        nuevoPrestamo.idUsuario ← idUsuario
        nuevoPrestamo.fechaPrestamo ← OBTENER_FECHA_ACTUAL()
        
        push(pilaHistorial, nuevoPrestamo)
        ESCRIBIR "Libro prestado exitosamente"
    SINO
        // Agregar a cola de reservas
        enqueue(colaReservas, idUsuario)
        ESCRIBIR "Libro no disponible. Agregado a lista de espera"
    FIN SI
FIN PROCEDIMIENTO

PROCEDIMIENTO devolverLibro(idLibro)
    arbolLibros[idLibro].disponible ← VERDADERO
    
    // Actualizar historial
    actualizarHistorial(idLibro)
    
    // Procesar siguiente en cola de reservas
    SI NOT empty(colaReservas) ENTONCES
        siguienteUsuario ← dequeue(colaReservas)
        prestarLibro(idLibro, siguienteUsuario)
    FIN SI
    
    ESCRIBIR "Libro devuelto exitosamente"
FIN PROCEDIMIENTO

PROCEDIMIENTO generarReporteEstadisticas()
    totalLibros ← cantidadLibros
    librosDisponibles ← 0
    librosPrestados ← 0
    
    PARA i ← 0 HASTA cantidadLibros-1 HACER
        SI arbolLibros[i].disponible = VERDADERO ENTONCES
            librosDisponibles ← librosDisponibles + 1
        SINO
            librosPrestados ← librosPrestados + 1
        FIN SI
    FIN PARA
    
    ESCRIBIR "=== REPORTE DE ESTADÍSTICAS ==="
    ESCRIBIR "Total de libros: " + totalLibros
    ESCRIBIR "Libros disponibles: " + librosDisponibles
    ESCRIBIR "Libros prestados: " + librosPrestados
    ESCRIBIR "Reservas pendientes: " + tamañoCola(colaReservas)
    ESCRIBIR "Total de préstamos: " + tamañoPila(pilaHistorial)
FIN PROCEDIMIENTO

INICIO
    ESCRIBIR "=== SISTEMA DE GESTIÓN DE BIBLIOTECA AVANZADO ==="
    
    // Menú principal con todas las funcionalidades
    // Implementación completa del sistema...
FIN
```

---

## 💡 Consejos adicionales de las soluciones

### 1. **Análisis de complejidad**
- Siempre analiza la complejidad temporal y espacial
- Considera el caso promedio y el peor caso
- Compara diferentes enfoques antes de implementar

### 2. **Optimización de funciones**
- Usa funciones para código reutilizable
- Mantén funciones pequeñas y enfocadas
- Documenta el propósito de cada función

### 3. **Recursión efectiva**
- Identifica claramente el caso base
- Asegúrate de que el problema se reduzca
- Considera usar memoización para optimizar

### 4. **Estructuras de datos apropiadas**
- Elige según las operaciones que necesitas
- Implementa todas las operaciones básicas
- Considera el rendimiento de cada operación

### 5. **Algoritmos optimizados**
- Analiza la complejidad antes de implementar
- Considera optimizaciones específicas
- Mide el rendimiento real con datos de prueba

---

## 🏆 ¡Felicidades!

Si has llegado hasta aquí, has completado exitosamente el **Nivel 3 - Programación Avanzada**. Has aprendido:

- ✅ **Funciones y procedimientos** para código modular y reutilizable
- ✅ **Recursión** para resolver problemas de manera elegante
- ✅ **Estructuras de datos avanzadas** para organizar información eficientemente
- ✅ **Algoritmos optimizados** de ordenamiento y búsqueda
- ✅ **Análisis de complejidad** para escribir código eficiente

**¡Has completado todo el curso de lógica de programación!** 🎉

Ahora tienes una base sólida que te permitirá:
- Aprender cualquier lenguaje de programación con confianza
- Resolver problemas complejos de manera eficiente
- Entender algoritmos avanzados
- Continuar con estudios más especializados

**¡Estás listo para el mundo de la programación profesional!** 🚀

# Programación competitiva

> Preparación para el ICPC, las olimpiadas de informática y los concursos en línea como Codeforces y AtCoder: cómo reconocer cada familia de problemas en el enunciado, la técnica que lo resuelve, la plantilla de código, los errores bajo presión y la estrategia de un equipo contra el reloj.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/programacion-competitiva/

---

# Tabla de contenido

*Los 18 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-competitiva/temario.html.

## Parte 1 · El concurso y la caja de herramientas

Antes del primer problema: cómo se juega cada concurso, cómo leer las restricciones para saber qué complejidad se pide y qué herramientas lleva un concursante preparado.

### 01. Cómo funciona un concurso de programación

ICPC, IOI, Codeforces, AtCoder y Advent of Code: formatos, reglas, veredictos del juez y cómo se calcula el puntaje en cada uno.

- Qué es un concurso de programación: un enunciado, una entrada, una salida y un juez automático
- El ICPC: equipos de tres, un computador, cinco horas y la escalera de regionales a la final mundial
- La IOI y las olimpiadas nacionales de informática: individual, con subtareas y puntaje parcial
- Concursos en línea: las rondas de Codeforces y su *rating*, los ABC, ARC y AGC de AtCoder, Advent of Code
- Los veredictos del juez: aceptado, respuesta incorrecta, tiempo excedido, memoria excedida, error de ejecución
- El puntaje: problemas resueltos y penalidad por tiempo y por envíos fallidos en el ICPC, subtareas en la IOI, puntaje que decae en Codeforces
- Las reglas que no se ven: qué material impreso se permite, qué lenguajes, el tablero congelado en la última hora

**Laboratorios**

- Tablero de puntaje del ICPC: mueve los minutos y los envíos fallidos de tres equipos y mira cómo cambia el orden
- El mismo desempeño puntuado con las reglas del ICPC, de la IOI y de Codeforces, lado a lado

**Prácticas**

- Crea una cuenta en Codeforces y en AtCoder y entra como participante virtual a un AtCoder Beginner Contest reciente. Qué observar: cuántos problemas resolviste en los primeros 30 minutos y en qué posición habrías quedado según el tablero.

**Lo que te llevas:** El puntaje define la estrategia: primero entender cómo se gana en cada concurso, después resolver.

### 02. Leer el enunciado y las restricciones: la complejidad que se pide

Los límites de la entrada dicen qué algoritmo cabe: la tabla de n contra la complejidad, la memoria, los tipos de datos y la entrada y salida rápidas.

- Leer un enunciado en tres pasadas: la historia, el modelo y los límites
- La tabla del concursante: n ≤ 20 pide exponencial, n ≤ 5000 pide cuadrático, n ≤ 2·10⁵ pide n log n
- Cuántas operaciones caben en un segundo, en C++ y en Python
- El límite de memoria: cuántos enteros caben en 256 MB
- Desbordamiento: cuándo `int` no alcanza y cuándo hace falta trabajar módulo 10⁹ + 7
- Entrada y salida rápidas: `ios::sync_with_stdio(false)` y `sys.stdin.readline`
- Los casos de ejemplo no prueban nada: los casos borde que el enunciado esconde
- La notación asintótica está en Algoritmos y estructuras de datos

**Laboratorios**

- Calculadora de factibilidad: elige n y una complejidad y mira si cabe en el límite de tiempo, en C++ y en Python
- Cinco enunciados resumidos: lee sus límites y adivina la complejidad esperada antes de abrir la respuesta

**Prácticas**

- En el CSES Problem Set resuelve los cinco primeros problemas de «Introductory Problems» en el lenguaje que uses. Qué observar: en cuáles el primer envío falló por desbordamiento o por tiempo, y qué restricción del enunciado lo anunciaba.

**Lo que te llevas:** Las restricciones son la pista más fuerte del enunciado: dicen la complejidad antes de que pienses el algoritmo.

### 03. La caja de herramientas: plantilla, biblioteca propia y pruebas de estrés

La plantilla de cada envío, la biblioteca impresa del equipo, la depuración rápida y las pruebas de estrés que comparan tu solución con una fuerza bruta sobre miles de casos aleatorios.

- La plantilla: tipos cortos, macros con moderación y lectura de la entrada
- La biblioteca del equipo: qué entra en las 25 páginas impresas que permite el ICPC y cómo se prueba cada pieza
- Depurar rápido: imprimir a la salida de error, `assert` y los sanitizadores de memoria de GCC
- La prueba de estrés: una solución lenta pero segura, un generador aleatorio y un comparador
- Generadores con semilla: reproducir el caso que falla y achicarlo hasta entenderlo
- El editor y la terminal del concurso: compilar y probar con un solo comando
- Errores típicos: variables sin inicializar entre casos de prueba, límites de arreglos, salida con formato equivocado

**Laboratorios**

- Juez de juguete: pega una solución, corre los casos de prueba y mira el veredicto de cada uno
- Prueba de estrés en el navegador: una solución con un error escondido, su fuerza bruta y un generador; mira cuántos casos tarda en aparecer el contraejemplo

**Prácticas**

- Escribe un script de estrés (en Bash, PowerShell o Python) que compile tu solución y una fuerza bruta, genere 1000 casos aleatorios y se detenga en el primero que difiera; pruébalo con un problema de CSES que ya resolviste, introduciendo un error a propósito. Qué observar: el tamaño del caso más pequeño que delata el error.

**Lo que te llevas:** Una fuerza bruta y un generador aleatorio encuentran el error que tus ojos no ven.

## Parte 2 · Buscar, ordenar y consultar

Las familias de problemas que más aparecen en las primeras posiciones de un concurso: probar todo con inteligencia, buscar la respuesta, elegir con avaricia, responder consultas sobre rangos y los problemas que no siguen ninguna receta.

### 04. Problemas de búsqueda completa: probar todo, pero con inteligencia

Subconjuntos, permutaciones y retroceso con poda, y el encuentro en el medio cuando 2ⁿ no cabe pero 2^(n/2) sí.

- Cómo reconocerlo: n pequeño (≤ 20) y una pregunta sobre «alguna combinación» o «el mejor orden»
- Recorrer subconjuntos con máscaras de bits
- Permutaciones con `next_permutation` y con recursión
- Retroceso (*backtracking*) y poda: cortar ramas que ya no pueden mejorar
- Encuentro en el medio (*meet in the middle*): partir en dos mitades y combinar
- Problemas resueltos: de la suma de subconjuntos al problema de las n reinas
- Errores típicos: recorrer de más por no podar y desbordar la pila de recursión
- Simulacro: tres problemas de búsqueda completa en 45 minutos

**Laboratorios**

- Visualizador del árbol de retroceso de las n reinas: activa y desactiva cada poda y mira cuántos nodos se visitan
- Encuentro en el medio: mueve n y compara las operaciones de la fuerza bruta con las de las dos mitades

**Prácticas**

- En CSES, sección «Introductory Problems», resuelve «Apple Division» con máscaras de bits y después «Chessboard and Queens» con retroceso. Qué observar: cuántas configuraciones recorre cada solución frente a las que recorrería sin poda.

**Lo que te llevas:** Si n es pequeño, probar todo es la solución; el trabajo está en no probar lo que ya se sabe inútil.

### 05. Búsqueda binaria sobre la respuesta, dos punteros y ventana deslizante

Cuando la pregunta es «el mínimo valor que cumple» y la condición es monótona, se busca la respuesta; cuando hay un rango que crece y se encoge, dos punteros.

- Cómo reconocerlo: «minimiza el máximo», «el menor tiempo que alcanza» y una condición que, si vale para x, vale para todo lo mayor
- La búsqueda binaria sobre la respuesta: escribir la función de verificación primero
- La plantilla sin errores de borde: el invariante de `lo` y `hi`
- Búsqueda binaria en reales: un número fijo de iteraciones en vez de un épsilon
- Dos punteros: subarreglos con suma acotada y parejas en un arreglo ordenado
- Ventana deslizante con cola doble para el mínimo de cada ventana
- Errores típicos: el ciclo infinito por el redondeo del punto medio y la condición que no es monótona
- Simulacro: cuatro problemas en 60 minutos

**Laboratorios**

- Búsqueda binaria sobre la respuesta: mueve el valor candidato, mira si la verificación pasa y observa cómo se cierra el intervalo
- Dos punteros en cámara lenta: el puntero izquierdo y el derecho sobre un arreglo, con la suma de la ventana

**Prácticas**

- En CSES, «Sorting and Searching», resuelve «Factory Machines» con búsqueda binaria sobre el tiempo y «Subarray Sums I» con dos punteros. Qué observar: que en ambos el trabajo difícil fue escribir la verificación, no la búsqueda.

**Lo que te llevas:** Si verificar una respuesta es fácil y la verificación es monótona, busca la respuesta en vez de construirla.

### 06. Problemas voraces: ordenar por la clave correcta

Intervalos, tareas con plazos y el argumento de intercambio: cómo convencerse de que la elección voraz es correcta antes de enviar.

- Cómo reconocerlo: elegir elementos uno a uno y un orden natural que parece obvio
- Intervalos: el máximo de intervalos disjuntos y el mínimo de puntos que los cubren
- Tareas con plazos y con pesos: ordenar por el criterio de intercambio
- El argumento de intercambio en dos minutos, sin demostración formal
- La cola de prioridad como herramienta voraz
- Errores típicos: la clave de orden equivocada y el voraz que falla en un caso pequeño
- La prueba de estrés como detector de voraces falsos
- La teoría de los algoritmos voraces está en Algoritmos y estructuras de datos

**Laboratorios**

- Tres reglas voraces para el mismo problema de intervalos: elige una y mira en qué caso falla
- Comparador de orden: cambia la clave con la que se ordenan las tareas y mira la penalidad total

**Prácticas**

- En CSES, «Sorting and Searching», resuelve «Movie Festival» y «Tasks and Deadlines». Qué observar: qué clave de orden usaste en cada uno y qué pasa en un caso pequeño si ordenas por la otra.

**Lo que te llevas:** Antes de enviar un voraz, búscale un contraejemplo con una fuerza bruta.

### 07. Problemas de consultas sobre rangos

Sumas prefijas, arreglos de diferencias, tabla dispersa, árbol de Fenwick y árbol de segmentos con propagación perezosa, según si el arreglo cambia o no.

- Cómo reconocerlo: un arreglo y q consultas «suma, mínimo o cuenta entre l y r», con q y n de 2·10⁵
- Sin actualizaciones: sumas prefijas en una y dos dimensiones, y tabla dispersa para el mínimo
- Actualizaciones de rango con el arreglo de diferencias
- Actualizaciones puntuales: el árbol de Fenwick en doce líneas
- El árbol de segmentos y la propagación perezosa
- Procesar fuera de línea: ordenar las consultas y compresión de coordenadas
- Errores típicos: índices desde 0 o desde 1, el elemento neutro equivocado y el arreglo de 2n en vez de 4n
- Simulacro: tres problemas de rangos en 60 minutos

**Laboratorios**

- Árbol de segmentos en vivo: actualiza un elemento o un rango y mira qué nodos se tocan y cuáles quedan con una etiqueta perezosa
- Elige la estructura: según haya o no actualizaciones y el tipo de consulta, el laboratorio te dice si acertaste

**Prácticas**

- En CSES, «Range Queries», resuelve «Static Range Sum Queries», «Dynamic Range Sum Queries» y «Range Update Queries». Qué observar: cómo cambia la estructura mínima necesaria cuando se agregan actualizaciones.

**Lo que te llevas:** La estructura depende de dos preguntas: si el arreglo cambia y si la operación se puede deshacer.

### 08. Problemas ad hoc, constructivos e interactivos

Los que no siguen una receta: invariantes, paridad, construir una respuesta que cumpla y dialogar con el juez en pocas preguntas.

- Cómo reconocerlo: «imprime cualquier respuesta válida», «¿es posible?» o un juez que contesta preguntas
- Invariantes y paridad: lo que una operación nunca cambia
- Construir desde casos pequeños: resolver a mano n = 1, 2, 3 y buscar el patrón con un programa
- Simulación: cuando lo correcto es hacer exactamente lo que dice el enunciado
- Problemas interactivos: vaciar la salida (`flush`), contar las preguntas y no leer de más
- Errores típicos: olvidar el `flush` y suponer un patrón sin verificarlo
- Simulacro: tres problemas ad hoc en 45 minutos

**Laboratorios**

- Juez interactivo de juguete: adivina un número con a lo sumo veinte preguntas y mira el diálogo con el juez
- Explorador de patrones: un programa genera la respuesta para n de 1 a 30 y tú buscas la regla

**Prácticas**

- En Codeforces, filtra el archivo de problemas por la etiqueta «constructive algorithms» con dificultad 800 a 1200 y resuelve tres. Qué observar: en cuántos encontraste la construcción resolviendo primero casos pequeños con un programa.
- En Codeforces, filtra por la etiqueta «interactive» y resuelve uno de dificultad baja. Qué observar: qué veredicto obtienes si olvidas vaciar la salida.

**Lo que te llevas:** Cuando no hay receta, los casos pequeños resueltos por un programa muestran el patrón.

## Parte 3 · Programación dinámica

La familia que más separa a los equipos: definir el estado, escribir la transición y reconocer la forma del problema, de la mochila a las máscaras de bits.

### 09. Programación dinámica: estados y transiciones

Cómo definir el estado a partir del enunciado: mochila, subsecuencias, caminos en cuadrículas y conteo módulo un primo.

- Cómo reconocerlo: «de cuántas formas», «el mínimo costo» y decisiones que se encadenan
- El estado: qué necesito saber del pasado para decidir el futuro
- Memorización frente a tabla: cuándo conviene cada una en un concurso
- Las formas clásicas: mochila, subsecuencia común más larga, caminos en una cuadrícula, monedas
- Contar módulo 10⁹ + 7 sin desbordar
- Reducir memoria: guardar solo la fila anterior
- Errores típicos: el estado que olvida una variable, el orden de llenado y el caso base
- La teoría de la programación dinámica está en Algoritmos y estructuras de datos

**Laboratorios**

- La tabla de la mochila llenándose celda por celda, con la flecha de la transición que dio cada valor
- Problema guiado: define el estado de un problema de monedas con pistas que se abren una a una

**Prácticas**

- En AtCoder, el «Educational DP Contest», resuelve los problemas A a E. Qué observar: cómo cambia el estado entre la mochila clásica (D) y la mochila con pesos enormes (E).
- En CSES, «Dynamic Programming», resuelve «Coin Combinations I» y «Coin Combinations II». Qué observar: por qué cambiar el orden de los dos ciclos cambia lo que se cuenta.

**Lo que te llevas:** Una programación dinámica es un estado bien elegido; la transición sale sola.

### 10. Programación dinámica sobre intervalos, máscaras de bits, árboles y dígitos

Las formas avanzadas que aparecen en los problemas difíciles: el estado es un intervalo, un subconjunto, un subárbol o un prefijo de un número.

- Sobre intervalos: el estado `dp[l][r]` y el orden por longitud
- Sobre máscaras de bits: el problema del viajante con n ≤ 20
- Sobre árboles: combinar los hijos en un recorrido en profundidad
- Sobre dígitos: contar números hasta N que cumplen una propiedad
- Optimizaciones que aparecen en concurso: sumas prefijas en la transición y la cola monótona
- Errores típicos: el orden de llenado en intervalos y la máscara de 2ⁿ que no cabe en memoria
- Simulacro: cuatro problemas de programación dinámica en 90 minutos

**Laboratorios**

- Visualizador de intervalos: la tabla `dp[l][r]` se llena por diagonales y se ve el punto de corte elegido
- Máscaras de bits: elige un subconjunto de ciudades y mira qué estados dependen de él

**Prácticas**

- En AtCoder, «Educational DP Contest», resuelve L (sobre intervalos), O (máscaras), P (árboles) y S (dígitos). Qué observar: qué tiene en común el estado de los cuatro y en qué se diferencia el orden de llenado.

**Lo que te llevas:** Si el estado no es un prefijo, pregúntate si es un intervalo, un subconjunto, un subárbol o un prefijo de dígitos.

## Parte 4 · Grafos y árboles

Problemas donde el grafo no está dibujado en el enunciado: hay que verlo, modelar los estados como vértices y elegir el recorrido o la estructura que cabe en el tiempo.

### 11. Problemas de grafos: ver el grafo que el enunciado esconde

Cuadrículas, estados y relaciones como grafos: BFS, Dijkstra, orden topológico, componentes y unión-búsqueda en clave de concurso.

- Cómo reconocerlo: cuadrículas, «el mínimo número de movimientos» y relaciones entre pares
- Modelar estados como vértices: la posición más algo más (la llave, la dirección, el tiempo)
- BFS, BFS 0-1 y Dijkstra: cuál usar según los pesos
- Orden topológico y detección de ciclos
- Unión-búsqueda para conectar en línea
- Árbol generador mínimo con Kruskal sobre la plantilla de unión-búsqueda
- Errores típicos: Dijkstra con pesos negativos, marcar visitado tarde y la lista de adyacencia de una matriz enorme
- La teoría está en Algoritmos y estructuras de datos

**Laboratorios**

- Laberinto con llaves y puertas: mira cómo crece el grafo cuando el estado incluye las llaves
- BFS, BFS 0-1 y Dijkstra sobre la misma cuadrícula: cambia los pesos y mira cuál sigue dando la respuesta correcta

**Prácticas**

- En CSES, «Graph Algorithms», resuelve «Labyrinth», «Shortest Routes I» y «Course Schedule». Qué observar: qué parte del enunciado te dijo cuál de los tres recorridos usar.

**Lo que te llevas:** Si piden «el mínimo número de pasos», hay un grafo; el trabajo es decidir qué es un vértice.

### 12. Problemas de árboles: ancestros, diámetros y re-enraizamiento

El ancestro común más bajo con saltos binarios, el diámetro, el recorrido de Euler y la técnica de re-enraizar para responder desde cada vértice.

- Cómo reconocerlo: n vértices y n − 1 aristas, «para cada vértice» o «la distancia entre dos vértices»
- El diámetro con dos BFS
- Saltos binarios (*binary lifting*) y el ancestro común más bajo
- El recorrido de Euler: convertir un subárbol en un rango del arreglo
- Re-enraizar: calcular una respuesta para cada raíz en tiempo lineal
- Errores típicos: recursión profunda en un árbol que es una línea y la raíz que no es el vértice 1
- Simulacro: tres problemas de árboles en 60 minutos

**Laboratorios**

- Saltos binarios: elige dos vértices y mira cómo suben de potencia en potencia de dos hasta encontrarse
- Recorrido de Euler: el árbol a la izquierda, el arreglo a la derecha; elige un subárbol y mira su rango

**Prácticas**

- En CSES, «Tree Algorithms», resuelve «Tree Diameter», «Company Queries II» y «Tree Distances II». Qué observar: cómo el re-enraizamiento evita repetir un recorrido completo por cada vértice.

**Lo que te llevas:** Un subárbol es un rango y un camino es dos subidas: con eso, los árboles se vuelven arreglos.

### 13. Problemas que esconden un flujo o un emparejamiento

Asignaciones, cortes y caminos disjuntos: reconocer el modelo de flujo y llevar el algoritmo de Dinic en la biblioteca.

- Cómo reconocerlo: asignar trabajadores a tareas, «el mínimo número de aristas a cortar» o caminos que no comparten aristas
- El modelo: fuente, sumidero y capacidades
- Emparejamiento bipartito máximo
- Corte mínimo y lo que dice el teorema de flujo máximo y corte mínimo
- El algoritmo de Dinic como pieza de biblioteca, sin reescribirlo en el concurso
- Errores típicos: la arista reversa olvidada y vértices que hay que partir en dos
- La teoría del flujo en redes está en Algoritmos avanzados

**Laboratorios**

- Modela el problema: arrastra fuente, sumidero y capacidades para un problema de asignación y mira el flujo máximo
- Dinic paso a paso: el grafo de niveles y los caminos de aumento en cada fase

**Prácticas**

- En CSES, «Graph Algorithms», resuelve «Download Speed», «Police Chase» y «School Dance». Qué observar: que los tres usan la misma pieza de biblioteca y solo cambia cómo se arma el grafo.

**Lo que te llevas:** En un problema de flujo lo difícil es el modelo; el algoritmo viene impreso en la biblioteca.

## Parte 5 · Números, cadenas y geometría

Tres familias con su propia caja de trucos: la matemática de concurso, las cadenas largas y la geometría con enteros.

### 14. Problemas de números: aritmética modular, conteo y juegos

Criba, exponenciación rápida, inverso modular, combinaciones módulo un primo, exponenciación de matrices y juegos imparciales con números de Grundy.

- Cómo reconocerlo: «imprime la respuesta módulo 10⁹ + 7», divisores, primos y juegos de dos jugadores
- La criba de Eratóstenes y la factorización con la criba
- Exponenciación rápida e inverso modular con el pequeño teorema de Fermat
- Combinaciones módulo un primo con factoriales precalculados
- Exponenciación de matrices para recurrencias lineales con n de 10¹⁸
- Juegos imparciales: posiciones ganadoras, Nim y números de Grundy
- Verificar con Python: enteros grandes y `fractions` para comprobar la fórmula en casos pequeños
- La teoría de números y el conteo están en Matemáticas discretas

**Laboratorios**

- Tabla de Grundy: define las jugadas permitidas y mira cómo se llena la tabla de posiciones ganadoras y perdedoras
- Exponenciación rápida: mira los cuadrados sucesivos y los bits del exponente que se usan

**Prácticas**

- En CSES, «Mathematics», resuelve «Exponentiation II», «Binomial Coefficients» y «Fibonacci Numbers». Qué observar: cuándo el exponente se reduce módulo p − 1 y por qué.
- En CSES, «Mathematics», resuelve «Stick Game» y «Nim Game I». Qué observar: el patrón de la tabla de posiciones antes de escribir la solución.

**Lo que te llevas:** En un problema de números, calcula la respuesta para n pequeño con un programa y verifica la fórmula antes de enviarla.

### 15. Problemas de cadenas: hashing, prefijos y tries

Hashing polinomial con colisiones bajo control, la función de prefijos y la función Z, y el trie para conjuntos de palabras.

- Cómo reconocerlo: cadenas de 10⁶ caracteres, apariciones de un patrón, palíndromos y periodos
- Hashing polinomial: comparar subcadenas en tiempo constante
- Colisiones: dos módulos o una base aleatoria contra los casos preparados para romperte
- La función de prefijos (KMP) y la función Z
- El trie para diccionarios y para el XOR máximo
- Palíndromos: el algoritmo de Manacher como pieza de biblioteca
- Errores típicos: el módulo pequeño que colisiona y el índice que se sale de la cadena
- Los arreglos de sufijos y la teoría están en Algoritmos avanzados

**Laboratorios**

- La función de prefijos llenándose carácter por carácter, con el salto que hace cuando falla
- Colisión a propósito: elige base y módulo y mira cómo el laboratorio encuentra dos cadenas con el mismo hash

**Prácticas**

- En CSES, «String Algorithms», resuelve «String Matching», «Finding Borders» y «Finding Periods». Qué observar: que una misma función de prefijos o Z resuelve los tres.

**Lo que te llevas:** Para comparar subcadenas rápido, compara números: el hash con base aleatoria.

### 16. Problemas de geometría: producto cruz, envolventes y precisión

Orientación de tres puntos, intersección de segmentos, área de polígonos y envolvente convexa, trabajando con enteros siempre que se pueda.

- Cómo reconocerlo: puntos, segmentos y polígonos, casi siempre con coordenadas enteras
- El producto cruz y la orientación de tres puntos
- Intersección de segmentos y los casos colineales
- Área de un polígono con la fórmula del zapato
- Envolvente convexa con el algoritmo de la cadena monótona
- Precisión: enteros de 64 bits cuando se puede y épsilon con cuidado cuando no
- Verificar con GeoGebra: dibujar el caso que falla antes de depurar
- Errores típicos: puntos repetidos, polígonos degenerados y comparar reales con `==`

**Laboratorios**

- Mueve tres puntos y mira el signo del producto cruz y el sentido de giro
- Envolvente convexa paso a paso: los puntos ordenados, la pila y los que se descartan

**Prácticas**

- En CSES, «Geometry», resuelve «Point Location Test», «Line Segment Intersection», «Polygon Area» y «Convex Hull». Qué observar: en cuáles basta con enteros y en cuál apareció un caso colineal que tu primer envío no cubría.

**Lo que te llevas:** En geometría de concurso, todo empieza por el producto cruz y se hace con enteros.

## Parte 6 · Competir en equipo

Saber resolver no basta: un equipo necesita repartir problemas, compartir un solo computador, leer el tablero y entrenar cada semana hasta que el simulacro se sienta como el concurso.

### 17. Estrategia durante la prueba: tiempo, tablero y reparto del trabajo

Los primeros 30 minutos, el orden de los problemas, quién teclea y quién piensa en papel, cuándo abandonar y cómo leer el tablero congelado.

- Los primeros 30 minutos: repartir el conjunto de problemas y buscar el más fácil
- El tablero de los otros equipos como pista de dificultad
- Un computador para tres: quién escribe, quién piensa en papel y quién revisa
- Imprimir el código y depurar en papel para liberar el teclado
- Cuándo abandonar un problema: la regla de los 40 minutos sin avance
- El costo de un envío fallido: probar casos borde antes de enviar
- La última hora con el tablero congelado
- En la IOI y en Codeforces: subtareas primero y el orden según el puntaje que decae

**Laboratorios**

- Simulador de estrategia: un conjunto de 10 problemas con dificultades ocultas; elige el orden y los envíos y mira tu puesto final contra otros equipos simulados
- Reloj de simulacro: un concurso de 5 horas comprimido en 15 minutos, con eventos (un envío rechazado, un problema que todos resuelven) que obligan a decidir

**Prácticas**

- En Codeforces, entra en el «Gym» y participa en modo virtual en una regional pasada del ICPC con tu equipo, usando un solo computador. Qué observar: cuánto tiempo estuvo el teclado ocioso y cuántos envíos fallaron por no probar casos borde.

**Lo que te llevas:** El teclado es el recurso escaso del equipo: nadie lo ocupa para pensar.

### 18. Entrenamiento semanal y simulacro completo

Un plan de entrenamiento por semanas, la práctica de resolver después del concurso, la biblioteca que crece con cada error y un simulacro final de cinco horas.

- El plan semanal: un concurso virtual, resolver después lo que faltó (*upsolving*) y un tema nuevo
- Elegir problemas por dificultad: un poco por encima del nivel propio
- El cuaderno de errores: cada envío fallido deja una línea
- Hacer crecer la biblioteca y probar cada pieza con estrés
- Medir el progreso: el *rating* de Codeforces y AtCoder y los problemas resueltos por tema
- Advent of Code y concursos cortos para la velocidad
- El simulacro final: cinco horas, una regional pasada del archivo del ICPC y la revisión en equipo

**Laboratorios**

- Planificador de entrenamiento: marca los temas que dominas y el tiempo disponible y el laboratorio arma un plan de ocho semanas con problemas por tema
- Tablero del simulacro final: registra tus envíos durante el simulacro y compara tu curva con la de los equipos reales de esa regional

**Prácticas**

- Elige una final o una regional pasada del archivo público del ICPC con los casos de prueba publicados y haz el simulacro completo de cinco horas con tu equipo; resuelve después los problemas que faltaron. Qué observar: qué problemas no resolviste por no reconocer la familia y cuáles por errores de implementación.
- Resuelve los primeros diez días de una edición pasada de Advent of Code cronometrando cada uno. Qué observar: cuánto tiempo se fue en leer el enunciado frente a escribir el código.

**Lo que te llevas:** Se compite como se entrena: concursos virtuales, resolver lo que faltó y una biblioteca que aprende de cada error.

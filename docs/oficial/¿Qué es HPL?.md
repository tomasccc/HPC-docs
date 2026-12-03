**HPLinpack 2.3 (HPL)** es un programa de prueba (_benchmark_) utilizado a nivel mundial para medir la potencia máxima de cálculo matemático sostenido de una computadora o supercomputadora.

Para un procesador solemos mirar su frecuencia en Gigahercios (GHz). Sin embargo, en computación de alto rendimiento importa más cuántos cálculos reales con números decimales puede completar por segundo.
Esta medida se llama **FLOPS** (*Floating-Point Operations Per Second*).
****
#### **¿Cómo trabaja HPL?**
HPL crea una matriz cuadrada gigante ($A$) llena de números decimales aleatorios de tamaño $N \times N$, junto con una columna extra de resultados ($b$). 

Con esto, básicamente **busca resolver un sistema denso de ecuaciones lineales ($A  x = b$) con aritmética de punto flotante de doble precisión (64 bits) en computadoras paralelas de memoria distribuida**.

La matriz se genera directamente en la memoria RAM para evitar el cuello de botella de leer archivos desde el disco duro (aunque leer desde la RAM ya implica un cuello de botella comparándolo con la velocidad interna del procesador, esto se conoce como [[Memory Wall]]).

Como cada número ocupa $8\text{ bytes}$, el espacio que ocupa esta matriz se calcula como:
$$\text{Memoria (bytes)} = 8 \cdot N \cdot (N + 1)$$
Para mostrar el funcionamiento, lo mejor es poner un ejemplo:

Supongamos que queremos resolver un sistema de $N = 8$ ecuaciones con $8$ incógnitas. HPL genera una matriz cuadrada $A$ de $8 \times 8$.

$$A = \begin{pmatrix} 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 \\ 21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 \\ 31 & 32 & 33 & 34 & 35 & 36 & 37 & 38 \\ 41 & 42 & 43 & 44 & 45 & 46 & 47 & 48 \\ 51 & 52 & 53 & 54 & 55 & 56 & 57 & 58 \\ 61 & 62 & 63 & 64 & 65 & 66 & 67 & 68 \\ 71 & 72 & 73 & 74 & 75 & 76 & 77 & 78 \\ 81 & 82 & 83 & 84 & 85 & 86 & 87 & 88 \end{pmatrix}$$
El procesador nunca reparte números sueltos de uno en uno, porque ir a buscar un solo dato a la memoria RAM es **lento**. 

En su lugar, corta la matriz en submatrices cuadradas llamadas **bloques o baldosas** de tamaño $NB \times NB$.
En nuestro ejemplo elegimos **$NB = 2$**, y quedaría:

$$A = \left(\begin{array}{cc|cc|cc|cc}
11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 \\
21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 \\ \hline
31 & 32 & 33 & 34 & 35 & 36 & 37 & 38 \\
41 & 42 & 43 & 44 & 45 & 46 & 47 & 48 \\ \hline
51 & 52 & 53 & 54 & 55 & 56 & 57 & 58 \\
61 & 62 & 63 & 64 & 65 & 66 & 67 & 68 \\ \hline
71 & 72 & 73 & 74 & 75 & 76 & 77 & 78 \\
81 & 82 & 83 & 84 & 85 & 86 & 87 & 88
\end{array}\right)$$
Esto para luego repartir los bloques entre los núcleos del procesador.

Para esta parte es importantísimo entender por qué la elección de $P$ y $Q$ afecta al rendimiento.

Si tenemos **4 núcleos** (`P0`, `P1`, `P2` y `P3`), estos bloques en los que se dividió la matriz se acomodan de forma cíclica en una cuadrícula lógica de, para este ejemplo, $P = 2$ filas por $Q = 2$ columnas:

| **$P=2×Q=4$** | **$Q=0$**         | **$Q=1$**         | **$Q=2$**         | **$Q=3$**         |
| ------------- | ----------------- | ----------------- | ----------------- | ----------------- |
| **$P=0$**     | **`P0`** `(0, 0)` | **`P1`** `(0, 1)` | **`P2`** `(0, 2)` | **`P3`** `(0, 3)` |
| **$P=1$**     | **`P4`** `(1, 0)` | **`P5`** `(1, 1)` | **`P6`** `(1, 2)` | **`P7`** `(1, 3)` |

Quedando para cada núcleo sus 4 baldozas o bloques asignados en el almacenamiento de su respectiva porción de RAM como una matriz $4 \times 4$

- **En la porción de RAM de `P0`:**
    
    $$\begin{pmatrix} 11 & 12 & 15 & 16 \\ 21 & 22 & 25 & 26 \\ 51 & 52 & 55 & 56 \\ 61 & 62 & 65 & 66 \end{pmatrix}$$
    
- **En la porción de RAM de `P1`:**
    
    $$\begin{pmatrix} 13 & 14 & 17 & 18 \\ 23 & 24 & 27 & 28 \\ 53 & 54 & 57 & 58 \\ 63 & 64 & 67 & 68 \end{pmatrix}$$
se sobreentiende la idea para `P2` y `P3`... 

Ese es el reparto que haría el programa sobre dicho ejemplo, y mencioné que se hace de forma cíclica, pero esa descripción no hace mucha justicia al **estándar de oro para álgebra lineal densa en memoria distribuida**, que será detallada en su correspondiente apartado [[2D Block-Cyclic]].

#### **¿Por qué este reparto es óptimo para el ejemplo?**
Cuando HPL resuelve el sistema de ecuaciones (mediante eliminación gaussiana / factorización LU), va despejando incógnitas **desde la esquina superior izquierda hacia la inferior derecha**. Cada franja que ya se resolvió queda "tachada" y no se vuelve a tocar.


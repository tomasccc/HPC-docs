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

Ese es el reparto que haría el programa sobre dicho ejemplo, y mencioné que se hace de forma cíclica, pero esa descripción no hace mucha justicia al **estándar para álgebra lineal densa en memoria distribuida**, que será detallada en su correspondiente apartado [[2D Block-Cyclic]].
****
### **¿Por qué este reparto es óptimo para el ejemplo?**
Cuando HPL resuelve el sistema de ecuaciones (mediante eliminación gaussiana / factorización LU), va despejando incógnitas **desde la esquina superior izquierda hacia la inferior derecha**. Cada franja que ya se resolvió queda "tachada" y no se vuelve a tocar.

Siguiendo el ejemplo descrito, supongamos el programa se encuentra en un punto tal que ya se resolvieron las primeras 4 filas y 4 columnas, restando por resolver las no tachadas en la matriz: 

$$\begin{pmatrix} \cancel{11} & \cancel{12} & \cancel{13} & \cancel{14} & \cancel{15} & \cancel{16} & \cancel{17} & \cancel{18} \\ \cancel{21} & \cancel{22} & \cancel{23} & \cancel{24} & \cancel{25} & \cancel{26} & \cancel{27} & \cancel{28} \\ \cancel{31} & \cancel{32} & \cancel{33} & \cancel{34} & \cancel{35} & \cancel{36} & \cancel{37} & \cancel{38} \\ \cancel{41} & \cancel{42} & \cancel{43} & \cancel{44} & \cancel{45} & \cancel{46} & \cancel{47} & \cancel{48} \\ \cancel{51} & \cancel{52} & \cancel{53} & \cancel{54} & \mathbf{55} & \mathbf{56} & \mathbf{57} & \mathbf{58} \\ \cancel{61} & \cancel{62} & \cancel{63} & \cancel{64} & \mathbf{65} & \mathbf{66} & \mathbf{67} & \mathbf{68} \\ \cancel{71} & \cancel{72} & \cancel{73} & \cancel{74} & \mathbf{75} & \mathbf{76} & \mathbf{77} & \mathbf{78} \\ \cancel{81} & \cancel{82} & \cancel{83} & \cancel{84} & \mathbf{85} & \mathbf{86} & \mathbf{87} & \mathbf{88} \end{pmatrix}$$
Es precisamente lo que interesa mostrar el **¿Qué habría pasado con un reparto ingenuo (4 cuadrantes grandes, por ejemplo)? :** 

Si le hubiéramos dado toda la esquina superior izquierda (`11..44`) a `P0`, la superior derecha (`15..48`) a `P1`, la inferior izquierda (`51..84`) a `P2` y la inferior derecha (`55..88`) a `P3`, en este punto **`P0`, `P1` y `P2` ya habrían terminado todo su trabajo y estarían al 0 % de uso**, mientras `P3` tendría que resolver solo toda la submatriz `55..88`.

Esta hipotética distribución trae como desventaja el gran **tiempo muerto de espera**, y es que al comenzar la resolución, mientras **`P0`** trabaja intensamente factorizando su cuadrante superior izquierdo (`11..44`), **`P3`** apenas realiza operaciones de actualización marginales y debe esperar a que la eliminación avance hacia su zona.


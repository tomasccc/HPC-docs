**HPLinpack 2.3 (HPL)** es un programa de prueba (_benchmark_) utilizado a nivel mundial para medir la potencia máxima de cálculo matemático sostenido de una computadora o supercomputadora.

Para un procesador solemos mirar su frecuencia en Gigahercios (GHz). Sin embargo, en computación de alto rendimiento importa más cuántos cálculos reales con números decimales puede completar por segundo.
Esta medida se llama **FLOPS** (*Floating-Point Operations Per Second*).
****
#### **¿Cómo trabaja HPL por dentro?**
HPL crea una matriz cuadrada gigante ($A$) llena de números decimales aleatorios de tamaño $N \times N$, junto con una columna extra de resultados ($b$). 
Todo se genera directamente en la memoria RAM para evitar el cuello de botella de leer archivos  desde el disco duro (aunque leer desde la RAM ya implica un cuello de botella comparándolo con la velocidad interna del procesador, esto se conoce como [[Memory Wall]]).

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
Si tenemos **4 núcleos** (`P0`, `P1`, `P2` y `P3`), los acomodamos en una cuadrícula lógica de $P = 2$ filas por $Q = 2$ columnas:

|**Rejilla de trabajadores (2×2)**|**Columna 0 de núcleos**|**Columna 1 de núcleos**|
|---|---|---|
|**Fila 0 de núcleos**|**`P0`**|**`P1`**|
|**Fila 1 de núcleos**|**`P2`**|**`P3`**|
HPL reparte las 16 baldosas por turnos (de forma cíclica) tanto en vertical como en horizontal:
La regla **2D Block-Cyclic** (bidimensional por bloques cíclicos) consiste en agrupar los datos en baldosas cuadradas de tamaño $NB \times NB$ y repartirlas por turnos tanto hacia la derecha (columnas) como hacia abajo (filas) sobre una rejilla de procesos $P \times Q$ (se puede consultar un ejemplo de esta rejilla en el inciso de [[¿Qué es HPL?]])

El criterio interno de **HPL** funciona en tres pasos:

#### **1. Numerar los bloques**
HPL divide la matriz global de $N \times N$ en bloques cuadrados de tamaño $NB \times NB$ y les asigna un índice de fila $I \in \{0, 1, 2, \dots\}$ y un índice de columna $J \in \{0, 1, 2, \dots\}$. _(Si $N$ no es múltiplo exacto de $NB$, el último bloque del borde derecho o inferior simplemente queda más chica con los números sobrantes)._

#### **2. Asignar cada bloque según $\bmod$**
Para saber a qué proceso $(p, q)$ de la rejilla $P \times Q$ pertenece la baldosa $(I, J)$, HPL calcula el **resto de la división** ($\bmod$):

- **Fila de procesos asignada:** $p = I \bmod P$
    
- **Columna de procesos asignada:** $q = J \bmod Q$

Por ejemplo, si la configuración resulta ser ($N = 20480$, $NB = 256$, rejilla $P = 2 \times Q = 4$), existen $80 \times 80$ baldosas numeradas del `0` al `79`. Si HPL quiere ubicar la baldosa $(I=5, J=6)$, calcula $p = 5 \bmod 2 = 1$ y $q = 6 \bmod 4 = 2$, asignándosela directamente al proceso ubicado en la coordenada $(1, 2)$ de la rejilla.
#### **3. Reservar la RAM**
Una vez definida esa regla de turnos, cada proceso cuenta cuántas filas y columnas le fueron asignadas y reserva únicamente ese espacio en su RAM privada (en el código fuente de HPL esto lo calcula una función llamada `HPL_numroc`):

- Cuando el total de bloques es divisible de forma exacta por $P$ y $Q$ (como $80 / 2 = 40$ filas y $80 / 4 = 20$ columnas), todos los procesos reciben exactamente la misma cantidad de memoria.
    
- Si el total de bloques no fuera divisible de forma exacta (por ejemplo, si hubiera $5$ filas de bloques repartidos entre $P = 2$), los primeros procesos absorben los bloques sobrantes: la fila de procesos $p=0$ recibe $3$ filas de bloques (índices `0, 2, 4`) y la fila $p=1$ recibe $2$ (índices `1, 3`).
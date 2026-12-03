Vamos a explicarlo de momento en referencia a HPL, y al ejemplo citado en el inciso de [[¿Qué es HPL?]].
****
La regla **2D Block-Cyclic** (bidimensional por bloques cíclicos) consiste en agrupar los datos en baldosas cuadradas de tamaño $NB \times NB$ y repartirlas por turnos tanto hacia la derecha (columnas) como hacia abajo (filas) sobre una rejilla de procesos $P \times Q$.

El criterio interno de HPL funciona en tres pasos:

**1. Numerar los bloques**
HPL divide la matriz global de $N \times N$ en bloques cuadrados de tamaño $NB \times NB$ y les asigna un índice de fila $I \in \{0, 1, 2, \dots\}$ y un índice de columna $J \in \{0, 1, 2, \dots\}$. _(Si $N$ no es múltiplo exacto de $NB$, la última baldosa del borde derecho o inferior simplemente queda más chica con los números sobrantes)._

**2. Asignar cada bloque según $\bmod$**



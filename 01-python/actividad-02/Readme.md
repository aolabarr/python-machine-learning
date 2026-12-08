# Actividad 2: Interpolación polinómica y nodos de Chebyshev

Trabajo en grupo realizado por **Nicolás Pérez Marcos**, **Marcelo Meneses Marín** y **Aritz Olabarriaga Santamaria**.

Comparación de cuatro métodos de interpolación (baricéntrica, Lagrange, Newton y splines cúbicos naturales) sobre tres funciones:

- f(x) = sin(x) en [0, 2π]
- f(x) = 1 / (1 + 25x²) en [-1, 1] (función de Runge)
- f(x) = e^(−20x²) en [-1, 1]

Cada método se evalúa con 11 y 21 nodos, tanto equiespaciados como de Chebyshev, comparando el error máximo y el tiempo de cálculo. También se analiza cómo crece el tiempo de cada método con el número de nodos.

**Resultados principales:**
- Con nodos equiespaciados, los métodos polinómicos sufren el fenómeno de Runge: el error en los extremos crece para la función de Runge con 11 nodos.
- Los nodos de Chebyshev reducen ese error.
- Los splines cúbicos mantienen errores bajos con cualquier tipo de nodo.
- Baricéntrica y splines son los más rápidos; Lagrange y Newton crecen claramente con el número de nodos.

El informe (`Actividad_2_informe.pdf`) desarrolla el análisis completo.
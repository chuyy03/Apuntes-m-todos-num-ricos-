# Apuntes de Métodos Numéricos (basado en Chapra)

Compendio de notas teóricas, fórmulas clave y criterios de selección de algoritmos basados en *Métodos Numéricos para Ingenieros* de Steven C. Chapra.

## Estructura del repositorio

- `01-tipos-de-error/` — Cifras significativas, exactitud vs. precisión y fuentes de error.
- `02-metodos-de-raices/` — Métodos cerrados y abiertos para ecuaciones no lineales $f(x) = 0$.
- `03-sistemas-de-ecuaciones/` — Métodos directos e iterativos para sistemas lineales y no lineales.
- `04-interpolacion-y-ajuste/` — Regresión por mínimos cuadrados e interpolación polinomial.
- `05-derivacion-e-integracion/` — Diferenciación numérica y fórmulas de Newton-Cotes / cuadratura.

---

## 1. Tipos de error

En ingeniería, el valor real y el valor numérico aproximado se relacionan mediante:

$$\text{Valor verdadero} = \text{Valor aproximado} + \text{Error verdadero}$$

* **Error verdadero ($E_t$):** Diferencia entre el valor verdadero y la aproximación.
* **Error relativo porcentual verdadero ($\varepsilon_t$):**

$$\varepsilon_t = \left| \frac{\text{Valor verdadero} - \text{Valor aproximado}}{\text{Valor verdadero}} \right| \times 100\%$$

* **Error aproximado ($\varepsilon_a$) y criterio de paro:** Cuando no se conoce el valor verdadero, se compara la aproximación actual con la anterior:

$$\varepsilon_a = \left| \frac{\text{Aproximación actual} - \text{Aproximación anterior}}{\text{Aproximación actual}} \right| \times 100\%$$

Si $\varepsilon_a < \varepsilon_s$ (tolerancia porcentual asociada a $n$ cifras significativas mediante $\varepsilon_s = (0.5 \times 10^{2-n})\%$), el resultado cumple con el criterio deseado.
* **Fuentes principales de error:**
  * **Errores de redondeo:** Surgen por representar números con un número finito de dígitos en la computadora (pérdida de significancia por resta de números casi iguales).
  * **Errores de truncamiento:** Surgen al aproximar un procedimiento matemático exacto (como una serie infinita, derivada o integral) con un número finito de términos o pasos.

---

## 2. Métodos de raíces ($f(x) = 0$)

### Métodos cerrados (requieren un intervalo $[x_l, x_u]$ con cambio de signo: $f(x_l) \cdot f(x_u) < 0$)
* **Bisección:** Divide el intervalo a la mitad en cada iteración. Convergencia garantizada y lenta pero segura; el error se reduce a la mitad por paso.
* **Falsa posición (regla falsa):** Estima la raíz mediante una línea recta entre $(x_l, f(x_l))$ y $(x_u, f(x_u))$. Suele ser más rápida que bisección, pero puede estancarse si una función es muy curva en un extremo.

### Métodos abiertos (requieren uno o dos valores iniciales; no exigen encerrar la raíz)
* **Punto fijo:** Reescribe $f(x) = 0$ como $x = g(x)$ e itera $x_{i+1} = g(x_i)$. Converge si $|g'(x)| < 1$ cerca de la raíz.
* **Newton-Raphson:** Usa la pendiente (primera derivada) de $f(x)$:

$$x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)}$$

Tiene convergencia cuadrática cerca de la raíz, pero puede divergir si $f'(x_i) \approx 0$, en puntos de inflexión o con malas estimaciones iniciales.
* **Secante:** Aproxima la derivada usando dos puntos anteriores sin requerir $f'(x)$ analítica.
* **Método de la secante modificado:** Evita evaluar $f'(x)$ usando una pequeña perturbación $\delta x$ en el mismo punto actual.

---

## 3. Sistemas de ecuaciones

### Sistemas lineales ($[A]\{x\} = \{b\}$)
* **Métodos directos (solución exacta salvo redondeo en un número finito de pasos):**
  * **Eliminación de Gauss simple:** Elimina incógnitas hacia adelante para obtener un sistema triangular superior y resuelve por sustitución hacia atrás.
  * **Gauss con pivoteo parcial:** Intercambia filas para colocar el mayor elemento en valor absoluto en la diagonal, reduciendo errores de división entre números pequeños o cero.
  * **Factorización LU:** Descompone $[A] = [L][U]$ (triangular inferior y superior), permitiendo resolver múltiples vectores $\{b\}$ de forma eficiente.
* **Métodos iterativos (parten de un vector inicial $\{x^{(0)}\}$ y refinan):**
  * **Gauss-Seidel:** Actualiza cada incógnita usando los valores más recientes ya calculados en la misma iteración. Converge de forma confiable en matrices diagonalmente dominantes.

### Sistemas no lineales
* Extensión de **Newton-Raphson multivariable**, donde la derivada escalar se sustituye por la **matriz Jacobiana** $[J]$ y se resuelve un sistema lineal en cada iteración.

---

## 4. Interpolación y ajuste de curva

### Ajuste de curva (regresión por mínimos cuadrados)
Se usa cuando los datos tienen **ruido o error experimental**; la curva no pasa necesariamente por todos los puntos, sino que minimiza la suma de los cuadrados de los residuos:

$$S_r = \sum_{i=1}^{n} (y_i - f(x_i))^2$$

* **Regresión lineal y polinomial:** Ajusta rectas o polinomios de grado $m$ mediante ecuaciones normales.
* **Regresión lineal múltiple y no lineal:** Modela respuestas en función de varias variables independientes o funciones no polinomiales (como exponenciales o potencias, a veces linealizables).

### Interpolación
Se usa cuando los datos son **precisos** y se busca estimar valores intermedios construyendo una función que pase exactamente por los puntos dados:
* **Polinomios de Newton en diferencias divididas:** Útil para agregar puntos de forma incremental y evaluar en múltiples puntos.
* **Polinomios de Lagrange:** Expresión directa basada en los puntos dados, práctica para formulación compacta.
* **Trazadores (Splines) cúbicos:** Evitan las oscilaciones extremas de polinomios de alto grado ajustando polinomios cúbicos por tramos con continuidad en primera y segunda derivada.

---

## 5. Derivación e integración numérica

### Derivación numérica
Estima derivadas a partir de valores tabulados o evaluaciones de función mediante diferencias finitas (hacia adelante, hacia atrás y centradas). Las **diferencias centradas** ofrecen mayor precisión para un mismo tamaño de paso $h$, y la **extrapolación de Richardson** mejora aún más el orden del error.

### Integración numérica
Aproxima $\int_a^b f(x)\,dx$:
* **Regla del trapecio (simple y compuesta):** Aproxima el área bajo la curva con trapecios; error de orden $O(h^2)$ en su forma compuesta.
* **Reglas de Simpson (1/3 y 3/8, simples y compuestas):** Ajustan parábolas o polinomios cúbicos; Simpson 1/3 compuesto tiene error de orden $O(h^4)$ para $n$ subintervalos pares.
* **Integración de Romberg:** Aplica extrapolación de Richardson a la regla del trapecio para obtener alta precisión de forma sistemática.
* **Cuadratura de Gauss (Gauss-Legendre):** Elige nodos y pesos óptimos en lugar de puntos equiespaciados para lograr alta exactitud con pocas evaluaciones de $f(x)$.
# Apuntes-m-todos-num-ricos-

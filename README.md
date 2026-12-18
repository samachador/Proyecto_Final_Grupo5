# Grupo 5. Tiro parabólico con arrastre

Simulador en Python (Jupyter / Google Colab) de un proyectil lanzado por un motor eléctrico, con resistencia del aire. El programa busca el ángulo de mayor alcance, muestra la trayectoria en una tabla de texto y permite comparar dos configuraciones distintas.

## Cómo correr el notebook

1. Abre `proyecto\_tiro\_parabolico.ipynb` en **Jupyter** o súbelo a **Google Colab**.
2. Ejecuta todas las celdas en orden (Colab: *Entorno de ejecución → Ejecutar todas*; Jupyter: *Run → Run All Cells*). Cada función tiene una celda de prueba justo debajo.
3. Ejecuta la celda `probar()` para ver los casos de resultado conocido (`OK` / `ERROR`).
4. La **última celda** (`menu()`) abre el menú interactivo y pide los datos por teclado.
Solo usa la librería estándar (`math`), así que no hay que instalar nada.

## Qué modela

|Área|Qué se calcula|Función|
|-|-|-|
|**Eléctrica**|Velocidad inicial a partir de la energía del motor|`velocidad\_inicial`|
|**Química**|Densidad del aire (ley de gases ideales) y masa del proyectil según su material|`densidad\_aire`, `masa\_proyectil`|
|**Mecánica**|Gravedad, arrastre, trayectoria, alcance y altura máxima|`coeficiente\_b`, `simular`|

### Ecuaciones

* **Velocidad inicial (eléctrica):**
$\\tfrac12 m v\_0^2 = \\eta,E\_{el} ;\\Rightarrow; v\_0 = \\sqrt{\\dfrac{2,\\eta,E\_{el}}{m}}$
* **Densidad del aire (química):** $\\rho = \\dfrac{P,M}{R,T}$, con $M = 0.02897$ kg/mol y $R = 8.314$ J/(mol·K).
* **Masa del proyectil (química):** $m = \\rho\_{mat}\\cdot\\tfrac43\\pi r^3$ (esfera de acero, aluminio o plomo).
* **Modelo base (mecánica):**
$\\dot v\_x = -b,v\_x \\qquad \\dot v\_y = -g - b,v\_y$, donde $b = \\dfrac{\\text{arrastre}}{m}$.
* **Integración:** método de Euler con paso $\\Delta t = 0.001$ s.
En cada paso: $v \\leftarrow v + a,\\Delta t$ y $x \\leftarrow x + v,\\Delta t$, hasta que $y < 0$ (suelo) o se llega al límite de pasos.

### Por qué se linealizó el arrastre usando $v\_0$ en `coeficiente\_b`

El arrastre real de una esfera en aire es **cuadrático**: $F = \\tfrac12,\\rho,C\_d,A,v^2$.
Pero el enunciado pide un modelo **lineal**, $F = k,v$, para que $\\dot v = -b,v$.

Para pasar de uno a otro se escribe $v^2 = v\\cdot v$ y **una de las dos $v$ se evalúa en la rapidez inicial $v\_0$**:

$$k = \\tfrac12,\\rho,C\_d,A,v\_0 \\qquad\\Rightarrow\\qquad b = \\frac{k}{m}$$

* Ventaja: el modelo coincide exactamente con el arrastre real en el instante del lanzamiento y mantiene la forma simple que pide el enunciado.
* Limitación: al frenarse el proyectil, el arrastre real (cuadrático) baja más rápido que el lineal, así que **el modelo sobreestima el arrastre** y el alcance calculado es algo menor que el real. Por eso el programa lanza una alerta cuando $v\_0$ supera la velocidad del sonido (343 m/s), donde el modelo deja de ser confiable.

## Menú interactivo

|Opción|Qué hace|
|-|-|
|1|**Definir sistema:** pide energía \[J], eficiencia, material, radio \[m], temperatura \[°C] y presión \[Pa]. Valida formato y rango; si el dato es inválido, lo vuelve a pedir.|
|2|**Simular:** pide un ángulo (0 = buscar el mejor) y calcula alcance, altura máxima y tiempo de vuelo.|
|3|**Ver tabla:** imprime la trayectoria con una fila cada *N* pasos.|
|4|**Ver alertas:** velocidad inicial, ángulo poco óptimo, alcance bajo/alto y pérdida por arrastre.|
|5|**Ver resumen:** máximos, mínimos, paso de parada y valores finales.|
|6|**Guardar / comparar escenarios:** guarda el resultado como A o B y los muestra lado a lado.|
|7|**Salir.**|

Una opción inválida (por ejemplo `9` o `abc`) muestra un aviso y vuelve al menú, sin detener el programa.

## Ejemplo de salida

Datos: 500 J, η = 0.5, acero, radio 0.01 m, 20 °C, 101325 Pa.

```
Sistema listo: masa = 32.88 g, v0 = 123.31 m/s, b = 0.3334 1/s

Listo. Ángulo usado: 24° | alcance: 309.36 m | altura máxima: 62.59 m

   paso |    t \[s] |     x \[m] |     y \[m] |   v \[m/s]
-------------------------------------------------------
      0 |     0.00 |      0.00 |      0.00 |    123.31
   1000 |     1.00 |     95.78 |     38.23 |     85.29
   2000 |     2.00 |    164.39 |     57.28 |     58.93
   3000 |     3.00 |    213.55 |     62.59 |     41.42
   4000 |     4.00 |    248.76 |     58.04 |     30.86
   5000 |     5.00 |    273.99 |     46.44 |     25.68
   6000 |     6.00 |    292.06 |     29.79 |     24.09
   7000 |     7.00 |    305.01 |      9.52 |     24.30
   7429 |     7.43 |    309.36 |      0.00 |     24.63  <- impacto

\[VELOCIDAD - NORMAL] v0 = 123 m/s.
\[ÁNGULO - ÓPTIMO] 24° está muy cerca del mejor (24°).
\[ALCANCE - MEDIO] 309.4 m.
\[ARRASTRE] El aire reduce el alcance un 80 % respecto al vacío (pérdida grande).

----- RESUMEN DE LA SIMULACIÓN -----
Altura máxima        : 62.59 m
Altura mínima        : 0.00 m
Rapidez máxima       : 123.31 m/s
Rapidez mínima       : 24.03 m/s
Paso de parada       : 7429 (motivo: suelo)
Alcance final        : 309.36 m
Tiempo final         : 7.43 s
Rapidez final        : 24.63 m/s
```

Comparación de dos escenarios (misma energía, acero contra aluminio):

```
Dato                       Escenario A     Escenario B
------------------------------------------------------
Material                         acero        aluminio
Masa \[kg]                        0.033           0.011
Velocidad inicial \[m/s]         123.312         210.261
Coeficiente b \[1/s]              0.333           1.653
Ángulo usado \[°]                    24               8
Alcance \[m]                    309.364         125.408
Altura máxima \[m]               62.588          11.287
Tiempo de vuelo \[s]              7.428           3.572

Mayor alcance: A
```

Resultado interesante: el aluminio sale más rápido (es más liviano), pero el arrastre lo frena mucho más ($b$ es 5 veces mayor), así que con la misma energía llega menos lejos. Sin aire, el ángulo óptimo sería 45° en ambos casos; con arrastre baja a 24° y 8°.

## Estructura del notebook

Cada función está en su propia celda, con su prueba justo debajo y un docstring que indica qué **recibe** y qué **devuelve**.

`es\_numero` → `leer\_numero` → `leer\_material` → `densidad\_aire` → `masa\_proyectil` → `velocidad\_inicial` → `coeficiente\_b` → `simular` → `buscar\_mejor\_angulo` → `imprimir\_tabla` → `calcular\_resumen` → `imprimir\_resumen` → `crear\_sistema` → `definir\_sistema` → `ejecutar\_simulacion` → `generar\_alertas` → `guardar\_escenario` → `comparar\_escenarios` → `probar` → `mostrar\_menu` → `menu`

Detalles que pide el enunciado:

* **Límite de pasos:** el `while` de `simular` usa un contador y se detiene al llegar a `MAX\_PASOS` (200 000) aunque el proyectil no haya tocado el suelo.
* **Validación:** `texto.replace('.', '', 1).isdigit()` antes de `float()`, más comprobación de rango.
* **Alertas:** `if / elif / else` por umbrales y operador ternario (`x if condición else y`).
* **Escenarios:** diccionarios (`escenarios = {"A": ..., "B": ...}`) y una lista de campos recorrida con `for`.

## Limitaciones

* El arrastre está linealizado en $v\_0$ (ver arriba), así que es una aproximación.
* El método de Euler tiene un pequeño error numérico (por ejemplo, 10.187 m en vez de 10.194 m en un caso sin aire); es suficiente para este proyecto.
* Solo se prueban ángulos enteros de 1° a 89° y proyectiles esféricos; no hay viento ni cambio de densidad con la altura.


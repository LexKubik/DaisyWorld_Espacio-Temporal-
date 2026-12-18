# Daisyworld Espacio-Temporal 🌼🌎

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LexKubik/DaisyWorld_Espacio-Temporal-/blob/main/margaritas_v6.ipynb)

Extensión espacial de *Daisyworld*, el modelo climático de Watson y Lovelock (1983). El sistema original de ecuaciones diferenciales ordinarias (EDO) pasa a ser un sistema acoplado de ecuaciones en derivadas parciales (EDP). Con él estudiamos cómo dos especies de margaritas compiten por el territorio y, al hacerlo, regulan la temperatura del planeta.

**Autores:** Benjamín Beissinger, Alex Kri e Ignacio Romero Orrego
Departamento de Ingeniería Matemática, FCFM, Universidad de Chile

📄 [Póster](poster.pdf) · 🖥️ [Presentación](presentacion.pdf) · 📓 [Notebook](margaritas_v6.ipynb)

![Evolución de la temperatura y de las margaritas en el plano](animaciones/daisyworld_plano.gif)

## Modelo

Las incógnitas son la densidad de margaritas blancas $\alpha_b$, la de negras $\alpha_n$ y la temperatura $T$, sobre $\Omega=[0,L]^2$ con condiciones de borde periódicas (un toro):

```math
\begin{aligned}
\partial_t \alpha_b &= \alpha_b\,(\beta(T)\,s-\gamma) + D_b\,\nabla^2(\alpha_b-\kappa\,\alpha_n)\\
\partial_t \alpha_n &= \alpha_n\,(\beta(T)\,s-\gamma) + D_n\,\nabla^2(\alpha_n-\kappa\,\alpha_b)\\
C\,\partial_t T &= \tfrac{S}{4}\,(1-A) - \sigma T_K^4 + K\,\nabla^2 T
\end{aligned}
```

donde

```math
s = 1-\alpha_b-\alpha_n,\qquad A=\alpha_b A_b+\alpha_n A_n+s A_s,\qquad \beta(T)=\max\{0,\,1-k\,(T-T_{\mathrm{opt}})^2\}
```

- $s$ es el suelo desnudo, $A$ el albedo local y $T_K$ la temperatura en Kelvin.
- Las margaritas blancas reflejan la radiación y enfrían; las negras la absorben y calientan.
- $\kappa$ es la difusión cruzada, que representa la competencia entre especies.
- La radiación $S$ es máxima en el ecuador, oscila lentamente y tiene ruido. La mortalidad $\gamma$ también tiene ruido local.

## Método numérico

- **Espacio:** diferencias finitas centradas de 5 puntos, de orden $h^2$, en una malla de 100 × 100.
- **Tiempo:** Euler explícito, de orden $\Delta t$.
- **Estabilidad:** la difusión cruzada limita el paso temporal a

```math
\Delta t \le \frac{h^2}{4D(1+\kappa)} \approx 4.17
```

En las simulaciones usamos $\Delta t = 0.05$.

## Resultados

Con los parámetros y la semilla del notebook:

- Ambas especies coexisten y forman parches que crecen, chocan y compiten por el espacio.
- Tras un transiente, la temperatura media oscila entre −1 y 2 °C, cerca de la óptima ($T_{\mathrm{opt}}=2.5$ °C). Sin flores oscilaría entre −6 y −2 °C.
- La autorregulación del modelo original se conserva de forma cualitativa, aunque con un equilibrio distinto al de la EDO.

![Evolución proyectada sobre un globo](animaciones/daisyworld_globo.gif)

*El globo es solo una visualización: la simulación se resuelve sobre un toro, no sobre una esfera.*

## Cómo ejecutarlo

La primera celda instala las dependencias que falten: NumPy, Matplotlib, Cartopy, tqdm e imageio-ffmpeg. La primera vez se necesita conexión a internet. El notebook completo tarda unos 5 minutos en un computador personal.

### Google Colab

1. Abre el notebook con el botón «Abrir en Colab» de arriba.
2. Elige **Entorno de ejecución → Ejecutar todas**.

### VS Code

1. Instala Python y las extensiones *Python* y *Jupyter*.
2. Clona el repositorio:

   ```bash
   git clone https://github.com/LexKubik/DaisyWorld_Espacio-Temporal-.git
   ```

3. Abre `margaritas_v6.ipynb`, elige tu kernel de Python y ejecuta todas las celdas.

Las figuras y animaciones se guardan en la carpeta `figuras/`.

## Cómo experimentar

| Qué cambiar | Dónde | Opciones |
|---|---|---|
| Temperatura inicial | `modo_inicial` (sección 3) | `"planetarias"`, `"homogenea"`, `"ruido"`, `"parches"` |
| Distribución aleatoria de flores | `SEMILLA` (sección 3) | cualquier entero no negativo |
| Parámetros físicos, biológicos y numéricos | clase `Parametros` (sección 1) | por ejemplo `kappa`, `T_opt`, `N`, `pasos` |

Si cambias `N`, `L`, `dt`, la difusión o `kappa`, revisa las cotas de estabilidad que imprime la sección 1.

## Contenido del repositorio

| Archivo o carpeta | Descripción |
|---|---|
| `margaritas_v6.ipynb` | Versión actual del código |
| `poster.pdf`, `presentacion.pdf` | Material de presentación |
| `animaciones/` | Animaciones en MP4 y GIF |
| `Simulaciones/` | Simulaciones con otras mallas y tiempos, de versiones anteriores |
| `Referencias.zip` | Bibliografía |
| `margaritas_v0.ipynb` a `margaritas_v5.ipynb` | Versiones anteriores |

La v6 reorganiza el código y mejora las figuras de la v5, sin cambiar el modelo, los parámetros ni el esquema numérico. La notación sí cambia: ahora `alpha_b` son las **blancas** y `alpha_n` las **negras**; en la v5, `alpha_b` eran las negras.

## Referencias

1. A. J. Watson y J. E. Lovelock, «Biological homeostasis of the global environment: the parable of Daisyworld», *Tellus B*, vol. 35, n.º 4, pp. 284-289, 1983.
2. W. Von Bloh, A. Block y H.-J. Schellnhuber, «Self-stabilization of the biosphere under global change: a spatio-temporal daisyworld model», *Tellus B*, vol. 49, n.º 3, pp. 249-262, 1997.
3. A. J. Wood, G. J. Ackland, J. G. Dyke, H. T. P. Williams y T. M. Lenton, «Daisyworld: A review», *Reviews of Geophysics*, vol. 46, n.º 1, RG1001, 2008.
4. K. W. Morton y D. F. Mayers, *Numerical Solution of Partial Differential Equations: An Introduction*, Cambridge University Press, 2005.

---

Proyecto realizado en el curso MA5307 - Análisis Numérico de Ecuaciones en Derivadas Parciales, semestre Otoño 2026.

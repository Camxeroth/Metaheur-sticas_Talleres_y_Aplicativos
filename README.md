<div align="center">

# Metaheurísticas: Talleres y Aplicativos

### Portafolio computacional de optimización combinatoria sobre problemas de enrutamiento
**Ciencia de Datos e Inteligencia Artificial · Periodo 2026-2S**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)

</div>

---

## Resumen ejecutivo

Colección de talleres, retos y actividades sobre **metaheurísticas aplicadas al Problema del Agente Viajero (TSP)**. Recorre desde métodos exactos y constructivos hasta búsqueda local iterada, recocido simulado y búsqueda tabú, con énfasis en la **reproducibilidad** y la comparación bajo **presupuestos de evaluación**.

## Competencias desarrolladas

- Modelado de problemas de rutas y verificación de factibilidad.
- Diseño de vecindarios: intercambio y 2-opt.
- Control de semillas aleatorias y presupuestos computacionales.
- Medición de calidad mediante la brecha respecto al óptimo.

$$\text{Brecha}(\%) = 100 \cdot \frac{f(\pi) - f^*}{f^*}$$

## Catálogo

### Soluciones desarrolladas

| Notebook | Tema | Métodos |
|:--|:--|:--|
| [`Semillas_Multiinicio · Completo`](Metaheuristicas_Taller_Semillas_Multiinicio_Estudiante_Completo_A.ipynb) | Semillas y varios inicios (20 centros) | Programación dinámica, aleatoria, 2-opt, multiinicio |
| [`Taller_ILS · Completo`](Metaheuristicas_U2_T2_S1_Taller_ILS_Estudiante_A_Completo.ipynb) | Sensibilidad de la perturbación (31 ciudades) | Búsqueda local iterada |
| [`Actividad Autónoma 3`](Morocho_Camilo_Metahuristicas_AA3.ipynb) | Mejora de una ruta de reparto | Greedy, recocido simulado, búsqueda tabú |

### Plantillas y retos (sin salidas guardadas)

| Notebook | Tema |
|:--|:--|
| [`TSP 10 ciudades`](Metaheuristicas_Taller_TSP_10_Ciudades_Guiado.ipynb) | Fundamentos del TSP |
| [`Semillas_Multiinicio`](Metaheuristicas_Taller_Semillas_Multiinicio_Estudiante.ipynb) | Reproducibilidad y multiinicio |
| [`Tutorial ILS`](Metaheuristicas_Tutorial_ILS_Guiado.ipynb) | Intensidad de perturbación |
| [`Reto individual ILS`](Metaheuristicas_Tutorial_ILS_Reto_Individual.ipynb) | La ruta del técnico |
| [`Taller ILS`](Metaheuristicas_U2_T2_S1_Taller_ILS_Estudiante.ipynb) | Búsqueda local iterada |
| [`Reto ILS + Recocido`](Metaheuristicas_U2_T2_S1_Reto_ILS_Recocido_Estudiante.ipynb) | Estrategia híbrida en 80 ciudades |
| [`Recocido y Tabú`](Taller_Recocido_Tabu.ipynb) | Metaheurísticas de trayectoria |

## Resultados destacados

### 1. Ruta de reparto: 31 nodos

Óptimo de referencia: **42 106 m**. Semilla 42 y 301 evaluaciones por metaheurística.

| Método | Distancia (m) | Mejora (m) | Brecha |
|:--|--:|--:|--:|
| Greedy (inicial) | 50 174 | — | 19.16 % |
| **Recocido simulado** | **49 170** | **1 004** | **16.78 %** |
| Búsqueda tabú | 49 243 | 931 | 16.95 % |

Configuración: recocido con T₀ = 1000, α = 0.99 y 300 pasos; tabú con 30 iteraciones, 10 vecinos y tenencia 3.

### 2. ILS: efecto del presupuesto

Promedio de 42 ejecuciones por presupuesto (6 semillas × 7 intensidades).

| Evaluaciones | Brecha media |
|--:|--:|
| 1 000 | 57.58 % |
| 10 000 | 3.03 % |
| 20 000 | **1.16 %** |

En las ejecuciones mostradas con 1 000 evaluaciones, la primera búsqueda local consume todo el presupuesto, por lo que la intensidad de perturbación no influye. Con 20 000 se alcanza el óptimo de referencia en varias ejecuciones.

### 3. Multiinicio: 20 centros

Seis semillas y 3 000 evaluaciones por estrategia. Referencia exacta: **67.77**.

| Estrategia | Mejor | Promedio |
|:--|--:|--:|
| Aleatoria | 108.13 | 115.27 |
| Un inicio + 2-opt | 69.13 | 71.14 |
| **Cinco inicios + 2-opt** | **67.77** | **69.21** |
| Greedy + 2-opt | 67.77 | 69.74 |

## Ejecución

```bash
git clone https://github.com/Camxeroth/Metaheur-sticas_Talleres_y_Aplicativos.git
cd Metaheur-sticas_Talleres_y_Aplicativos
pip install numpy pandas matplotlib jupyter
jupyter notebook
```

Los notebooks también pueden abrirse en Google Colab. Se recomienda ejecutar las celdas en orden.

## Alcance y limitaciones

- Los resultados corresponden a instancias específicas y no permiten generalizar la superioridad de un método.
- La comparación entre recocido y tabú utiliza una sola semilla.
- Los experimentos de intensidad son de ajuste exploratorio; requieren validación en instancias independientes.
- Igualar evaluaciones no equivale a igualar tiempo de cómputo.

## Referencias

- Kirkpatrick, S., Gelatt, C. D., & Vecchi, M. P. (1983). Optimization by simulated annealing. *Science*, 220(4598), 671–680.

## Autor

**Camilo Morocho**

---

> Repositorio académico. Las plantillas corresponden a material de la asignatura.

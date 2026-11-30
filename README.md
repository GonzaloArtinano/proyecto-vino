# Calidad del vino con un perceptrón multicapa: sigmoide frente a ReLU

Proyecto final de Aprendizaje Automático (Grado en Ingeniería Matemática, UFV, curso 2025–2026).
Autor: Gonzalo Artíñano Márquez.

Se predice la calidad de un vino (baja, media o alta) a partir de su análisis químico con un perceptrón multicapa. Hay una red para los vinos tintos y otra para los blancos. Se comparan dos activaciones en la capa oculta: **sigmoide** y **ReLU**.

**Artículo final:** [`articulo/articulo.pdf`](articulo/articulo.pdf)

## Estructura del repositorio

```
proyecto-vino/
├── data/                              # Datos originales (Wine Quality, UCI)
│   ├── winequality-red.csv
│   └── winequality-white.csv
├── entrega2_mlp_sigmoide.ipynb        # Entrega 2: análisis exploratorio y red con sigmoide
├── entrega3_sigmoide_vs_relu.ipynb    # Entrega 3: los tres experimentos sigmoide vs ReLU
├── figuras/                           # Figuras generadas por los cuadernos
├── resultados/                        # Resultados numéricos (CSV) de la Entrega 3
│   ├── validacion_cruzada.csv         #   500 redes de la validación cruzada 5×5
│   └── prueba_modelo_final.csv        #   modelos finales en prueba, 10 semillas
├── articulo/                          # Artículo LaTeX de la entrega final
│   ├── articulo.tex
│   ├── referencias.bib
│   └── articulo.pdf
└── requirements.txt                   # Dependencias con versiones fijadas
```

## Datos

*Wine Quality*, UCI Machine Learning Repository (Cortez et al., 2009, licencia CC BY 4.0):
https://archive.ics.uci.edu/dataset/186/wine+quality

Los ficheros ya están incluidos en `data/`, así que no hace falta descargarlos.

## Cómo reproducir los resultados

1. Instalar Python 3.11 o superior (se ha usado 3.13) y las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

2. Abrir los cuadernos y ejecutar todas las celdas en orden:

   ```bash
   jupyter notebook
   ```

   - `entrega2_mlp_sigmoide.ipynb` tarda unos segundos.
   - `entrega3_sigmoide_vs_relu.ipynb` entrena unas 600 redes en paralelo con `joblib` y tarda **unos 7 minutos** con 12 núcleos (más en equipos con menos núcleos).

   Todas las semillas están fijadas (`SEMILLA = 39`), así que se obtienen exactamente las mismas cifras. Las versiones de las librerías están fijadas porque otra versión de scikit-learn podría cambiar ligeramente los resultados.

3. (Opcional) Compilar el artículo, que usa las figuras de `figuras/`:

   ```bash
   cd articulo
   latexmk -pdf articulo.tex
   ```

## Experimentos de la Entrega 3

| | Qué se hace |
|---|---|
| **1. Comparación directa** | La red de la Entrega 2 (8 neuronas ocultas) con las dos activaciones, en la misma partición. Curvas de aprendizaje y estado de la capa oculta. |
| **2. Validación cruzada 5×5** | Sobre los datos de entrenamiento: 4, 8, 16, 32 y 64 neuronas × 2 activaciones × 25 evaluaciones. Comparación emparejada con el test *t* corregido de Nadeau y Bengio (2003). |
| **3. Modelo final** | El mejor tamaño (16 neuronas) evaluado una sola vez en prueba, con 10 semillas de inicialización. |

## Resultados principales

F1 macro en validación cruzada 5×5 (16 neuronas, media ± desviación típica):

| | Sigmoide | ReLU | *p* (test corregido) |
|---|---|---|---|
| Tintos | 0,573 ± 0,030 | 0,572 ± 0,036 | 0,96 |
| Blancos | 0,566 ± 0,022 | 0,578 ± 0,018 | 0,13 |

Aciertos en el conjunto de prueba (16 neuronas, media de 10 semillas):

| | Sigmoide | ReLU | Decir siempre la categoría más frecuente |
|---|---|---|---|
| Tintos | 62,4 % | 66,3 % | 47,1 % |
| Blancos | 59,4 % | 59,4 % | 45,1 % |

**Conclusión:** ReLU optimiza mejor (baja el error de entrenamiento más deprisa y no se queda en mesetas), pero ninguna diferencia en la capacidad de generalización es estadísticamente significativa. La ventaja de ReLU en la partición de prueba de los tintos no se confirma en validación cruzada. Con una sola capa oculta y datos estandarizados, la elección de la activación es secundaria.

## Uso de herramientas de IA

Se ha usado Claude Opus 5.5 (Anthropic), a través de Claude Code, como apoyo para el código y la redacción. El detalle está en la sección correspondiente del artículo.

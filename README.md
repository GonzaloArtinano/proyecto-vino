# Calidad del vino con un perceptrón multicapa

Proyecto final de Aprendizaje Automático (Grado en Ingeniería Matemática).

Se predice la calidad de un vino (baja, media o alta) a partir de su análisis químico con un perceptrón multicapa. Hay una red para los vinos tintos y otra para los blancos. En la Entrega 2 la capa oculta usa activación **sigmoide**; en la Entrega 3 se probará **ReLU** y se compararán.

## Datos

*Wine Quality*, UCI Machine Learning Repository (Cortez et al., 2009, licencia CC BY 4.0):
https://archive.ics.uci.edu/dataset/186/wine+quality

Los ficheros `winequality-red.csv` y `winequality-white.csv` ya están incluidos en la carpeta `data/`, así que no hace falta descargarlos.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook entrega2_mlp_sigmoide.ipynb
```

Ejecutar todas las celdas en orden. La semilla está fijada (`SEMILLA = 39`), así que los resultados son siempre los mismos.

## Resultados de la Entrega 2

| | Aciertos de la red | Decir siempre la categoría más frecuente |
|---|---|---|
| Tintos | 61,8 % | 47,1 % |
| Blancos | 59,6 % | 45,1 % |

# Clasificador de requisitos de software

Proyecto final de la Experiencia Educativa de Inteligencia Artificial.
Universidad Veracruzana Región Xalapa, Facultad de Estadística e Informática.
Autora: Mariana Soria Vázquez

## Descripción
Modelo que clasifica requisitos de software en cuatro categorías (Funcional, Rendimiento, Seguridad y Usabilidad) usando Bag of Words y comparando Naive Bayes contra Random Forest. Incluye una interfaz en Gradio para clasificar requisitos nuevos.

## Archivos
- `ClasificacionRequisitos_SoriaVazquez.ipynb`: notebook con el análisis, los experimentos, la evaluación y la interfaz.
- `nfr.txt`: conjunto de datos PROMISE NFR.
- `Articulo_ClasificacionRequisitos_SoriaVazquez.pdf`: artículo con los resultados.

## Cómo ejecutarlo
1. Abrir el notebook en Google Colab.
2. Ejecutar la primera celda y subir el archivo `nfr.txt` cuando lo pida.
3. Ejecutar las demás celdas en orden. La última abre la interfaz.

## Dependencias
Python 3, pandas, scikit-learn, matplotlib y gradio (ya incluidas en Colab o se instalan dentro del notebook).

## Datos
https://www.kaggle.com/datasets/iamsouvik/software-requirements-dataset

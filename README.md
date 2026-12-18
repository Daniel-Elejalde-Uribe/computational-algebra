# Álgebra Lineal Numérica: Subespacios, Condicionamiento y Restauración

Repositorio académico con dos notebooks de Python (orientados a Google Colab) dedicados al estudio experimental de métodos de álgebra lineal numérica: aproximación por subespacios latentes mediante SVD, análisis de sensibilidad espectral en sistemas mal condicionados y formulación de degradación documental.

## Autores

- **Daniel Elejalde Uribe**
- **Santiago Suarez Astaiza** 

## Resumen del contenido

- **Notebook 1 — Subespacios latentes y condicionamiento numérico:** clasificación de dígitos MNIST mediante bases ortonormales SVD y análisis de sensibilidad en sistemas de Vandermonde (`V` de `12x12`), contrastando el comportamiento empírico con la cota de `κ₂(V)`.
- **Notebook 2 — Formulación base para restauración documental:** síntesis de degradación polinomial de iluminación sobre `skimage.data.page()` (`128x128`) para comparar la señal original frente a la observación perturbada `b`.

## Entorno y reproducción

```bash
pip install numpy matplotlib scikit-image tensorflow

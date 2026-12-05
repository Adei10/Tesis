# Códigos de Tesis: Modelo Cosmológico Regge-Teitelboim

Este repositorio contiene los notebooks de Wolfram Mathematica utilizados para el análisis numérico y de estabilidad del modelo de Regge-Teitelboim (RT) con una brana FRW embebida en un espacio de Minkowski 5D.

Además de los códigos, hay una carpeta llamada `Capturas` que contiene imágenes de los outputs, las gráficas y los resultados arrojados por los scripts.

## Contenido del repositorio

### 1. `Comparativa_CDMvsRT.nb`
Este script realiza el ajuste estadístico por mínimos cuadrados (análisis de χ²) para el modelo RT y lo compara con el modelo estándar ΛCDM plano.
* Carga los datos observacionales de cronómetros cósmicos para H(z).
* Define la ecuación cúbica del modelo RT y la expresión de ΛCDM.
* Usa `NMinimize` para encontrar los mejores parámetros (H0, Ωm, ΩΛ), aplicando restricciones físicas.
* Imprime en pantalla los parámetros óptimos, el χ² mínimo y el reducido.
* Genera una gráfica superponiendo los datos con barras de error y las curvas de ambos modelos.

### 2. `Modelo_RT.nb`
Este script se encarga del análisis de perturbaciones y estabilidad del modelo.
* Define la geometría de la brana (vectores tangentes, métrica inducida, símbolos de Christoffel, vector normal y curvatura extrínseca).
* Calcula tensores de curvatura (Riemann, Ricci, Einstein) y verifica numéricamente la consistencia geométrica (Gauss-Codazzi).
* Linealiza la ecuación de movimiento alrededor del fondo cosmológico para obtener los coeficientes de la perturbación escalar normal.
* Extrae los coeficientes α_i y los evalúa sobre el fondo cósmico (usando los parámetros obtenidos en el código anterior) para generar las funciones β_i(a).
* Grafica la evolución de estos coeficientes en función del factor de escala para analizar el comportamiento y la estabilidad del modelo.

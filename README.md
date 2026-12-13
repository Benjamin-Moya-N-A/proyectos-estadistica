En este repo estarán los códigos/ppts o informes respectivos asociados a los proyectos que he realizado durante este tiempo, donde presento un mini resumen con la pregunta que se realiza y los resultados obtenidos ;)
# Proyectos

🔭 Clasificación de líneas espectrales estelares mediante ML para el curso de deep learning

📁 /proyecto-espectros

¿Cómo saber, a partir del espectro de una estrella, si corresponde a una absorción o a una emisión?

Ese fue el problema a resolver: clasificar automáticamente líneas de espectros estelares en absorción o emisión. La base de datos original no traía esta clasificación etiquetada, por lo que primero se construyó el etiquetado usando los algoritmos Find Peaks y Derivate, validando que ambos detectaran correctamente los picos antes de modelar.

Luego se generaron ventanas sobre la longitud de onda y el flux para alimentar distintos modelos. El mejor resultado lo obtuvo una CNN 1D + GRU, con una precisión cercana al 94%, destacando por su estabilidad y rapidez frente a las demás arquitecturas probadas.
#### Herramientas: Python, TensorFlow/Keras, Polars/Pandas

📁 /proyecto-readmisiones hospitalarias

¿Qué variables nos pueden ayudar a predecir la readmisión de las personas con insuficiencia cardíaca?

En una primera instancia exploramos la base de datos (simulada), revisando valores nulos y atípicos, y analizamos la relación de las variables clínicas con el objetivo (readmisión en 30 días). Mediante tests no paramétricos (Mann-Whitney U), se comprobó que los pacientes readmitidos presentan valores de **BNP** significativamente mayores y un **puntaje de adherencia al tratamiento** significativamente menor.

Posteriormente, se prepararon los datos (división 80/20, escalamiento y selección de las 6 variables más relevantes mediante ANOVA F) y se entrenaron tres modelos de clasificación con búsqueda por grilla y validación cruzada de 10 folds: **KNN**, **LDA** y **Árbol de Decisión**.

Todos los modelos superaron la línea base de clase mayoritaria (58.8% de accuracy). En el conjunto de prueba (600 pacientes), **LDA** alcanzó el mejor **ROC-AUC (0.6855)** (y 0.6718 en validación cruzada), seguido por **KNN** (0.6728) y **Árbol de Decisión** (0.6519, aunque con la mayor sensibilidad: 42.1%). Al comparar los 10 folds con los tests de **Friedman** (p = 0.4066) y **Wilcoxon** con corrección de Bonferroni, no se encontraron diferencias estadísticamente significativas entre los tres modelos. Tanto los coeficientes del **LDA** como la importancia del **Árbol** confirman que el **BNP** y el **puntaje de adherencia al tratamiento** son los factores más influyentes para anticipar la readmisión.

🌌 Clasificación automática de morfología galáctica mediante Deep Learning *(en desarrollo)*

📁 /proyecto-Morfologia de galaxias

¿Cómo clasificar automáticamente la morfología de galaxias en 10 categorías a partir de imágenes astronómicas de sondeos masivos?

Este proyecto trabaja sobre el dataset **Galaxy10 DECaLS** (17,736 imágenes RGB de 256×256 en bandas ópticas *g, r, z*, sin valores faltantes) con el objetivo de automatizar la catalogación morfológica frente al cuello de botella de la inspección visual. A partir de la revisión bibliográfica (tomando como guía a Le et al., 2025), se diseñó un pipeline progresivo de redes neuronales convolucionales (**Custom CNN → ResNet50 → EfficientNetB5 con Transfer Learning**), incorporando aumento de datos con invarianza rotacional y recorte central calibrado (*Center Crop*) para reducir el ruido de fondo y atender el desbalance de clases.

En esta primera etapa se completó la presentación del marco teórico y el **Análisis Exploratorio de Datos (EDA)**: se extrajeron 12 características fotométricas, estructurales y morfológicas (intensidades RGB, índices de color, filtros Sobel/Canny/LoG, elipticidad, asimetría rotacional y radio de media luz), se inspeccionaron outliers por saturación y artefactos del detector, y se aplicó análisis de correlación de Spearman junto con reducción de dimensionalidad (**PCA**, capturando 87.37% de la varianza en 4 componentes, **t-SNE**, **UMAP** y agrupación en 4 macro-categorías). El solapamiento continuo observado entre las 10 clases respalda el paso al modelado directo sobre imágenes con CNNs.
#### Herramientas: Python, astroNN, h5py, NumPy, Pandas, SciPy, scikit-image, Matplotlib/Seaborn

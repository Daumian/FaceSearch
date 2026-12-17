# 🔎🙂 FaceSearch

Colab sencillo para encontrar una cara entre un montón de fotos personales.

1. Elegimos un zip (o carpeta) de fotos de Drive.
2. Detecta y recorta todas las caras (InsightFace) y las guarda en Drive con el nombre de su foto, por tandas y con caché.
3. Subimos una foto de una cara y devuelve el top 3 y la lista de otras fotos parecidas, cortada por un umbral ajustable.

Abrir `buscar_mi_cara.ipynb` en Colab con GPU T4.

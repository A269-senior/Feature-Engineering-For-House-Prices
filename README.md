# House Prices

Predicción de precios de viviendas para la competición de Kaggle  
[House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

---

## Sobre el proyecto

Este proyecto construye un modelo de machine learning para predecir el precio de venta de viviendas a partir de variables como tamaño, calidad, ubicación y otras características del inmueble.

## Qué incluye

- Limpieza de datos
- Imputación de nulos
- Feature engineering
- PCA y clustering
- Target encoding
- Modelo con XGBoost
- Generación de `submission.csv`

## Resultado

- CV RMSE local: `0.11725`
- Kaggle public score: `0.12615`

## Uso rápido

```python
!pip -q install category_encoders xgboost
```

```python
from google.colab import files
uploaded = files.upload()
```

Después solo hay que ejecutar el notebook o el script principal para generar `submission.csv`.

## Tecnologías

Python · Pandas · NumPy · Scikit-learn · XGBoost · Google Colab · Kaggle

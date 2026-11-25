# Detección de fraude con tarjeta de crédito

Proyecto de Machine Learning: clasificación binaria de transacciones con tarjeta (fraude / no fraude).

## Datos

Dataset **Credit Card Fraud Detection** (Machine Learning Group, ULB), disponible en Kaggle:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Las carpetas `Data` y `Models` no están en el repositorio: `creditcard.csv` pesa ~150 MB y el resto de archivos se generan al ejecutar los notebooks. Para ejecutar el proyecto, crear la carpeta `Data/Raw`, descargar `creditcard.csv` y colocarlo en `Data/Raw/creditcard.csv`.

## Estructura

```
Proyecto_final_ml/
├── 00_split.ipynb            Separación train / test estratificada (80/20)
├── 01_EDA.ipynb              Análisis exploratorio (solo con train)
├── 02_preprocessing.ipynb    Transformaciones y escalado (ajustado solo con train)
├── 03_ModelSelection.ipynb   Comparación, optimización y evaluación final del modelo
├── requirements.txt
├── Data/                     (no incluida en el repositorio)
│   ├── Raw/       creditcard.csv (original), train.csv, test.csv
│   └── Cleaned/   train_clean.csv, test_clean.csv
└── Models/                   (no incluida en el repositorio)
                   scaler.sav, modelo_final.sav, columnas_modelo.sav
```

## Cómo ejecutarlo

1. Instalar las librerías: `pip install -r requirements.txt`
2. Colocar `creditcard.csv` en `Data/Raw/`.
3. Ejecutar los notebooks en orden (00 → 01 → 02 → 03) desde la carpeta principal del proyecto, porque las rutas son relativas a ella.

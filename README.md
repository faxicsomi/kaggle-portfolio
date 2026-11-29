# Kaggle Portfolio

Soluciones de competencias de [Kaggle](https://www.kaggle.com/carlodavid): machine learning tabular, NLP, vision por computadora, series de tiempo y optimizacion. Futuro estudiante de Ingenieria en IA y Ciencia de Datos.

## Resultados

| Competencia | Tipo | Mejor modelo | Metrica | v1 | Mejor score |
| --- | --- | --- | --- | --- | --- |
| Predicting Credit Card Fraud (Playground S6E11) | Clasificacion tabular | Arboles poco profundos (LightGBM/XGBoost) + target encoding + digitos + GLM, mezcla por rangos | ROC AUC (mas alto = mejor) | 0.94644 | 0.94991 |
| Spaceship Titanic | Clasificacion tabular | Imputacion logica + CatBoost/LightGBM | Accuracy | 0.80313 | 0.80453 |
| House Prices | Regresion | Mezcla Lasso, Ridge, LightGBM, XGBoost, CatBoost | RMSE del log (mas bajo = mejor) | 0.12468 | 0.12152 |
| Titanic | Clasificacion tabular | Supervivencia de grupo familiar + Random Forest | Accuracy | 0.76555 | 0.79186 |
| Digit Recognizer (MNIST) | Vision por computadora | 3 CNN con data augmentation (Keras, GPU) | Accuracy | 0.98821 | 0.99610 |
| Disaster Tweets | NLP | Fine-tuning de RoBERTa (GPU) | F1 | 0.80294 | 0.83083 |
| Housing Prices (Kaggle Learn) | Regresion | Mezcla de 5 modelos | MAE en dolares (mas bajo = mejor) | 12,707 | 12,476 |
| Store Sales | Series de tiempo | Nivel reciente + patron semanal | RMSLE (mas bajo = mejor) | 0.41459 | 0.41459 |

## Proximo

Santa 2026 (optimizacion, da medallas): validador propio y merge verificado en 126,692 instrucciones; siguiente paso, un solver propio. Mejoras de Store Sales con LightGBM y variables de calendario.

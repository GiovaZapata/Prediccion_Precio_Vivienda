# Predicción de Precios de Bienes Raices en Australia - Regresión Avanzada

## Índice

- [Índice](#índice)
- [Introducción](#introducción)
  - [Métodos Utilizados](#métodos-utilizados)
  - [Tecnologías](#tecnologías)
- [Descarga y Configuración](#descarga-y-configuración)
  - [Requisitos Previos](#requisitos-previos)
  - [Cómo Ejecutar](#cómo-ejecutar)
- [Declaración del Problema](#declaración-del-problema)
  - [Objetivo Comercial](#objetivo-comercial)
  - [Preparación de Datos:](#preparación-de-datos)
  - [Construcción y Evaluación del Modelo](#construcción-y-evaluación-del-modelo)
  - [Conclusiones](#conclusiones)
    - [Linear Regression](#Linear-Regression)
    - [Lasso Regression](#Lasso-Regression)
    - [Ridge Regression](#rige-regression)
    - [Random Forest Regressor](#random-forest-regressor)
    - [XGBoost Regressor](#xgboost-regressor)
    - [Las Variables Más Significativas Son:](#las-variables-más-significativas-son)

## Introducción

El proyecto tiene como objetivo analizar y modelar los precios de venta de viviendas utilizando el conjunto de datos Ames Housing Dataset. La base de datos contiene información detallada sobre propiedades residenciales, incluyendo variables estructurales, materiales de construcción, ubicación, calidad y condiciones del inmueble.
A través de un proceso de análisis exploratorio de datos (EDA), se examinan, valores atípicos, correlaciones y distribuciones relevantes. Posteriormente, se realiza la limpieza, transformación y preparación del conjunto de datos para entrenar varios modelos predictivos.
Se aplican diferentes técnicas de regresión (Lineal, Ridge, Lasso, Random Forest y XGBoost), evaluadas mediante métricas estadísticas como RMSE y R², con el propósito de identificar el modelo más preciso para estimar el precio de venta de una vivienda.
Finalmente, se selecciona el modelo XGBoost como el más eficiente, mostrando el mejor desempeño predictivo y una capacidad superior para capturar relaciones no lineales entre las variables. Este análisis proporciona una visión integral del proceso de modelado, desde la exploración inicial hasta la interpretación final de resultados.

### Métodos Utilizados

    1. Linear Regression
    2. Lasso Regression
    3. Ridge Regression
    4. Random Forest Regressor
    5. XGBoost Regressor

### Tecnologías

* Python
* Pandas
* numpy 
* matplotlib 
* seaborn 
* scikit-learn 
* xgboost 
* statsmodels

## Descarga y Configuración

### Requisitos Previos

Este proyecto necesita que Anaconda esté instalado en la computadora o alguna otra interface como visual estudio y python.

Para más detalles sobre la instalación, visite: https://docs.anaconda.com/anaconda/install/index.html, https://code.visualstudio.com/docs, https://docs.python.org/3/download.html 

### Cómo Ejecutar

Puede descargar el código fuente clonando este repositorio usando Git:

1. Abra su aplicación Terminal favorita (Unix, Linux o Macos), como Terminal, Comando, Consola, iTerm2, etc.

2. Clone el repositorio

```bash
git clone https://github.com/GiovaZapata/Prediccion_Precio_Vivienda.git
```

3. Instale las dependencias

```bash
pip install -r requirements.txt
```

3. Abra el archivo notebook **MDSv6_ML_P1_Regresion Avanzada.ipynb.ipynb** en Anaconda.

```bash
jupyter notebook MDSv6_ML_P1_Regresion Avanzada.ipynb.ipynb
```

## Declaración del Problema

Determinar el precio de una vivienda en base a diferentes variables utilizando la base de datos de Ames Housing Dataset


### Objetivo Comercial

Desarrollar un modelo predictivo confiable que permita estimar el precio de venta de una vivienda en funcion a diferentes variables para optimizar la toma de decision en estrategias de evaluacion de inmueble, inversion y financiamiento inmobiliario


---

### Preparación de Datos:

1. Limpieza de Datos y Análisis de Datos Faltantes.
2. Análisis y Tratamiento de Valores Atípicos.
3. Derivación de Columnas Categóricas.
4. Análisis Univariable.
5. Análisis Bivariable.
6. Análisis Multivariable.

### Construcción y Evaluación del Modelo

1. División de datos de entrenamiento y prueba.
2. Escalado de Características - StandardScaler.
3. Ingeniería y Selección de Características usando RFE y el Factor de Inflación de Varianza.
4. Preparación del modelo usando OLS & Regresión Lineal.
5. Modelos de Regularización Ridge, Lasso y ElasticNet.
6. Análisis de Residuos.
7. Evaluación y Valoración del Modelo.
8. Predicción.
9. Conclusión y Análisis Final.

### Conclusiones

El proyecto demuestra cómo la aplicación de técnicas de análisis exploratorio, limpieza, regularización y modelado predictivo avanzado permite construir modelos sólidos y explicativos del precio de venta de viviendas. lo que permite determinar el precio de una vivienda cuando se introduja nueva inforamcion de forma eficiente.

### Conclusions

R2_Score for Linear regresion is 0.914
R2_Score for Lasso regresion is 0.908
R2_Score for Ridge regresion is 0.911
R2_Score for RandomForest regresion is 0.884
R2_Score for XGBoost regresion is 0.917

#### Linear Regression

* **Optimal Lambda Value:** 20.0
* **R2 Score Train:**  0.914
* **R2 Test Score:**   0.75
* **RMSE Test:**       0.213

#### Lasso Regression

* **Optimal Lambda Value:** 0.005
* **Variables Retenidas:**  86
* **R2 Score Train:**  0.908
* **R2 Test Score:**   0.892
* **RMSE Test:**       0.1418

#### Ridge Regression

* **Optimal Lambda Value:** 20.0
* **R2 Score Train:** 0.911
* **R2 Test Score:**  0.877
* **RMSE Test:**      0.151

#### Random Forest Regressor

* **max_depthe:** 16
* **min_samples_split:** 2
* **n_estimators:** 300
* **R2 Score Train:**  0.884
* **R2 Test Score:**   0.882
* **RMSE Test:**       0.147

#### XGBoost Regressor

* **colsample_bytree:** 0.8
* **learning_rate:** 0.05
* **max_depth:** 4
* **n_estimators:** 700
* **subsample:** 0.8
* **R2 Score Train:**  0.917
* **R2 Test Score:**   0.903
* **RMSE Test:**       0.134

#### Las Variables Más Significativas Son:

* OverallQual
* GrLivArea
* GarageFinish_Unf
* GarageCars
* ExterQual_TA
* FullBath
* YearBuilt


# Análisis Predictivo – Default de Préstamos

Este proyecto corresponde al Examen 1 de la materia **Análisis Predictivo** y fue realizado en grupo.

El objetivo principal es predecir la **probabilidad de default** de un préstamo antes de aprobarlo, utilizando un enfoque de **análisis exploratorio de datos (EDA)** sobre un dataset con información demográfica, financiera y crediticia de solicitantes.

---

## Contenido del repositorio

- `loan_data.csv`: dataset utilizado (descargado de Kaggle)
https://www.kaggle.com/datasets/taweilo/loan-approval-classification-data 
- `EDA_Default_Prestamos.ipynb`: notebook en Google Colab con el análisis exploratorio completo
https://colab.research.google.com/drive/12VA7zhIBtvs-wIkF2S-azaQ4qUAGaQHM?usp=sharing 

---

## Dataset

- **Fuente**: [Loan Approval | Classification – Kaggle](https://www.kaggle.com/datasets/)
- **Tamaño**: 44.993 préstamos × 14 variables
- **Calidad**: no contiene valores faltantes, pero sí outliers en edad (hasta 144 años) e ingresos
- **Balance de clases**: 22.2% préstamos en default vs 77.8% pagados

### Variables principales

- **Demográficas**: edad, género, educación, ingresos, experiencia laboral, tipo de vivienda  
- **Del préstamo**: monto, propósito, tasa de interés, Loan-to-Income Ratio (LTI)  
- **Crediticias**: historial crediticio, credit score, defaults previos  
- **Target**: `loan_status` → 1 = default, 0 = pagado

---

## 🔍 Análisis exploratorio (EDA)

La notebook incluye:

- **Exploración inicial**: dimensiones, tipos de variables, distribución del target
- **Análisis demográfico**: edad, ingresos, educación, género, experiencia, vivienda
- **Análisis del préstamo**: propósito, tasa de interés, LTI
- **Análisis crediticio**: historial, score, defaults previos
- **Análisis multivariado**: correlaciones, relaciones con `loan_status`
- **Tratamiento de outliers**: filtrado de edades >100 y top 5% de ingresos

---

## 📊 Principales hallazgos

- **LTI** y **tasa de interés** son las variables más predictivas del default
- Préstamos para **consolidación de deudas** y **gastos médicos** tienen mayor riesgo
- Edad, género y credit score tienen baja correlación con el default
- El dataset está **moderadamente desbalanceado** (22% default), lo cual se debe considerar en el modelado

---

## ⚙️ Herramientas utilizadas

- Python: `pandas`, `numpy`, `matplotlib`, `seaborn`
- Google Colab para desarrollo

---

## 👥 Autores

Trabajo realizado en grupo como parte de la cursada de Análisis Predictivo.

# 📈 Asignación Inteligente de Leads

> Optimización de la asignación de leads comerciales mediante Analítica Avanzada y Optimización Matemática.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Polars](https://img.shields.io/badge/Polars-Data%20Processing-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-green)
![Optimization](https://img.shields.io/badge/Optimization-Linear%20Programming-red)

---

# 📌 Descripción del Proyecto

En muchas organizaciones financieras, la generación de clientes potenciales (leads) supera ampliamente la capacidad operativa del equipo comercial.

Asignar los leads únicamente por orden de llegada o mediante reglas simples genera diversos problemas:

- Baja tasa de conversión.
- Uso ineficiente de los recursos comerciales.
- Incremento del costo por adquisición.
- Contacto con clientes de baja probabilidad de compra.
- Saturación de determinados canales de atención.

Este proyecto propone un sistema de **Asignación Inteligente de Leads** que combina modelos predictivos con optimización matemática para decidir **qué cliente debe ser contactado, por qué canal y por qué gestor**, maximizando el valor esperado del negocio.

---

# 🎯 Objetivo

Diseñar un motor de decisión capaz de:

- Estimar la probabilidad de contacto efectivo.
- Estimar la probabilidad de conversión.
- Calcular el valor esperado de cada lead.
- Asignar automáticamente los leads considerando restricciones reales del negocio.

---

# 🏦 Caso de Negocio

Se consideran tres líneas de productos financieros:

- Tarjetas de Crédito
- Préstamos Personales
- Créditos Vehiculares

Cada producto posee:

- capacidades operativas distintas
- costos de contacto diferentes
- restricciones comerciales
- presupuestos limitados

La solución busca maximizar el beneficio esperado respetando dichas restricciones.

---

# 🧠 Arquitectura de la Solución

El proyecto está compuesto por dos motores principales.

## 1. Motor Predictivo

Modela la probabilidad de éxito utilizando Machine Learning.

Entre sus funciones:

- limpieza de datos
- feature engineering
- entrenamiento del modelo
- scoring de clientes
- estimación de probabilidad de contacto
- estimación de probabilidad de conversión

---

## 2. Motor de Optimización

Una vez obtenidas las probabilidades, se resuelve un problema de optimización donde se decide:

- qué cliente contactar
- qué producto ofrecer
- qué canal utilizar
- qué gestor asignar

considerando restricciones como:

- capacidad del Call Center
- capacidad del canal ADC
- presupuesto
- número máximo de contactos
- reglas comerciales
- políticas de negocio

---

# ⚙️ Metodología

El flujo general es el siguiente:

```
Datos
      │
      ▼
Preprocesamiento
      │
      ▼
Feature Engineering
      │
      ▼
Modelo Predictivo
      │
      ▼
Scoring de Leads
      │
      ▼
Optimización Matemática
      │
      ▼
Asignación Inteligente
```

---

# 📂 Estructura del Proyecto

```
.
├── code/
│   ├── EDA_preparation_data.ipynb
│   ├── Inferencia_Causal.ipynb
│   ├── optimizacion.ipynb
│   └── img/
│
├── data/
│   └── (datasets no incluidos)
│
├── README.md
└── requirements.txt
```

---

# 🛠 Tecnologías Utilizadas

- Python
- Polars
- Pandas
- Scikit-Learn
- NumPy
- Matplotlib
- Jupyter Notebook

Optimización:

- PuLP / OR-Tools *(según implementación)*

---

# 📊 Variables Analizadas

Algunas variables utilizadas durante el modelamiento incluyen:

- características demográficas
- historial comercial
- comportamiento financiero
- producto ofrecido
- canal de contacto
- probabilidad de contacto
- probabilidad de conversión

---

# 📈 Resultados Esperados

La implementación del modelo permite:

- aumentar la tasa de conversión
- reducir el costo operativo
- mejorar la utilización del Call Center
- asignar recursos de forma óptima
- maximizar el retorno esperado de las campañas comerciales

---

# 🚀 Posibles Mejoras

- Modelos de Gradient Boosting (XGBoost / LightGBM)
- Optimización multiobjetivo
- Reinforcement Learning para asignación dinámica
- Simulación Monte Carlo
- Dashboard en Power BI
- Automatización del pipeline

---

# 👤 Autor

**Luis Alberto Huamayalli Soto**

Estudiante de Estadística e Informática  
Universidad Nacional Agraria La Molina (UNALM)

LinkedIn: *https://www.linkedin.com/in/luis-huamayalli-a4b489332/*

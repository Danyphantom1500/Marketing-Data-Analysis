# Marketing-Data-Analysis

# 📈 Prueba Paid Media: Inferencia Causal con GeoLift

> **Autor:** Luis Daniel Estrada  
> **Fecha:** Julio 2025  
> **Objetivo:** Medir el efecto incremental real de campañas publicitarias a nivel geográfico utilizando controles sintéticos.

## 🚀 Introducción

En el marketing digital, la medición del impacto real de las campañas es un desafío constante. Las empresas suelen depender de modelos de atribución tradicionales (*last-click*, *multi-touch*), los cuales **no logran distinguir la correlación de la causalidad**. 

Para tomar decisiones estratégicas más certeras y determinar el efecto incremental más cercano a la realidad, este proyecto implementa **GeoLift**. Esta herramienta utiliza el método de **control sintético e inferencia causal** para aislar el impacto de la estrategia en las ventas de tiendas físicas a nivel estatal [cite: 1].

---

## 🛠️ Metodología del Experimento

El desarrollo de la prueba se estructuró en 4 fases clave [cite: 1]:

### 1. Preparación de Datos 🧹
Se recopilaron datos históricos de ventas diarias a nivel estatal desde 2023 hasta finales de agosto de 2025. 
*   **Variables clave:** Fecha, Canal de Venta, Estado e Importe.
*   **Limpieza:** Se identificaron y aislaron *outliers* generados por temporalidades fuertes (como el Buen Fin y la época decembrina) para mantener la estabilidad de la serie de tiempo.

### 2. Análisis de Potencia (Power Analysis) ⚡
Paso crucial antes de la ejecución para identificar:
*   El número óptimo de estados para el grupo de tratamiento.
*   La duración mínima del experimento.
*   La selección de los estados de control para construir un **gemelo sintético** que sea lo más similar posible durante el periodo de entrenamiento.

### 3. Implementación 🚀
Lanzamiento de la campaña publicitaria exclusivamente en los estados seleccionados para el grupo de tratamiento.

### 4. Análisis de Resultados 📊
Uso del modelo probabilístico de GeoLift para obtener intervalos de confianza y estimar el efecto causal real de la campaña, alejándonos de respuestas determinísticas engañosas.

---

## 📍 Grupo de Tratamiento

El análisis de potencia determinó que la intervención se aplicara en los siguientes **12 estados** [cite: 1]:

`Aguascalientes` | `Campeche` | `Coahuila` | `Colima` | `Durango` | `Jalisco` | `Nayarit` | `San Luis Potosí` | `Sinaloa` | `Tabasco` | `Tamaulipas` | `Zacatecas`

---

## 🎯 Resultados Clave

La prueba se ejecutó en un periodo estable (junio a septiembre), sin alteraciones estacionales, asegurando un entorno de evaluación limpio [cite: 1].

*   📈 **Impacto Incremental:** Se detectó un **incremento del 0.2%** en el grupo tratamiento durante el primer mes de la prueba.
*   ✅ **Significancia Estadística:** Los resultados están respaldados por un **p-Valor < 0.05**.

### Optimizaciones del Modelo
Dado que se trata de un *lift* (incremento) pequeño, fue necesario robustecer el modelo [cite: 1]:
1.  **Modelo Ridge:** Se aplicó para corregir discrepancias entre el test y el control sintético en la etapa pre-test, eliminando sesgos y permitiendo que el modelo detecte diferencias sutiles en el periodo de tratamiento.
2.  **Iteraciones:** Se aumentó el número de iteraciones para maximizar la exactitud del cálculo del p-Valor.

---

## 💻 Tecnologías Utilizadas

*   **Lenguaje:** R
*   **Modelado Causal:** `GeoLift`
*   **Data Wrangling:** `tidyverse`, `dplyr`, `lubridate`, `zoo`
*   **Visualización:** `ggplot2`, `plotly`
*   **Series de Tiempo:** `forecast`, `prophet`

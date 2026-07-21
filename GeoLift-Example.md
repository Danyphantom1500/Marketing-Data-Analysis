Prueba Paid Media
================
Luis Daniel Estrada
2025-07-09

- [Introduction](#introduction)
- [Metodología](#metodología)
  - [1. Preparación de datos](#1-preparación-de-datos)
  - [2. Análisis de potencia y selección de
    regiones](#2-análisis-de-potencia-y-selección-de-regiones)
  - [3. Implementación del
    experimento](#3-implementación-del-experimento)
  - [4. Análisis de resultados](#4-análisis-de-resultados)
- [Preparación de datos](#preparación-de-datos)
  - [Outliers](#outliers)
- [Visualización de datos](#visualización-de-datos)
  - [Tienda Fisica](#tienda-fisica)
- [Grupo Tratamiento](#grupo-tratamiento)
- [Análisis de resultados GeoLift](#análisis-de-resultados-geolift)
  - [Tienda Fisica](#tienda-fisica-1)
    - [4:1](#41)
- [Power analysis](#power-analysis)
  - [Tienda Física](#tienda-física)
- [Resultados](#resultados)

# Introduction

En el marketing digital, la medición del impacto real de las campañas es
un desafío constante. Es común que las empresas dependan de modelos de
atribución (last-click, multi-touch, entre otros) para determinar el
impacto que tienen las campañas publicitarias en los ingresos del
negocio, sin embargo, estos modelos no logran distinguir la correlación
de la causalidad, lo que puede provocar tomar decisiones estrategicas no
tan certeras.

Para determinar el efecto incremental más cercano a la realidad
utilizamos la herramienta GeoLift, que utiliza el método de control
sintético e inferencia causal para aislar el impacto de la estrategia en
las ventas a nivel geográfico.

<figure>
<img src="Imagenes/Control_Sintetico.png" alt="Synthetic Control" />
<figcaption aria-hidden="true">Synthetic Control</figcaption>
</figure>

# Metodología

Para llevar a cabo el experimento, llevamos a cabo la siguiente serie de
pasos clave.

## 1. Preparación de datos

El primer paso fue recopilar datos históricos de ventas diarias a nivel
estatal desde 2023 hasta el 30 de agosto de 2025. La estructura de los
datos es la siguiente:

- Fecha

- Canal de Venta

- Estado

- Importe

## 2. Análisis de potencia y selección de regiones

El siguiente paso es realizar un análisis de potencia. Este paso es
crucial para:

- Identificar el número óptimo de estados para el grupo tratamiento
  (donde se implementará la intervención).

- Determinar la duración mínima del experimento.

- Selección de los estados para el grupo control y tratamiento, de
  manera que en el periodo de entrenamiento sean lo más similares
  posibles.

El resultado de este análisis será la elección de los grupos control y
tramiento, además del periodo que debería de durar la prueba. El
objetivo es contruir el grupo tratamiento y su gemelo sintético con el
que se evaluará.

## 3. Implementación del experimento

Una vez definidos los grupos, lanzamos la campaña en los estados de
tratamiento.

## 4. Análisis de resultados

Una vez finalizado el periodo de prueba, analizamos los datos para
etimar el efecto causal de la campaña. A diferencia de los métodos
determinísticos que dan una única respuesta, el modelo probabilistico de
GeoLift nos proporcionó un intervalo de confianza.

# Preparación de datos

    ##        fecha des_CanalVenta estado imp_Venta
    ## 1 2024-01-08            App oaxaca  4579.623
    ## 2 2024-01-09            App oaxaca  5417.682
    ## 3 2024-01-10            App oaxaca  7740.145
    ## 4 2024-01-11            App oaxaca  2179.394
    ## 5 2024-01-12            App oaxaca  6925.967
    ## 6 2024-01-13            App oaxaca  7683.412

    ## [1] "App"    "Web"    "WebT"   "Tienda"

## Outliers

# Visualización de datos

## Tienda Fisica

Es muy importante analizar visualmente la serie de tiempo que tiene el
ingreso de tienda física para poder entender la estacionalidad y
comportamiento del dato.

La prueba Omnicanal se llevará a cabo en un periodo de tiempo donde no
exsisten temporalidades como buen fin o diciembre, por lo tanto, es
importante que la información en nuestro periodo de entrenamiento
responda adecuadamente con el periodo de test. Esto lo podemos inferir
en base al comportamiento de años anteriores, si en los resultados vemos
que el comportamiento de periodo test en 2025 cambia respecto a años
pasados, habrá que realizar un ajuste al modelo.

![](GeoLift-Example_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

![](GeoLift-Example_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

# Grupo Tratamiento

    ##  [1] "aguascalientes"  "campeche"        "coahuila"        "colima"         
    ##  [5] "durango"         "jalisco"         "nayarit"         "san luis potosi"
    ##  [9] "sinaloa"         "tabasco"         "tamaulipas"      "zacatecas"

# Análisis de resultados GeoLift

## Tienda Fisica

### 4:1

    ## [1] 281

    ## [1] 371

    ## [1] 90

    ## ##################################
    ## #####       Summary       #####
    ## ##################################
    ## 
    ## * Raw Number of Locations: 32
    ## * Time Periods: 371
    ## * Final Number of Locations (Complete): 32

![](GeoLift-Example_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

    ## 
    ## GeoLift Results Summary

    ## ##################################
    ## #####     Test Statistics    #####
    ## ##################################
    ## 
    ## * Average ATT: 327.894
    ## * Percent Lift: 0.3%
    ## * Incremental Y: 358060
    ## * P-value: 0.03
    ## 
    ## ##################################
    ## #####   Balance Statistics   #####
    ## ##################################
    ## 
    ## * L2 Imbalance: 62922.392
    ## * Scaled L2 Imbalance: 0.1383
    ## * Percent improvement from naive model: 86.17%
    ## * Average Estimated Bias: NA
    ## 
    ## ##################################
    ## #####     Model Weights      #####
    ## ##################################
    ## 
    ## * Prognostic Function: NONE
    ## 
    ## * Model Weights:

    ##  * tlaxcala: 0.2269

    ##  * chiapas: 0.19

    ##  * baja california sur: 0.1864

    ##  * yucatan: 0.1401

    ##  * sonora: 0.1081

    ##  * chihuahua: 0.1047

    ##  * michoacan: 0.0354

    ##  * oaxaca: 0.0083

    ## You can include dates in your chart if you supply the end date of the treatment. Just specify the treatment_end_date parameter.

![](GeoLift-Example_files/figure-gfm/unnamed-chunk-7-2.png)<!-- -->

# Power analysis

## Tienda Física

    ## ##################################
    ## #####       Summary       #####
    ## ##################################
    ## 
    ## * Raw Number of Locations: 32
    ## * Time Periods: 371
    ## * Final Number of Locations (Complete): 32

    ## Setting up cluster.

    ## Importing functions into cluster.

    ## Calculating Power for the following treatment group: aguascalientes; campeche; coahuila; colima; durango; jalisco; nayarit; san luis potosi; sinaloa; tabasco; tamaulipas; zacatecas.

![](GeoLift-Example_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

# Resultados

La prueba se esta llevando a cabo en un periodo de tiempo relativamente
estable, entre los meses de junio a septiembre no se encuentra ningun
periodo de “temporalidad”, sino, que la serie de tiempo de ingreso en
tienda física se mantiene estable. Por lo tanto, el periodo de tiempo
utilizado para el entrenamiento del modelo consta de periodos con una
estabilidad similar al periodo de tiempo de prueba.

Con base en este entendido, el resultado que se detectó fue un
**incremento del 0.2%** en el grupo tratamiento en el primer mes de la
prueba. Estos resultados se sustentan con un **p-Valor \< 0.05**. Además
se llevaron a cabo modelos que sustenten este resultado, los cuales son
los siguientes:

1.  **Modelo Ridge:** al ser un resultado con lift muy pequeño es
    recomendable ajustar el periodo pre-test para evitar cualquier sesgo
    en el contro sintético. un modelo Ridge soluciona esto “aumentando”
    el control sintético y tomando cada discrepancia entre el test y
    control sintético y las corrige (eliminando el sesgo), de esta
    manera el fit del modelo mejora y se enfoca en predecir las
    diferencias en el periodo tratamiento, por más pequeñas que estas
    sean.

2.  **Aumento en iteraciones:** al aumentar el número de ns(iteraciones)
    incrementamos la exactitud del p-Valor.

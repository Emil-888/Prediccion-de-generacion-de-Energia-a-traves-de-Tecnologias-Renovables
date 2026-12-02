# ⚡ Análisis y Segmentación de la Matriz de Energías Renovables en Argentina (2011–2020)

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análisis_de_Datos-150458?logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-K--Means-F7931E?logo=scikit-learn)

## Resumen Ejecutivo
Este proyecto analiza la evolución de las energías renovables en Argentina durante el período **2011–2020**, evaluando la relación entre la **potencia instalada (MW)** y la **generación eléctrica efectiva (MWh)** a nivel provincial y por tecnología. Para ello, combina técnicas de aprendizaje supervisado (**Regresión Lineal Simple y Multivariable**) para predecir y cuantificar la generación energética a partir de la capacidad instalada, junto con modelos de aprendizaje no supervisado (**K-Means**) para segmentar perfiles tecnológicos y detectar brechas de eficiencia operativa.

---

## Objetivos del Proyecto
* **Exploración y Limpieza (EDA):** Depuración del registro histórico oficial, separando métricas de flujo (generación) y de stock (potencia instalada).
* **Análisis Comparativo:** Identificación de las tecnologías líderes (Eólica, Solar, Biomasa, Biogás y Pequeños Aprovechamientos Hidroeléctricos - PAH) y su distribución federal en 19 provincias.
* **Aprendizaje Supervisado "Regresión Lineal":** Desarrollo de modelos de regresión lineal simple y multivariable para estimar la generación eléctrica (MWh) en función de la potencia instalada (MW), la tecnología y la ubicación geográfica, evaluando su capacidad explicativa mediante métricas como $R^2$, MAE y RMSE.
* **Aprendizaje no Supervisado "Clustering":** Agrupación de observaciones mediante K-Means para descubrir patrones de rendimiento entre capacidad instalada y energía generada.

---

## Metodología y Pipeline de Datos
1. **Preprocesamiento y Calidad de Datos:**
   * Filtrado de registros no renovables (`Energía nuclear`), consolidando **4.855 registros válidos** sin valores nulos.
   * Auditoría de **444 registros con medición igual a cero**, diferenciando períodos previos a la puesta en marcha de centrales frente a inactividad operativa.
2. **Estructuración del Dataset:**
   * División en dos subconjuntos analíticos: `df_gen` (**2.832 registros** de generación en MWh) y `df_pot` (**2.023 registros** de potencia en MW).
   * Detección de limitación de fuente: la tecnología *Biomasa* presenta registros de generación pero carece de reporte de potencia instalada en la base original.
3. **Modelado Supervisado (Regresión Lineal Simple y Multivariable):**
   * **Consolidación de variables:** Cruce de los subconjuntos `df_pot` y `df_gen` por año, provincia y tecnología (excluyendo *Biomasa* por ausencia de datos de potencia instalada) para construir la matriz de entrenamiento.
   * **Ingeniería de características (*Feature Engineering*):** Codificación de variables categóricas (`One-Hot Encoding` para tecnologías y provincias) y división en conjuntos de entrenamiento y prueba (`train_test_split`).
   * **Entrenamiento y evaluación:** Ajuste de una **Regresión Lineal Simple** (utilizando únicamente la potencia instalada en MW como predictor base) frente a una **Regresión Lineal Multivariable** (incorporando tecnología y temporalidad), comparando su desempeño mediante el coeficiente de determinación ($R^2$), el Error Absoluto Medio (MAE) y la Raíz del Error Cuadrático Medio (RMSE).
4. **Modelado No Supervisado (Clustering con K-Means):**
   * Estandarización de variables (`StandardScaler`) y selección del hiperparámetro $k$ óptimo mediante el método del codo (*Elbow Method*) y coeficiente de silueta para agrupar observaciones según su rendimiento operativo.

---

## Principales Hallazgos (Insights)
* **Crecimiento estructural:** Se observa una fuerte aceleración en la incorporación de potencia eólica y solar hacia el final de la década analizada (2018–2020).
* **Concentración geográfica:** La generación renovable muestra una marcada especialización regional (patagónica para energía eólica y del noroeste/Cuyo para solar).
* **Consistencia de datos:** Separar las unidades de medida (`MW` vs `MWh`) resultó crítico para evitar sesgos en las estadísticas descriptivas y en el entrenamiento del algoritmo de clustering.

### Visualizaciones Clave

#### 1. Evolución de la Generación Eléctrica por Tecnología (2011–2020)
![Distribución de Generación y Potencia](images/dist_gen_vs._pot.png)

#### 2. Relación entre Potencia Instalada (MW) y Generación (MWh)
![Dispersión entre potencia instalada y generación eléctrica](images/rel_gen_pot.png)

#### 3. Segmentación mediante Clustering (K-Means)
![Clusters obtenidos con K-Means](images/clusters.png)

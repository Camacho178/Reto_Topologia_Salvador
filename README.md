# Reto de Topología — Red Logística de Distribución Interplanta

Análisis exploratorio de datos (EDA) y preparación para **Análisis Topológico de Datos (TDA)** sobre la base de datos *Bajada Interplanta 2026*, que contiene registros de movimientos logísticos de distribución de materia prima entre plantas de producción.

El objetivo final del proyecto es **optimizar el abastecimiento de materia prima** hacia líneas críticas de producción mediante la herramienta LNO (optimizador de redes logísticas). Esta primera etapa se enfoca en **entender los datos**, identificar patrones y problemas de calidad, y construir una nube de puntos limpia y normalizada lista para el análisis topológico posterior.

## Contenido del análisis (`EDA.ipynb`)

El notebook está organizado en las siguientes secciones:

1. **Carga de datos y librerías** — lectura del CSV (encoding `latin-1`).
2. **Interpretación de las variables** — las 51 columnas agrupadas en 6 categorías temáticas (identificadores, fechas del viaje, transporte, origen/destino, producto/material y operación en centro de distribución).
3. **Calidad de datos** — tipos, valores faltantes, duplicados y cardinalidad por columna.
4. **Análisis univariado** — distribuciones de variables numéricas (peso, dimensiones, cantidad) y categóricas (plantas, tipo de camión, tipo de servicio).
5. **Análisis temporal** — volumen de remitos por mes/día/semana y tiempo de tránsito.
6. **Análisis bivariado** — relación peso neto vs. bruto, rutas más frecuentes, matriz de flujo origen-destino y correlaciones.
7. **Limpieza de datos para TDA** — eliminación de columnas con >50% de nulos y filas sin variables clave.
8. **Documentación de outliers** — detección por z-score (|z| > 3); **se conservan** por su relevancia topológica.
9. **Selección de variables y métrica** — espacio métrico con `N_ESPESOR`, `N_ANCHO`, `N_CANTIDAD`, `N_PESO_NETO` (se excluye `N_PESO_BRUTO` por redundancia) y distancia **Euclidiana**.
10. **Normalización Z-score** — estandarización con `StandardScaler`.
11. **Reducción de dimensionalidad exploratoria** — proyección 2D con **PCA** y **UMAP** sobre una submuestra.
12. **Construcción de la nube de puntos** — exportación a `point_cloud_tda.npy`.
13. **Matriz de distancias** — sobre una muestra representativa.
14. **Exploración del rango de epsilon** — percentiles de distancia para los complejos simpliciales (Vietoris-Rips / Čech).
15. **Análisis de densidad local** — inverso de la distancia al k-ésimo vecino.
16. **Exportación del dataset limpio** — a `dataset_limpio_tda.csv`.
17. **Conclusiones**.

## Estructura del repositorio

```
.
├── EDA.ipynb        # Notebook principal: EDA + preparación para TDA
├── .gitignore
└── README.md
```

> Los archivos de datos (`*.csv`, `*.npy`) están excluidos del control de versiones (ver `.gitignore`) por su tamaño. Deben colocarse o generarse localmente.

### Archivos de datos (no versionados)

| Archivo | Descripción |
|---|---|
| `Bajada Interplanta 2026.csv` | Dataset de entrada (origen del reto). |
| `dataset_limpio_tda.csv` | Dataset limpio y procesado, generado por el notebook. |
| `point_cloud_tda.npy` | Nube de puntos normalizada (R⁴) para el análisis topológico. |

## Requisitos

- Python 3.10+
- Dependencias principales:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy umap-learn jupyter
```

## Uso

1. Coloca el archivo `Bajada Interplanta 2026.csv` en la raíz del proyecto.
2. Abre y ejecuta el notebook:

```bash
jupyter notebook EDA.ipynb
```

3. Al ejecutarlo se generan `dataset_limpio_tda.csv` y `point_cloud_tda.npy`, junto con las visualizaciones del EDA (distribuciones, rutas, flujos, PCA y UMAP).

## Siguiente etapa

Los entregables (`point_cloud_tda.npy` y `dataset_limpio_tda.csv`) alimentarán el análisis topológico de la red logística (complejos de Vietoris-Rips / Čech, diagramas de persistencia) y la optimización de parámetros del modelo LNO.

## Equipo

- Luis Eduardo Martínez Aguirre
- Arturo Camacho Apolonio
- David Aguirre Ortiz de Montellano
- Daniel Emilio De Pool Oliver
- Álvaro Yeudiel Padilla Lobatón
- Jesús Ricardo Rodríguez Garza

## Profesor del reto

- Salvador Mancilla Hernández

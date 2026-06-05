# TDA sobre Red Logística Interplanta — Versión Simplificada

Análisis topológico de datos (TDA) aplicado a los envíos interplanta de la red logística 2026.
El análisis se divide en dos tracks complementarios que responden preguntas distintas.

---

## Estructura

```
Reto_Topologia_Salvador/
├── TrackA_Simple.ipynb          ← ¿En qué rutas está el problema?
├── TrackB_Simple.ipynb          ← ¿Por qué fallan esas rutas?
├── Notebooks/
│   ├── rutas_criticas_trackA.csv   ← artefacto que conecta Track A → Track B
│   ├── mapper_kde_trackA_simple.html
│   └── mapper_delay_viajes_trackB_simple.html
└── Bajada Interplanta 2026.csv  ← dataset fuente
```

> **Track A debe correrse antes que Track B.** Track B lee `rutas_criticas_trackA.csv`.

---

## Track A — Red logística por ruta

**Archivo:** `TrackA_Simple.ipynb`

### ¿Qué hace?

Aplica TDA sobre la red de rutas origen-destino. Cada punto en el espacio es una **ruta**, descrita por estadísticas agregadas de todos sus viajes. El objetivo es detectar qué rutas tienen un patrón de retraso estructural, no esporádico.

### Pipeline

| Sección | Contenido |
|---------|-----------|
| 1 | Carga del CSV y limpieza: filtros interplanta / OTD / sin ferrocarril, corrección de fechas DD/MM vs MM/DD |
| 2 | Variables de desempeño por viaje: `delay`, `saturacion_ruta` (ventana ±1 día), `carga_relativa` |
| 3 | Agregación a nivel de ruta en ℝ⁷ + escalado con `RobustScaler` |
| 4 | Reducción dimensional: PCA 2D y UMAP 2D coloreados por delay y frecuencia |
| 5 | Diagramas de persistencia H₀/H₁ (Ripser) + barcode |
| 6 | Grafo Mapper (filtro KDE, HTML interactivo) |
| 7 | Identificación de rutas críticas (nodos con delay ≥ p75) y exportación |

### Variables de la nube (ℝ⁷)

| Variable | Descripción |
|----------|-------------|
| `delay_promedio` | Retraso típico de la ruta respecto a su mediana histórica |
| `delay_std` | Impredecibilidad: varianza del retraso |
| `delay_p90` | Peor caso (percentil 90 del retraso) |
| `tiempo_transito_mediano` | Duración típica del tránsito |
| `log_saturacion` | Congestión típica de la ruta (log1p) |
| `log_frecuencia` | Importancia de la ruta (log1p de nº de viajes) |
| `carga_relativa_media` | Nivel medio de utilización del camión |

### Parámetros Mapper (optimizados)

```python
km.Cover(n_cubes=5, perc_overlap=0.40)
AgglomerativeClustering(distance_threshold=4.0, linkage='complete')
```
Resultado: **17 nodos, 17 aristas** — gradiente visible de delay alto a bajo.

### Artefacto de salida

`Notebooks/rutas_criticas_trackA.csv` — tabla con las rutas cuyo delay promedio supera el p75 del grafo Mapper. Es la entrada del Track B.

---

## Track B — Viajes individuales en rutas críticas

**Archivo:** `TrackB_Simple.ipynb`

### ¿Qué hace?

Zoom sobre los viajes individuales de las rutas críticas del Track A. Cada punto en el espacio es un **viaje**, descrito por variables operativas. El objetivo es identificar la condición (turno, día, tipo de camión) que dispara el retraso.

> Track A responde **¿dónde?** → Track B responde **¿por qué?**

### Pipeline

| Sección | Contenido |
|---------|-----------|
| 1 | Misma limpieza que Track A (pipeline idéntico) |
| 2 | Filtro a rutas críticas + variables por viaje en ℝ⁶ |
| 3 | PCA y UMAP coloreados por delay, turno y día de semana |
| 4 | Diagramas de persistencia H₀/H₁ sobre muestra estratificada de 2,000 viajes |
| 5 | Grafo Mapper (filtro delay, HTML interactivo) |
| 6 | Análisis operativo: distribución por turno, día, tipo de camión |
| 7 | Síntesis: condición dominante de fallo por ruta |

### Variables de la nube (ℝ⁶)

| Variable | Descripción |
|----------|-------------|
| `delay` | Retraso del viaje respecto a la mediana de su ruta |
| `delay_relativo` | Delay normalizado por el tránsito mediano de la ruta |
| `log_saturacion` | Congestión en ventana ±1 día (log1p) |
| `carga_relativa` | Peso neto / p95 del peso por tipo de camión |
| `hora_sin` | Componente seno de la hora de salida (codificación cíclica) |
| `hora_cos` | Componente coseno de la hora de salida |

Variables de **anotación** (no entran en la nube, colorean el Mapper):
`turno`, `dia_semana`, `NOMBRE_TIPO_CAMION`, `ruta`

### Parámetros Mapper (optimizados)

```python
km.Cover(n_cubes=6, perc_overlap=0.40)
AgglomerativeClustering(distance_threshold=4.0, linkage='complete')
```
Resultado: **18 nodos, 21 aristas, ratio > 1** — el grafo tiene ciclos, consistente con los H₁ detectados por Ripser.

---

## Dependencias

```
pandas
numpy
matplotlib
seaborn
scikit-learn
umap-learn
ripser
persim
kmapper
networkx
```

Instalar con:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn umap-learn ripser persim kmapper networkx
```

---

## Orden de ejecución

1. Correr **`TrackA_Simple.ipynb`** completo → genera `rutas_criticas_trackA.csv`
2. Correr **`TrackB_Simple.ipynb`** completo → lee ese CSV y produce el análisis operativo

Los HTMLs del Mapper se guardan en `Notebooks/` y se renderizan inline en el notebook via `IFrame`.

---

## Diferencias con las versiones extendidas

Las versiones extendidas (`TrackA_TDA_Red_Logistica.ipynb` y `TrackB_TDA_Viajes_Criticos.ipynb`) incluyen adicionalmente:

- Bootstrap topológico (B=200) para validar significancia de los rasgos H₁
- Comparación Wasserstein entre grupos (rutas críticas vs eficientes / turnos)
- Test de permutaciones para significancia estadística
- Grid de estabilidad de Mapper (9 combinaciones de parámetros)
- Tres filtros de Mapper por notebook (KDE, delay, densidad)

Las versiones simplificadas mantienen el mismo análisis central pero eliminan esas capas de validación estadística para facilitar la lectura y reproducción.

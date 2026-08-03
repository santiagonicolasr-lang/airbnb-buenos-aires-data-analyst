# DESAFIO PROFESIONAL DATA ANALYST

# Airbnb

## Descripción del Proyecto

Este proyecto tiene como objetivo analizar el mercado de **Airbnb** mediante técnicas de exploración, limpieza, transformación y análisis de datos para identificar patrones relevantes y oportunidades de inversión basadas en datos.

El proyecto fue desarrollado como parte del **Desafío Profesional de Data Analyst de Digital House**, dividido en etapas progresivas:

- **Etapa 1:** Análisis Exploratorio de Datos (EDA)
- **Etapa 2:** Limpieza y Transformación de Datos (ETL)
- **Etapa 3:** Visualización y Dashboard

---

# Objetivo General

Comprender el comportamiento del mercado de Airbnb mediante el análisis de propiedades, precios, disponibilidad y reseñas, asegurando al mismo tiempo la calidad y consistencia de los datos para futuras visualizaciones y toma de decisiones.

---

# Versiones y Entorno de Trabajo

Para garantizar la reproducibilidad del proyecto, se detalla a continuación el entorno utilizado:

| Componente | Versión / Herramienta |
|---|---|
| Lenguaje | Python 3.14.2 |
| Entorno de desarrollo | Jupyter Notebook |
| Librerías principales | Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn |
| Herramienta de visualización | Power BI Desktop |
| Sistema operativo | Windows |


---

# Estructura del Proyecto

```text
airbnb-eda/
│
├── data/
│   ├── raw/
│   │   ├── listings.csv
│   │   ├── calendar.csv
│   │   └── reviews.csv
│   │
│   └── processed/
│       ├── listings_clean.csv
│       ├── calendar_clean.csv
│       └── reviews_clean.csv
│
├── notebooks/
│   ├── eda_airbnb.ipynb
│   └── etl_airbnb.ipynb
│
├── outputs/
│   └── graficos/
│
└── README.md
```

---

# Datasets Utilizados

Se trabajó con tres fuentes principales de datos provenientes de Airbnb.

## `listings.csv`
Información general de las propiedades:

- Precio
- Tipo de habitación
- Capacidad
- Ubicación
- Información del anfitrión
- Amenities
- Disponibilidad
- Reseñas

---

## `calendar.csv`
Información diaria sobre disponibilidad y precios:

- Fechas
- Disponibilidad
- Precio diario
- Precio ajustado
- Noches mínimas y máximas

---

## `reviews.csv`
Información relacionada con reseñas de usuarios:

- Comentarios
- Fechas de review
- Usuarios
- Identificadores de propiedades

---

# ETAPA 1 — Análisis Exploratorio de Datos (EDA)

## Objetivo

Explorar el comportamiento del mercado de Airbnb mediante técnicas de **Analisis Exploratorio de Datos (EDA)** para identificar patrones, relaciones e insights relevantes.

---

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Proceso de análisis

El análisis exploratorio se desarrolló en las siguientes etapas:

1. Carga y exploración inicial de datos  
2. Limpieza básica y transformación de variables  
3. Tratamiento inicial de precios y outliers  
4. Visualización de datos  
5. Generación de insights de negocio

---

## Principales Hallazgos

### Distribución de precios

Se identificó una distribución altamente sesgada, con presencia de valores extremos.

**Hallazgos principales:**
- Alta concentración de propiedades en rangos de precios bajos y medios
- Existencia de propiedades premium con precios significativamente superiores

---

### Tipo de propiedad

Se compararon precios según el tipo de alojamiento.

**Hallazgos principales:**
- `Entire home/apt` y `Hotel room` presentan los precios más elevados
- `Shared room` representa la opción más económica
- El tipo de propiedad influye considerablemente en el precio

---

### Capacidad y precio

Se analizó la relación entre capacidad de huéspedes y precio.

**Hallazgos principales:**
- Existe una relación positiva entre cantidad de huéspedes y precio
- Las propiedades con mayor capacidad suelen presentar mayores ingresos potenciales

---

### Rating vs precio

Se evaluó la relación entre calificaciones y precio.

**Hallazgos principales:**
- No se observa una relación clara entre precio y rating
- Un precio elevado no implica necesariamente una mejor experiencia del usuario

---

### Distribución geográfica

Se analizaron coordenadas geográficas de las propiedades.

**Hallazgos principales:**
- Alta concentración de propiedades en zonas centrales de Buenos Aires
- Existen zonas con alta densidad de oferta
- Algunas áreas presentan potencial de expansión y menor competencia

---

## Conclusiones de la Etapa 1

El mercado de Airbnb presenta una alta variabilidad de precios y características.

Las propiedades tipo **Entire home/apt**, con mayor capacidad y ubicadas en zonas estratégicas, muestran mayor potencial de rentabilidad.

La ubicación aparece como un factor clave para futuras decisiones de inversión.

---

## Recomendaciones de inversión

- Priorizar propiedades tipo **Entire home/apt**
- Evaluar propiedades con mayor capacidad
- Priorizar zonas con alta demanda
- Analizar oportunidades en áreas menos saturadas

---

# ETAPA 2 — Limpieza y Transformación de Datos (ETL)

## Objetivo

Realizar un proceso completo de **ETL (Extraccion, Transformacion, Carga)** para mejorar la calidad, consistencia y confiabilidad de los datos antes de la etapa de visualización.

---

## Proceso ETL

### Extraccion

Se cargaron los datasets originales desde archivos CSV utilizando **rutas relativas**, garantizando reproducibilidad.

### Validaciones iniciales realizadas:

- Revisión de dimensiones
- Tipos de datos
- Valores faltantes
- Duplicados
- Estructura general

---

### Transformacion

Durante esta fase se realizaron procesos de limpieza y transformación de datos.

---

### Tratamiento de valores faltantes

Se identificaron columnas con altos porcentajes de datos faltantes.

Se eliminaron columnas con más del **80% de valores nulos**, incluyendo:

- `thumbnail_url`
- `medium_url`
- `xl_picture_url`
- `license`
- `square_feet`
- `weekly_price`
- `monthly_price`

Esto permitió reducir ruido y conservar únicamente variables relevantes.

---

### Corrección de tipos de datos

#### Conversión monetaria

Las variables monetarias fueron convertidas desde texto a formato numérico (`float`).

Se eliminaron caracteres especiales como:

```text
$
,
```

Variables transformadas:

- `price`
- `adjusted_price`

> **Nota sobre la moneda:** el dataset original no especifica explícitamente la moneda de la variable `price`. En base al análisis de los rangos de valores obtenidos (comparados contra precios de mercado conocidos para alojamientos en Buenos Aires), se asume que los precios están expresados en **pesos argentinos (ARS)**. Esta es una decisión documentada, no una confirmación oficial de la fuente.

---

#### Conversión temporal

Las fechas fueron convertidas al formato `datetime`.

Variables transformadas:

- `calendar.date`
- `reviews.date`

---

### Tratamiento de outliers

Se realizó tratamiento de valores extremos mediante técnicas estadísticas basadas en percentiles para minimizar sesgos.

---

### Verificación de duplicados

Se verificó la existencia de registros duplicados.

**Resultado:**

- Listings → 0 duplicados
- Calendar → 0 duplicados
- Reviews → 0 duplicados

---

### Integridad referencial

Se validó que los identificadores (`listing_id`) presentes en `calendar` y `reviews` correspondieran a propiedades registradas en `listings`.

Esto garantizó consistencia entre datasets.

---

### Creación de variables derivadas

Se generaron nuevas variables temporales para futuros análisis.

#### Calendar
- `year`
- `month`
- `day`

#### Reviews
- `review_year`
- `review_month`

Además, se transformó la variable:

```text
available
```

de:

```text
t → 1
f → 0
```

facilitando análisis estadísticos posteriores.

---

### Normalización de variables

Se aplicó **Min-Max Scaling** sobre la variable `price`, generando:

```text
price_scaled
```

Esto permitió normalizar los precios a un rango entre **0 y 1**, facilitando comparaciones futuras y posibles modelos analíticos.

---

### Carga

Una vez completado el proceso de transformación, los datasets fueron exportados a:

```text
data/processed/
```

Archivos generados:

- `listings_clean.csv`
- `calendar_clean.csv`
- `reviews_clean.csv`

---

## Resultados obtenidos en Etapa 2

Al finalizar el proceso ETL se logró:

✅ mejorar la calidad de datos  
✅ tratar valores faltantes  
✅ eliminar inconsistencias  
✅ corregir tipos de datos  
✅ validar integridad entre tablas  
✅ generar variables derivadas  
✅ normalizar variables numéricas  
✅ preparar datos para visualización

---

# Visualizaciones

Las visualizaciones generadas durante el análisis se encuentran disponibles en:

```text
outputs/graficos/
```

Incluyendo:

- Distribución de precios
- Boxplots
- Análisis de outliers
- Precio por tipo de propiedad
- Relación capacidad vs precio
- Matriz de correlación
- Distribución geográfica

---

# Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# ETAPA 3 — Dashboard en Power BI

## Objetivo

Construir un dashboard interactivo que permita explorar el mercado de Airbnb en Buenos Aires y responder, de forma visual y dinámica, en qué tipo de propiedad y en qué zonas de la ciudad existe mayor potencial de inversión.

## Herramienta utilizada

- Power BI Desktop

## Importación de datos al dashboard

El archivo `airbnb.pbix` se conecta directamente a los tres datasets ya procesados en la Etapa 2:

- `listings_clean.csv`
- `calendar_clean.csv`
- `reviews_clean.csv`

La conexión se realizó mediante **Obtener datos → Texto/CSV**, sin transformaciones adicionales de limpieza en Power Query, ya que los archivos llegan pre-procesados desde el pipeline de Python. Esta decisión evita duplicar lógica de limpieza en dos lenguajes distintos (Python y M/Power Query) y mantiene una única fuente de verdad para las reglas de transformación.

## Modelo de datos

El modelo conecta las tres tablas mediante relaciones basadas en `listing_id`, con `listings_clean` funcionando como tabla central (esquema tipo estrella):

| Relación | Cardinalidad | Detalle |
|---|---|---|
| `calendar_clean` → `listings_clean` | * a 1 | Cada fila de `calendar_clean` (una por día/propiedad) se relaciona con una fila de `listings_clean` a través de `listing_id`. |
| `listings_clean` → `reviews_clean` | 1 a * | Cada propiedad en `listings_clean` puede tener múltiples reseñas en `reviews_clean`, vinculadas por `listing_id`. |

## Columnas calculadas

**`En CABA`** — utilizada para excluir del mapa las propiedades con coordenadas geográficas erróneas (fuera del rango real de la Ciudad de Buenos Aires):

```dax
En CABA = IF(
    listings_clean[latitude] >= -34.75 &&
    listings_clean[latitude] <= -34.50 &&
    listings_clean[longitude] >= -58.55 &&
    listings_clean[longitude] <= -58.30,
    "Sí",
    "No"
)
```

Se utiliza como filtro (`"Sí"`) en los visuales de mapa de las hojas Resumen Ejecutivo y Ubicación y Mapa.

## Medidas DAX principales

| Medida | Fórmula | Uso |
|---|---|---|
| Total Propiedades | `COUNTROWS(listings_clean)` | KPI principal en las 4 hojas |
| Precio Promedio | `AVERAGE(listings_clean[price])` | KPI y eje de múltiples visuales |
| Precio Mediano | `MEDIAN(listings_clean[price])` | KPI, Análisis de Precios |
| Precio Minimo / Precio Maximo | `MIN`/`MAX(listings_clean[price])` | KPIs, Análisis de Precios |
| Rating Promedio | `AVERAGE(listings_clean[review_scores_rating])` | KPI en las 4 hojas |
| Total Reviews | `COUNTROWS(reviews_clean)` | KPI, Resumen Ejecutivo |
| Capacidad Promedio | `AVERAGE(listings_clean[accommodates])` | Uso analítico auxiliar |
| Hosts | `DISTINCTCOUNT(listings_clean[host_id])` | Uso analítico auxiliar |
| Propiedades por Host | `DIVIDE([Total Propiedades],[Hosts])` | Uso analítico auxiliar |
| Entire Home / Hotel Room / Private Room / Shared Room | `CALCULATE(COUNTROWS(listings_clean), listings_clean[room_type] = "<valor>")` | Conteo por categoría |
| % Entire Home / % Hotel Room / % Private Room / % Shared Room | `DIVIDE([<Categoría>],[Total Propiedades])` | Composición porcentual |
| Promedio Propiedades por Barrio | `AVERAGEX(VALUES(listings_clean[neighbourhood]), CALCULATE([Total Propiedades]))` | Línea de referencia en análisis por barrio |

## Estructura de hojas del dashboard

| Hoja | Pregunta de negocio | Visuales principales |
|---|---|---|
| 1. Resumen Ejecutivo | ¿Cómo es el mercado de Airbnb en Buenos Aires? | KPIs, composición por tipo, precio por tipo, mapa, evolución de reviews |
| 2. Análisis de Precios | ¿Qué factores influyen en el precio de una propiedad? | KPIs, precio según huéspedes, dispersión rating vs. precio, dispersión capacidad vs. precio |
| 3. Ubicación y Mapa | ¿Dónde se concentra la oferta y dónde no? | KPIs, mapa, Top 10 barrios por precio, Top 10 barrios por cantidad |
| 4. Oportunidades de Inversión | ¿Qué tipo de propiedad y qué zona ofrecen mayor potencial de inversión? | KPIs, precio y rating por tipo, tabla de barrios con formato condicional |

Los segmentadores **Tipo Habitación**, **Barrio** y **Huéspedes** están replicados de forma independiente en las cuatro hojas.

## Decisiones de visualización relevantes

- **Outliers de precio:** se aplicó un filtro a nivel de visual (`price < 200.000`) únicamente en los gráficos de dispersión de la hoja Análisis de Precios, manteniendo los KPIs con el valor real sin filtrar para no ocultar la existencia de esos valores extremos.
- **Paleta de color estándar por tipo de habitación**, aplicada de forma consistente en las 4 hojas:

| Tipo de habitación | Color | Código HEX |
|---|---|---|
| Entire home/apt | Celeste | `#4A90D9` |
| Private room | Naranja | `#E8833A` |
| Shared room | Violeta | `#8E6FC2` |
| Hotel room | Azul oscuro | `#1F3A5F` |

## Exportación / publicación

El archivo fuente del dashboard es `airbnb.pbix`, editable únicamente con Power BI Desktop instalado. Para su visualización sin necesidad de instalar el programa, se recomienda publicarlo en Power BI Service (app.powerbi.com) y/o exportar cada hoja a PDF como respaldo estático.

---

# Desafíos técnicos encontrados (Etapa 3)

- **Coordenadas fuera de rango:** el mapa mostraba propiedades erróneamente ubicadas fuera de Buenos Aires. Se resolvió con la columna calculada `En CABA`.
- **Filtros de rango con problemas de configuración regional:** al filtrar directamente por `latitude`/`longitude` con valores decimales, Power BI truncaba los números por conflicto entre coma y punto decimal (configuración regional de Windows). Se resolvió reemplazando el filtro numérico por la columna calculada DAX, que no depende de la configuración regional.
- **Medidas DAX con condición de filtro incompleta:** las medidas por tipo de habitación (`Entire Home`, `Hotel Room`, `Private Room`) se corrigieron agregando la condición `= "<valor>"` dentro de `CALCULATE`.
- **Amontonamiento de puntos en gráfico de barrios:** un scatter de precio vs. cantidad de propiedades por barrio resultaba ilegible por la gran cantidad de barrios con pocas propiedades. Se reemplazó por una tabla con formato condicional de barras de datos.

---

# Limitaciones conocidas

- La moneda de `price` se asume en pesos argentinos (ARS) por análisis de rangos, sin confirmación explícita de la fuente.
- Los segmentadores no están sincronizados entre hojas mediante la función nativa de Power BI; cada hoja mantiene su propia selección de forma independiente.
- La variable `price_scaled` (Min-Max Scaling) no se utiliza actualmente en ningún visual del dashboard.
- No se generaron visuales que exploten en profundidad las variables de disponibilidad diaria de `calendar_clean` (por ejemplo, tasa de ocupación mensual).

---

# Mejoras futuras

- Confirmar la moneda real de origen de los datos con la cátedra.
- Incorporar análisis de estacionalidad/ocupación usando `calendar_clean`.
- Sincronizar segmentadores entre las 4 hojas del dashboard.
- Explorar un modelo predictivo simple de precio utilizando `price_scaled` y las variables numéricas ya disponibles.
- Publicar el dashboard en Power BI Service para su acceso vía navegador sin requerir instalación local.

---

# Tecnologías Utilizadas

- Python 3.14.2
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI Desktop

---

 
 
# Tunjuelo Limpio y Circular: Arquitectura Fractal de Recuperación Hídrica y Valorización Bioenergética

Sistema modular de ciencia de datos e ingeniería de biosistemas para modelar, optimizar y financiar parcialmente la recuperación ecológica y ecoturística de cuencas urbanas, validado en el **Río Tunjuelo** (Bogotá, Colombia) y diseñado para escalar al **Río Bogotá** y a cualquier cuenca del país.

---

## 1. La Idea

Un río principal no puede recuperarse de forma sostenible mientras sus quebradas y caños tributarios operen como colectores abiertos. Este proyecto propone una **arquitectura fractal de recuperación hídrica** sobre grafos hidrográficos dirigidos que integra dos soluciones acopladas:

1. **Infraestructura Verde Descentralizada (Nodos de Biofiltración):** Ubicación óptima de parques esponja, humedales artificiales de flujo subsuperficial y bio-jardineras en las quebradas tributarias (Chiguaza, Limas, Trompeta) y rondas del Río Tunjuelo. Estos sistemas filtran materia orgánica, sedimentos y metales pesados antes de la confluencia y transforman rondas degradadas en corredores ecoturísticos seguros.
2. **Economía Circular Bioenergética (Biofábricas Modulares):** Aprovechamiento de los lodos orgánicos y de la biomasa vegetal cosechada de los humedales (macrófitas acuáticas) en biodigestores anaerobios para producir **biogás** (energía térmica/eléctrica local) y **biofertilizantes** (agricultura urbana), convirtiendo un pasivo ambiental en ingresos que ayudan a sostener el mantenimiento de los parques.

Todo el modelo está calibrado a las condiciones biofísicas reales de Bogotá (**2.600 m s. n. m.**, saturación de oxígeno disuelto de ~6,85 mg/L y régimen bimodal de lluvias torrenciales) y construido sobre estándares geográficos abiertos para replicarse en otras ciudades cambiando únicamente la capa cartográfica de entrada.

---

## 2. Propósito

Demostrar con rigor cuantitativo y datos 100 % públicos que es técnica y económicamente viable transformar los cuerpos de agua urbanos degradados en **activos ambientales, energéticos y turísticos**.

El **Río Tunjuelo** funciona como laboratorio piloto por sintetizar en ~73 km todas las presiones de las cuencas urbanas colombianas: nacimiento limpio en páramo (Sumapaz/Usme), choque industrial, minero y de conexiones erradas en la cuenca media (Tunjuelito/Ciudad Bolívar) y riesgo de inundación en la desembocadura al Río Bogotá (Kennedy/Bosa).

---

## 3. Objetivos

### Objetivo General
Diseñar e implementar un sistema predictivo y prescriptivo basado en ciencia de datos e ingeniería de biosistemas que optimice la descontaminación, la valorización bioenergética y la recuperación paisajística de la cuenca del Río Tunjuelo, con capacidad de escalamiento a la red hídrica de Bogotá, Cundinamarca y Colombia.

### Objetivos Específicos
1. **Ingeniería de datos y topología de red:** Integrar, limpiar y sincronizar registros públicos fisicoquímicos (SDA), hidrometeorológicos (IDIGER/IDEAM) y cartográficos (IDECA) en un grafo hidrográfico dirigido con proyección métrica oficial (`EPSG:3116`).
2. **Modelado predictivo biofísico:** Entrenar modelos de Machine Learning (`CatBoost`/`XGBoost`) acoplados al grafo para predecir la dinámica de cargas másicas ($\text{DBO}_5$, $\text{SST}$), el déficit de oxígeno disuelto y el efecto de lavado urbano (*first flush*) por tramo.
3. **Optimización prescriptiva multiobjetivo:** Desarrollar un algoritmo evolutivo (`NSGA-II`) que, bajo restricciones presupuestales, determine la ubicación y área óptima de humedales artificiales en quebradas y dimensione la capacidad de los biodigestores anaerobios.
4. **Validación estadística y de incertidumbre:** Evaluar el impacto y la robustez del sistema mediante Frontera de Pareto (costo vs. recuperación ecológica), autocorrelación espacial (Índice de Moran), pruebas no paramétricas pareadas (Wilcoxon) y simulaciones de Montecarlo frente a eventos climáticos extremos.

---

## 4. Fuentes de Datos Públicos

| Dimensión | Entidad / Fuente | Variables Principales |
| :--- | :--- | :--- |
| **Calidad del Agua** | Secretaría Distrital de Ambiente (RCHB - Datos Abiertos Bogotá) | $\text{DBO}_5$, $\text{DQO}$, Oxígeno Disuelto ($\text{OD}$), $\text{SST}$, Cromo total, caudales. |
| **Hidrología y Clima** | IDIGER (Sistema de Alerta de Bogotá - SAB) e IDEAM | Precipitación diaria/horaria, lluvias antecedentes (48 h, 7 días). |
| **Cartografía y Catastro** | IDECA y NASA SRTM | Red de cauces y quebradas, rondas (ZMPA), usos del suelo y elevación. |
| **Bioenergía** | UPME (Atlas de Biomasa) y literatura de biosistemas | Factores de conversión de biomasa, sólidos volátiles y rendimiento de biogás. |

---

## 5. Estructura del Proyecto (Google Drive / Colab)

El proyecto está optimizado para ejecutarse íntegramente en la nube mediante **Google Colab** (con *downcasting* de tipos de datos, formato `parquet` y liberación activa de RAM), permitiendo trabajar desde equipos locales con recursos limitados.

Ruta base en Google Drive: `Mi unidad / Colab Notebooks / BIOSISTEMAS/`

```text
BIOSISTEMAS/
├── README.md
├── data/
│   ├── raw/                  # Datos crudos oficiales (SDA, IDECA, IDIGER)
│   └── processed/            # Datos limpios (.parquet), red (.gpkg) y grafo (.pkl)
├── notebooks/
│   ├── 01_recoleccion_limpieza_tunjuelo.ipynb   # ETL, grafo hidrográfico y potencial bioenergético
│   ├── 02_modelo_calidad_agua.ipynb             # Entrenamiento ML (CatBoost/XGBoost) sobre grafo
│   ├── 03_optimizacion_nsga2.ipynb              # Ubicación de humedales + dimensionamiento biogás
│   └── 04_estadistica_validacion.ipynb          # Pareto, Moran's I, Wilcoxon y Montecarlo
└── outputs/
    └── figuras/              # Gráficos y mapas exportados en alta resolución (300 DPI)

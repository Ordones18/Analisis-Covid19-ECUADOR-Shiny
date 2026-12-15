# Análisis Interactivo de Mortalidad COVID-19 en Ecuador (Shiny)

Dashboard interactivo desarrollado en **R Shiny** para el análisis epidemiológico y geoespacial de la mortalidad por COVID-19 en Ecuador. Permite explorar indicadores por provincia, series temporales, tasas ajustadas por población, tablas dinámicas y mapas coropléticos interactivos.

## Características principales

- **Visualización geoespacial:** Mapas interactivos por provincia con **Leaflet** y **sf** a partir de datos geográficos (`provincias.geojson`).
- **Gráficos y series temporales:** Gráficos dinámicos con **Plotly** y **ggplot2** para analizar tendencias, distribución demográfica y comparativas provinciales.
- **Tablas interactivas:** Exploración, filtrado y exportación de registros mediante **DT** (`DataTables`).
- **Cálculo de tasas poblacionales:** Normalización de casos y mortalidad utilizando población de referencia por provincia.

## Stack tecnológico

- **Lenguaje:** R 4.x
- **Framework Web:** Shiny, shinydashboard, shinycssloaders
- **Manipulación y Análisis de Datos:** dplyr, readr, tidyr, lubridate, forcats, scales
- **Geoespacial y Visualización:** sf, leaflet, plotly, ggplot2, DT, htmltools

## Estructura del proyecto

```text
Analisis-Covid19-ECUADOR-Shiny/
├── MiDashboardCOVID/
│   └── App/
│       └── app.R               # Aplicación principal (UI + Server)
└── README.md
```

## Capturas de pantalla

<img width="452" height="218" alt="image" src="https://github.com/user-attachments/assets/51cb87ac-ac0b-4e14-989a-67edf9d1024f" />
<img width="409" height="282" alt="image" src="https://github.com/user-attachments/assets/856339f1-d3b3-401d-9726-8fc0d658833c" />
<img width="345" height="241" alt="image" src="https://github.com/user-attachments/assets/2c8d4f3c-3f16-424e-ba6f-cc0c44fd3c44" />




## Instalación y ejecución local

1. **Clonar el repositorio y acceder al directorio:**
```bash
git clone https://github.com/Ordones18/Analisis-Covid19-ECUADOR-Shiny.git
cd Analisis-Covid19-ECUADOR-Shiny
```

2. **Instalar los paquetes requeridos en R:**
```r
install.packages(c(
  "shiny", "shinydashboard", "dplyr", "readr", "ggplot2",
  "scales", "forcats", "sf", "DT", "plotly", "leaflet",
  "shinycssloaders", "htmltools", "lubridate", "tidyr"
))
```

3. **Ejecutar la aplicación Shiny:**
```r
# Asegúrate de contar con el archivo provincias.geojson en MiDashboardCOVID/App/
shiny::runApp("MiDashboardCOVID/App/app.R")
```

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)

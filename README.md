# Análisis exploratorio del COVID-19 en Centroamérica

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

## Descripción del proyecto

Este proyecto consiste en un análisis exploratorio de datos (EDA) sobre la evolución de los casos confirmados de COVID-19 en Centroamérica durante el período 2020-2026, con especial énfasis en El Salvador.

Mediante técnicas de procesamiento, estadística descriptiva y visualización de datos, se busca identificar tendencias temporales, diferencias entre países y períodos con mayor incidencia de casos reportados.

## Objetivos

- Explorar el comportamiento de los casos confirmados de COVID-19 en Centroamérica.
- Comparar los casos acumulados estimados entre los países de la región.
- Identificar tendencias mediante series temporales.
- Analizar la evolución de los casos en El Salvador durante los primeros años de la pandemia.
- Representar geográficamente la distribución de los casos mediante mapas interactivos.

## Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje de programación |
| Pandas | Procesamiento y análisis de datos |
| Plotly Express | Visualización interactiva de datos |
| Jupyter Notebook | Desarrollo y documentación del análisis |

## Dataset

Los datos fueron obtenidos de Our World in Data e incluyen registros de seis países de Centroamérica:

- Guatemala
- Honduras
- El Salvador
- Nicaragua
- Costa Rica
- Panamá

### Variables principales

| Variable | Descripción |
|---|---|
| Entity | Nombre del país |
| Code | Código ISO del país |
| Day | Fecha del registro |
| Daily new confirmed cases | Promedio móvil de siete días de nuevos casos confirmados |

## Metodología

1. Carga y exploración del conjunto de datos.
2. Conversión y procesamiento de fechas.
3. Filtrado y agrupación de registros por país y año.
4. Cálculo de promedios y casos acumulados estimados.
5. Desarrollo de visualizaciones interactivas.
6. Interpretación de resultados y elaboración de conclusiones.

## Visualizaciones

El proyecto incluye seis visualizaciones principales:

- Mapa coroplético de Centroamérica.
- Mapa animado de la evolución de casos por año.
- Serie temporal de casos en Centroamérica.
- Serie temporal de casos en El Salvador.
- Gráfica de barras de casos acumulados estimados por país.
- Comparación anual de casos estimados en El Salvador (2020-2023).

## Principales hallazgos

- Guatemala, Costa Rica y Panamá presentan los mayores casos acumulados estimados dentro del conjunto de datos.
- Honduras y El Salvador presentan valores intermedios en comparación con los demás países analizados.
- Nicaragua presenta la menor cantidad de casos reportados estimados.
- El año 2022 presenta la mayor cantidad estimada de casos en El Salvador dentro del período anual analizado.

### Evolución de casos en Centroamérica
![Línea de tiempo](Linea%20de%20tiempo.png)

### Grafica de barras 
![Grafico de barras](grafico%20de%20barras.png)
## Limitaciones

- El conjunto de datos utiliza un promedio móvil de siete días, por lo que los casos acumulados calculados representan estimaciones y no cifras oficiales exactas.
- El análisis no incluye a Belice debido a su ausencia en el conjunto de datos utilizado.
- Las diferencias poblacionales y los posibles cambios en los sistemas de notificación no se consideran en las comparaciones.
- Los casos confirmados reportados no representan necesariamente la totalidad de los contagios reales.

## Instalación y ejecución

Instalar las dependencias:

```bash
pip install pandas plotly matplotlib seaborn notebook
```

Iniciar Jupyter Notebook:

```bash
jupyter notebook
```

Abrir el archivo `casosCovid19.ipynb` y ejecutar las celdas en orden.

## Fuente de los datos

Our World in Data — Coronavirus (COVID-19) Cases.

https://archive.ourworldindata.org/20261231-063711/covid-cases.html

## Autor

**Ever Aldahir Hernández Benavides**

Ingeniero en Sistemas y Computación.

Proyecto personal de portafolio enfocado en el análisis y la visualización de datos.

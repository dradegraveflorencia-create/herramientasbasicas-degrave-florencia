# Análisis de indicadores de gestión hospitalaria y resultados clínicos

**Autora:** Florencia Degrave  
**Curso:** Herramientas básicas para el Análisis de Datos – UTN.BA  
**Cohorte:** 186376

## Objetivo

Analizar cómo se relacionan las características demográficas, clínicas y el tipo de ingreso con la utilización de recursos hospitalarios y los resultados asistenciales en pacientes con patología cardiovascular. El proyecto integra el análisis exploratorio en Python y la comunicación de resultados mediante un dashboard interactivo en Power BI.

## Fuente de datos

Se utilizó [Hospital Admissions Data](https://www.kaggle.com/datasets/ashishsahani/hospital-admissions-data), publicado por Ashish Sahani en Kaggle, con registros del Hero DMC Heart Institute, India, entre abril de 2017 y marzo de 2019. La base original contiene 15.757 internaciones y 56 variables. Se seleccionaron 32 variables pertinentes para los objetivos del estudio.

## Metodología

Mediante Python, pandas y NumPy se revisaron los tipos de datos, valores faltantes, duplicados e inconsistencias. Se estandarizaron nombres y fechas y se excluyeron 136 registros con inconsistencias temporales o estancias en cuidados intensivos superiores a la estancia hospitalaria. La base final contiene 15.621 registros y 35 columnas, incluidas tres variables derivadas. Se calcularon estadísticas descriptivas y se generaron visualizaciones con Matplotlib y Seaborn. En Power BI se construyeron cinco gráficos, tres indicadores y filtros por sexo, tipo de ingreso y período.

## Resultados y conclusiones

La estancia media fue de 6,40 días, la mortalidad hospitalaria del 7,00 % y la utilización de cuidados intensivos del 82,38 %. Los ingresos por emergencia presentaron mayor estancia media que los provenientes de consultorios externos. El shock cardiogénico registró la mayor mortalidad entre las patologías seleccionadas (47,76 %). Los resultados aportan información para la planificación asistencial, aunque su carácter descriptivo y unicéntrico impide establecer causalidad o generalizar los hallazgos.

## Archivos y reproducción

- [Dataset original](data/raw/HDHI%20Admission%20data.csv) y [dataset procesado](data/processed/internaciones_limpio.csv).
- [Notebook de Python](notebooks/analisis_internaciones.ipynb): abrir en Colab, cargar el CSV original con su nombre indicado y ejecutar las celdas en orden.
- [Dashboard Power BI](dashboard/analisis_internaciones.pbix): abrir en Power BI Desktop.

## Referencias

[Fuente de datos: Kaggle](https://www.kaggle.com/datasets/ashishsahani/hospital-admissions-data) · [pandas](https://pandas.pydata.org/docs/) · [Matplotlib](https://matplotlib.org/) · [Seaborn](https://seaborn.pydata.org/) · [Power BI](https://learn.microsoft.com/es-es/power-bi/). Visualizaciones de elaboración propia.

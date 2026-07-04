# telecom-analysis - sprint 7
Este repositorio contiene el análisis realizado durante el Sprint 7 del proyecto ConnectaTel-telecom-analysis.

El proyecto contenía tres dataset, el primer dataset ´plans.csv´ incluye 2 planes manejados por la empresa ConnectaTel con sus precios y beneficios, el segundo dataset 'users_latam' contiene la información de 4,000 usuarios, como sus datos personales, el tipo de plan contratado, la fecha de registro y churn, y el tercer dataset ´usage.csv´ contiene la actividad generada por los usuarios, llamadas, mensajes, duración y longitud, el primer dataset no presentó ninguno anamolía, los otros 2 datasets contenían valores faltantes, sentinels, outliers y problemas de registros cruzados.

## 📂 Contenido del repositorio

- 'notebooks/telecom_analysis.ipynb'
  → Notebook principal con limpieza, summary statistics, histogramas, visualización de outliers, segmentación e insight ejecutivo.


## 📘 Cómo reproducir el análisis

1. Abre 'notebooks/telecom_analysis.ipynb´ o da click al siguiente enlace: https://github.com/marcoagr45/telecom-analysis
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde ´/data/´ o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos
- Construir un pipeline de limpieza reproducible
- Construir un perfil estadístico del uso
- Analizar comportamientos, distribuciones y outliers
- Crear segmentación de clientes.
- Generar insights  y visualizar diferencias entre segmentos para el equipo de Estrategia e Integración de ConnectaTel

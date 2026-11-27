# connectatel_analysis
 Análisis de una empresa de telecomunicaciones Sprint 6 - Proyecto final

* Objetivo del proyecto
Realizar un análisis exploratorio de datos (EDA), diagnóstico de calidad, detección de valores atípicos y segmentación de clientes para ConnectaTel, con el fin de comprender los patrones de consumo (llamadas, minutos y mensajes) según el tipo de plan (Basico y Premium) y generar recomendaciones comerciales accionables para optimizar la oferta de planes y estrategias de conversión.

* Datasets utilizados
El proyecto integra tres fuentes de datos principales:
- users_latam.csv: información demográfica y de suscripción de 4,000 usuarios (user_id, age, city, reg_date, plan, entre otros).
- usage.csv: registros transaccionales de uso del servicio por usuario (type de evento: llamada o mensaje de texto, duration y length).
- plans.csv: catálogo y características de los planes comerciales disponibles (Basico y Premium).

* Etapas del análisis realizadas
* Carga y exploración inicial: inspección de dimensiones, tipos de datos, valores nulos y consistencia entre tablas.
* Limpieza y calidad de datos:
- Diagnóstico de valores nulos en usage.csv, confirmando comportamiento MAR (Missing At Random) en duration y length según el tipo de evento (call vs. text).
- Depuración de valores centinela e inconsistentes en users_latam.csv: reemplazo de -999 en age, '?' en city y filtrado/corrección de fechas futuras o fuera de rango (2026+) en reg_date.
* Construcción del perfil de usuario (user_profile): agregación de métricas de uso a nivel cliente (cant_mensajes, cant_llamadas y cant_minutos_llamada) y cruce con la información demográfica y de plan.
* Visualización de distribuciones: análisis gráfico mediante histogramas comparativos por plan (Basico vs. Premium) para age, cant_mensajes, cant_llamadas y cant_minutos_llamada.
* Diagnóstico de outliers (IQR): evaluación visual con boxplots y cálculo de límites superiores mediante rango intercuartílico ($Q_3 + 1.5 \times \text{IQR}$). Se decidió conservar todos los outliers al representar actividad real de clientes intensivos y no errores de captura.
* Segmentación de clientes:
  - Por nivel de uso (grupo_uso): clasificación en Bajo uso, Uso medio y Alto uso según la frecuencia de llamadas y mensajes.
  - Por rango etario (grupo_edad): agrupación en Joven (< 30 años), Adulto (30–59 años) y Adulto Mayor (60+ años).
* Insights ejecutivos y recomendaciones: síntesis de hallazgos clave sobre la distribución de planes (~65 % Basico y ~35 % Premium) y oportunidades de upselling y retención.

* Cómo ejecutar el notebook
Opción 1: Google Colab (recomendada)
Sube el archivo del notebook (.ipynb) y los archivos .csv (users_latam.csv, usage.csv, plans.csv) a tu Google Drive o directamente a la sesión de Colab.
Abre el notebook en Google Colab.
Verifica que las rutas de lectura en pd.read_csv(...) coincidan con la ubicación de tus archivos.
Ejecuta todas las celdas en orden desde el menú Entorno de ejecución → Ejecutar todas.

Opción 2: Entorno local (Jupyter Notebook / VS Code)
Asegúrate de tener Python 3.9+ instalado.
Instala las librerías necesarias:
pip install pandas numpy matplotlib seaborn jupyter

Abre el notebook y ejecuta las celdas secuencialmente.

* Guía breve de reproducción
Clona este repositorio en tu máquina local:
(https://github.com/pabitiacc-ux/connectatel_analysis/edit/main/README.md)
Ruta del proyecto
https://github.com/pabitiacc-ux/connectatel_analysis/S7 Version-Estudiante-Project-ConnectaTel_final.ipynb)

Confirma que los archivos plans.csv, users_latam.csv y usage.csv estén en la carpeta de datos esperada por el notebook.

Ejecuta el notebook de inicio a fin respetando el orden de las celdas (desde la carga y limpieza hasta la creación de user_profile, visualizaciones y segmentación) para reproducir las tablas, métricas y gráficos del análisis ejecutivo.

# DesafioTelecomX_Parte1

## 📌 Introducción
Este proyecto consiste en un análisis de datos del caso **TelecomX**, enfocado en identificar patrones de **evasión de clientes (Churn)**.  
El objetivo es explorar y procesar los datos para generar insights que ayuden a reducir la pérdida de clientes, mediante un análisis estructurado y visualizaciones claras.

## 🔧 Transformación y Limpieza de Datos
Se realizaron los siguientes pasos:

1. **Extracción de datos:**  
   - Se cargaron datos desde un archivo JSON alojado en un repositorio remoto.
   
2. **Normalización y limpieza:**  
   - Se desanidaron columnas complejas (`customer`, `phone`, `internet`, `account`) usando `pd.json_normalize`.
   - Se unieron las columnas en un solo `DataFrame` limpio.
   - Se eliminaron duplicados y se estandarizaron strings (`strip` y `lower`).
   
3. **Conversión de datos:**  
   - Columnas binarias (sí/no) convertidas a 1/0.
   - Columnas numéricas convertidas a tipo `float` o `int`.
   - Se generó la columna `cargos_diarios` como cálculo derivado de `Cargos_Mensuales`.

4. **Renombramiento de columnas:**  
   - Todas las columnas se renombraron al español y siguiendo convenciones consistentes.

## 📊 Análisis Exploratorio de Datos
El análisis incluyó:

- **Descripción estadística general:** medias, medianas, desviaciones estándar, modas y distribuciones de cada variable.
- **Distribución de Churn:** gráficos de barras y de pastel mostrando la proporción de clientes que permanecen vs. que abandonan.
- **Variables categóricas:** análisis por género, tipo de contrato, método de pago y servicios contratados, con gráficos de barras apiladas para observar la evasión.
- **Variables numéricas:** boxplots para explorar la relación entre evasión y variables como meses de contrato, cargos mensuales, totales y diarios.

## 📄 Conclusiones e Insights
- Aproximadamente un **26% de los clientes presentan evasión**, lo que indica un área crítica para retención.
- Clientes con **contratos mes a mes** presentan mayor probabilidad de abandonar.
- Servicios adicionales como **Seguridad Online** o **Respaldo Online** muestran correlaciones con menor evasión.
- Clientes con **altos cargos totales** tienden a mantener el servicio, posiblemente por un mayor compromiso financiero.

## 💡 Recomendaciones
- Implementar **estrategias de fidelización** para clientes de contratos mes a mes.
- Ofrecer paquetes adicionales de valor (seguridad, respaldo, soporte técnico) para aumentar la retención.
- Revisar los **métodos de pago** y proponer automatización o facilidades de pago.
- Monitorizar periódicamente la evasión para ajustar estrategias de retención.

## ⚙️ Requisitos y Ejecución
- Python 3.8+  
- Librerías: `pandas`, `numpy`, `requests`, `matplotlib`, `seaborn`  
- Ejecutar el notebook `DesafioTelecomX_Parte1.ipynb` en un entorno como **Google Colab** o **Jupyter Notebook**.


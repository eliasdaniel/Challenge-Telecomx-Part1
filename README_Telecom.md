# 📉 Análisis de Churn en Telecomunicaciones – TelecomX LATAM

Este proyecto desarrolla un análisis de cancelación de clientes (*churn*) en una empresa de telecomunicaciones de América Latina, utilizando **Python** y herramientas de ciencia de datos. El objetivo principal es identificar los factores que influyen en la pérdida de clientes y proponer estrategias efectivas de retención.

## 📊 Contenido del análisis

- **Extracción y transformación de datos**  
  Se utiliza un archivo **JSON** con información de clientes, servicios y cuentas. Los datos son normalizados y limpiados para facilitar el análisis.

- **Análisis exploratorio**  
  Mediante visualizaciones (gráficos de pastel, barras, boxplots, entre otros) se analiza la distribución del *churn* y su relación con variables como:  
  - Género  
  - Edad  
  - Estado civil  
  - Dependientes  
  - Tipo de contrato  
  - Servicios de internet  
  - Método de pago  

- **Hallazgos principales**  
  - La tasa de *churn* es mayor en clientes jóvenes, solteros y sin dependientes.  
  - Los contratos de corto plazo y los métodos de pago como cheque electrónico presentan una mayor probabilidad de cancelación.  
  - Un porcentaje considerable de clientes con fibra óptica no contrata servicios complementarios.  

- **Recomendaciones estratégicas**  
  - Incentivar la contratación de planes a largo plazo.  
  - Ofrecer paquetes combinados de servicios.  
  - Promover el uso de métodos de pago automáticos.  
  - Desarrollar campañas específicas para jóvenes y solteros.  

## ⚙️ Requisitos y uso

1. Asegúrate de contar con **Python 3** y las siguientes librerías instaladas:  
   - pandas  
   - matplotlib  
   - seaborn  

2. Coloca el archivo `TelecomX_Data.json` en el mismo directorio que el notebook.  

3. Abre y ejecuta el cuaderno `TelecomX_LATAM_entregable.ipynb` para reproducir el análisis y las visualizaciones.  

## 📁 Estructura del proyecto

- `TelecomX_LATAM_entregable.ipynb`: cuaderno principal con todo el análisis.  
- `TelecomX_Data.json`: conjunto de datos utilizado.  
- Gráficos y resultados generados durante la ejecución del notebook.  

## 👤 Autoría

Este proyecto fue desarrollado como parte de un **challenge de análisis de datos para Alura LATAM**.  

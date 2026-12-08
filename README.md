# analisis-saturacion-puerto-manzanillo
Análisis Exploratorio de Datos y diagnóstico estadístico en Power BI sobre la saturación operativa del Puerto de Manzanillo 
# Saturación Operativa en el Puerto de Manzanillo: Diagnóstico Estadístico de Carga 

## Contexto y Objetivo de Negocio
Ante el debate sobre la ampliación del recinto portuario de Manzanillo hacia la laguna de Cuyutlán, este proyecto realiza un Análisis Exploratorio de Datos (EDA) sobre registros oficiales de movimiento portuario para evaluar con evidencia estadística si la infraestructura actual presenta cuellos de botella y saturación operativa.

## Proceso Técnico (ETL y Modelado)
* **Consolidación automatizada (Power Query):** Unificación de múltiples reportes mensuales oficiales mediante conector de carpeta (`Folder`).
* **Limpieza y auditoría:** Filtrado estricto de la unidad de análisis (`MANZANILLO, COL.`), estandarización de categorías de mercancía y depuración de traslapes temporales hasta obtener una muestra auditada de **n = 81** registros operativos.
* **Tabulación y DAX:** Agrupación de datos mediante la Regla de Sturges y cálculo de métricas de tendencia central, dispersión, posición y forma.

## Hallazgos Estadísticos Clave
1. **Distorsión del promedio por cargas extremas:** La **Media** (`374.78K` toneladas) es casi 3 veces superior a la **Mediana** (`135.97K` toneladas), confirmando que un grupo reducido de operaciones masivas acapara la capacidad instalada.
2. **Sesgo positivo severo:** El **Coeficiente de Asimetría de Fisher (`+2.15`)** y el **Rango Intercuartil (`93.57K`)** demuestran una distribución fuertemente inclinada a la derecha, impulsada por los megabuques de carga **Contenerizada** (`> 1.8M` de toneladas mensuales).
3. **Embudo logístico (Importación vs. Exportación):** En la mayoría de los tipos de carga, el flujo de entrada supera ampliamente al de salida, generando presión constante sobre patios y maniobras.

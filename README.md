# Análisis de comportamiento crediticio y comercial 
## Rol: Junior Data Analyst

*Caso práctico e hipotético con fines educativos y demostración de uso de herramientas de análisis de datos. El caso es ilustrativo, no refleja el mercado actual.*

## Dashboard:

## Resumen:



## Fase de consulta:

El equipo de Crédito de un banco emisor de tarjetas gestiona un portafolio de 30.000 clientes y necesita entender dónde se concentra el riesgo de impago.

El estado actual: No se sabe que clientes incumplirán el pago al mes siguiente y cuáles son las señales que anticipan ese incumplimiento, además no se conoce qué segmentación de clientes requieren atención prioritaria.

Preguntas de la consulta:

1. ¿Qué tan alta es la tasa de default y cómo varía según el perfil del cliente?
2. ¿Qué señales tempranas (meses de atraso) anticipan el default?
3. ¿El límite de crédito asignado se relaciona con el riesgo?
4. ¿Qué segmentos concentran más riesgo y requieren acción?
5. ¿Puede un modelo estadístico simple priorizar a los clientes en riesgo?


## Objetivo del análisis:

- Analizar el comportamiento crediticio y de pago de los clientes y construir un modelo estadístico que identifique el riesgo de default, para apoyar la gestión del portafolio y la mitigación de riesgos.

- Calcular la tasa de default global y por segmento (nivel de atraso, límite de crédito, edad) del portafolio.
  
## Herramientas de análisis:

- SQL/PostgreSQL
- Power BI
- R Studio

## Proceso de análisis:

### 1. Preparación:

### Datos utilizados:

Para este análisis se usaron dos datasets abiertos del sitio web kaggle.com. Este conjunto de datos contiene información sobre pagos en mora, factores demográficos, datos crediticios, historial de pagos y estados de cuenta de clientes de tarjetas de crédito en Taiwán, desde abril de 2005 hasta septiembre de 2005.

### 2. Información de los dataset:

### Organización del dataset:

Tiene 25 columnas/variables, sin embargo dividiremos en tres tablas solo las variables que usaremos para este análisis:

Tabla 1. Customers (id, sexo, educación, estado civil, edad)

Tabla 2. Accounts (id del cliente, límite de crédito, default del mes siguiente)

Tabla 3. Monthly_statements (id del cliente, mes, estado de pago, monto facturado, monto pagado)

### Relación y estructura de las tablas:





### 3. Staging:

### Análisis exploratorio de los datasets en PostgreSQL:




### 4. Intermediate:

### Consulta de datos con SQL


## Conclusión:





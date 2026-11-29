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

Para este análisis se usó 1 datasets abierto del sitio web kaggle.com. Este conjunto de datos contiene información sobre pagos en mora, factores demográficos, datos crediticios, historial de pagos y estados de cuenta de clientes de tarjetas de crédito en Taiwán, desde abril de 2005 hasta septiembre de 2005.

### 2. Información de los dataset:

### Organización del dataset:

Tiene 25 columnas/variables, sin embargo solo usaremos las siguientes variables para este análisis:

Customers (customer_id, sex, education, marriage, age)

Accounts (account_id, customer_id, credit_limit, default_next_month)

Monthly_statements (account_id, month_number, payment_status, bill_amount, payment_amount)

### Relación y estructura de las tablas:





### 3. Staging:

### Análisis exploratorio de los datasets en PostgreSQL:




### 4. Intermediate:

### Consulta de datos con SQL


## Conclusión:





# Ejercicio práctico de Python: Análisis de datos bancarios

**Caso:** Análisis del comportamiento financiero y del riesgo de clientes.

**Tiempo estimado:** 4 horas.  
**Dataset:** 2.503 registros (2.500 clientes + 3 duplicados intencionados).

# 1. Contexto y objetivo

Una entidad bancaria ficticia quiere analizar la actividad financiera de sus clientes para conocer su situación económica, detectar señales de riesgo, estudiar la morosidad y comprender qué perfiles podrían requerir una revisión.

La información es completamente ficticia.

No se busca únicamente obtener resultados con Python. Se valorará especialmente la capacidad de interpretar los datos, justificar decisiones y distinguir asociación de causalidad.

# 2. Herramientas

Se recomienda utilizar:

- Python.
- pandas.
- numpy.
- matplotlib / seaborn.
- scipy.

Para el reto avanzado se puede utilizar scikit-learn.

Se permite consultar documentación.

# 3. Variables

| Variable | Descripción |
| id_cliente | Identificador ficticio |
| edad | Edad |
| antiguedad_cliente | Años como cliente |
| tipo_cliente | Particular, autónomo o empresa |
| sector | Sector del cliente |
| ingresos_mensuales | Ingresos mensuales estimados |
| saldo_medio | Saldo medio |
| saldo_maximo | Saldo máximo |
| saldo_minimo | Saldo mínimo |
| ingresos_cuenta | Ingresos medios que entran en cuenta |
| gastos_mensuales | Gastos medios |
| num_transferencias | Transferencias mensuales |
| num_domiciliaciones | Domiciliaciones mensuales |
| uso_tarjeta | Importe mensual usado con tarjeta |
| limite_tarjeta | Límite de crédito |
| prestamo | Tiene préstamo |
| importe_prestamo | Principal pendiente |
| cuota_mensual | Cuota mensual |
| dias_mora | Días de mora acumulados |
| descubierto | Meses con descubierto |
| ahorro | Importe medio destinado al ahorro |
| productos_contratados | Número de productos |
| riesgo_crediticio | Score interno; mayor valor = menor riesgo |
| impagos | Número de impagos |
| abandono | Indica abandono |

# 4. Exploración inicial

**Tiempo recomendado: 25 minutos.**

Carga el CSV y realiza una exploración inicial.

Tareas:

1. Determina el número de registros y variables.
2. Identifica los tipos de datos.
3. Comprueba los valores nulos.
4. Detecta duplicados.
5. Analiza la cardinalidad de las variables categóricas.
6. Comprueba rangos y estadísticas iniciales.
7. Escribe 5 observaciones sobre los datos.

# 5. Limpieza y validación

**Tiempo recomendado: 30 minutos.**

Detecta valores inconsistentes relacionados con:

- Edades.
- Ingresos.
- Límites de tarjeta.
- Mora.
- Número de productos.
- Otros valores potencialmente incorrectos.

Decide qué hacer con cada caso:

- Corregir.
- Convertir a valor ausente.
- Imputar.
- Conservar.

Justifica cada decisión importante.

**Importante:** No elimines automáticamente los valores extremos. Un valor atípico no necesariamente es un error.

# 6. Indicadores financieros

**Tiempo recomendado: 35 minutos.**

Crea los siguientes indicadores:

1. Capacidad de ahorro.
2. Tasa de ahorro.
3. Ratio de endeudamiento.
4. Utilización de tarjeta.

Explica las fórmulas utilizadas.

Tareas adicionales:

- Identifica los clientes con mayor endeudamiento.
- Identifica los clientes con menor capacidad de ahorro.
- Identifica los clientes con una utilización de tarjeta superior al 80%.

# 7. Análisis de riesgo

**Tiempo recomendado: 40 minutos.**

Estudia la relación entre `riesgo_crediticio` e `impagos` frente a las siguientes variables:

- Ingresos.
- Endeudamiento.
- Ahorro.
- Saldo.
- Utilización de tarjeta.
- Descubiertos.
- Mora.

Tareas:

1. Calcula las correlaciones.
2. Realiza al menos 3 visualizaciones.
3. Explica cuáles son las relaciones más relevantes.
4. Interpreta los resultados sin confundir correlación con causalidad.

# 8. Perfiles de clientes

**Tiempo recomendado: 30 minutos.**

Define entre 3 y 4 perfiles financieros utilizando criterios explícitos.

Compara los siguientes indicadores entre los perfiles:

- Ingresos.
- Ahorro.
- Endeudamiento.
- Saldo.
- Tarjeta.
- Mora.
- Impagos.
- Productos contratados.

No existe una clasificación única. Se evalúa la justificación de los criterios utilizados.

# 9. Morosidad

**Tiempo recomendado: 30 minutos.**

Compara los clientes con impagos frente a los clientes sin impagos.

Analiza las diferencias en:

- Ingresos.
- Ahorro.
- Endeudamiento.
- Uso de tarjeta.
- Descubiertos.
- Saldo.
- Score crediticio.

Valora qué variables parecen estar asociadas a la morosidad y qué conclusiones no pueden extraerse de los datos.

# 10. Tarjetas

**Tiempo recomendado: 20 minutos.**

Crea categorías de utilización de tarjeta:

- Menos del 25%.
- Entre el 25% y el 50%.
- Entre el 50% y el 75%.
- Entre el 75% y el 100%.
- Más del 100%.

Compara las categorías según:

- Impagos.
- Riesgo crediticio.
- Descubiertos.

Analiza si una utilización elevada parece estar asociada a un mayor riesgo.

# 11. Abandono

**Tiempo recomendado: 20 minutos.**

Compara los clientes que abandonan frente a los que permanecen.

Analiza las diferencias en:

- Antigüedad.
- Productos contratados.
- Saldo.
- Actividad.
- Ingresos.
- Riesgo crediticio.

Propón hipótesis sobre los posibles motivos del abandono, sin afirmar causalidad.

# 12. Anomalías

**Tiempo recomendado: 20 minutos.**

Identifica al menos 10 clientes o patrones que merezcan una revisión.

Para cada caso:

1. Explica qué lo hace atípico.
2. Indica qué variables justifican la revisión.
3. Explica qué información adicional solicitarías antes de tomar una decisión.

No todas las anomalías representan necesariamente un problema financiero.

# 13. Reto estadístico (opcional si falta tiempo; obligatorio para nivel avanzado)

**Tiempo recomendado: 25-30 minutos.**

Construye un modelo sencillo para predecir impagos.

Puedes utilizar, por ejemplo:

- Regresión logística.
- Árbol de decisión.

Explica los siguientes aspectos:

1. Variables utilizadas.
2. División entre entrenamiento y test.
3. Métrica utilizada.
4. Resultados obtenidos.
5. Importancia de las variables.
6. Limitaciones del modelo.

No se evalúa únicamente la precisión del modelo, sino también la interpretación de sus resultados.

# 14. Informe final

**Tiempo recomendado: 30-40 minutos.**

Redacta un informe de aproximadamente 2-3 páginas dirigido a la dirección de la entidad bancaria.

Debe incluir:

1. Resumen ejecutivo.
2. Calidad de los datos.
3. Salud financiera de los clientes.
4. Riesgo crediticio.
5. Morosidad.
6. Perfiles de
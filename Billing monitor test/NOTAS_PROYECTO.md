# Billing Monitor: notas del proyecto

## Objetivo

Entrenar y comparar varios modelos de ML que, dado un nuevo registro de una operadora, determinen si la cantidad de cobros está **dentro de su rango normal**, para **alertar** cuando una operadora se sale de su comportamiento habitual.

Lo "normal" depende de:
- **El momento:** hora del día, día de la semana y día del mes.
- **El estado actual:** cómo viene la operadora en las últimas horas y días.

**Variable principal:** `SUCCESS` (cobros exitosos). También se calcula `TOTAL_INTENTOS` (suma de todos los estados).

Notebook: `Billing_monitor_EDA.ipynb` (carga, limpieza, feature engineering, EDA, modelos y comparación). Se corre en local con el kernel de `mit-env`; tarda unos 2 minutos.

### Requisitos del monitor

- Alertar cuando la operadora sale de su rango normal **en cualquier dirección**: caídas (por ejemplo, la caída de servicio de la operadora 6 el 18/11) y también subidas fuera de lo común.
- **Ante un cambio de nivel, avisar la primera vez y después adaptarse** (caso de la operadora 29 desde el 20/11): el nuevo nivel pasa a ser lo normal.
- **Los patrones habituales no son alertas:** si una operadora cobra fuerte los viernes (5 y 32), eso es normal. Los patrones por día de la semana y por hora tienen que estar en el modelo.

---


---

## Datos (`analytics_billing.csv`)

- Una fila por operadora (`NETWORK_OPERATOR_ID`) y hora (`FECHAHORA`), con conteos por estado de cobro y montos (neto en USD, neto y bruto en moneda local).
- Export actual: 707.216 filas, 98 operadoras, desde el 01/11/2022 hasta el 26/11/2026.
- Sin nulos ni negativos, y las columnas `SUM_*` son consistentes.
- **No hay filas con 0 intentos:** una hora sin fila significa 0 cobros, así que en el notebook se completa la grilla horaria con 0.
- `SKIPPED` vale siempre 0.

### Problemas encontrados y cómo se tratan

| Problema | Tratamiento |
|---|---|
| 25 filas duplicadas completas y 5 claves (operadora, hora) repetidas, todas el 29/08/2024 20:00 | Se eliminan; si la clave se repite, queda la fila de mayor volumen |
| Hueco de 373 días sin datos (ver abajo) | No se completa. Se entrena solo con el último tramo continuo |
| 15 horas sin registros de ninguna operadora (28/04/2023 y 22/11/2024) | Datos faltantes, no 0 cobros |
| Las últimas horas del export están incompletas (se extraen mientras se cargan) | Se sacan las horas finales con menos del 60% de la mediana de la misma hora en los 7 días anteriores |
| Hueco de 58 horas del 24/11 al 26/11/2026 en el primer export | **Resuelto:** el export se hizo antes de que terminara el backfill |

> En producción, el monitor tiene que esperar a que cada hora termine de cargarse antes de evaluarla. Si no, va a alertar falsas caídas en la última hora.

---

## Hueco de datos y backfill

- **Tramo histórico:** del 01/11/2022 al 22/04/2025 14:00.
- **Último tramo continuo:** del **01/05/2026 al 26/11/2026** (210 días, unos 7 meses). Es el que se usa para entrenar.
- **Periodo que todavía falta:** del **22/04/2025 15:00 al 30/04/2026 23:00** (373 días).

Con 7 meses ya alcanza para entrenar, validar y testear, y para activar el día del mes (`USAR_DIA_MES` se activa solo con 6 meses o más). Completar el año serviría para aprender la estacionalidad anual (diciembre, fiestas, inicio de año) y para tener más repeticiones de cada día del mes. Aunque esté todo, conviene entrenar con los últimos 12 meses (`VENTANA_MESES`), porque el comportamiento de las operadoras cambia con el tiempo.

---

## Hallazgos del EDA (periodo del 01/05/2026 al 26/11/2026)

- **El volumen está muy concentrado:** 10 operadoras hacen el 90% de los cobros exitosos, y la operadora 82 sola el 47%.
- **Hay muchas operadoras chicas:** 37 tienen menos de un cobro exitoso cada 2 horas, y 28 no tienen cobros en más del 95% de las horas.
- **Resultados de los intentos:** 79,7% `INSUFFICIENT_CREDIT`, 14,8% `SUCCESS`, 5,2% `ERROR` y 0,3% `TIME_OUT`. Las fallas técnicas no se mueven con `SUCCESS`, así que conviene monitorearlas aparte.
- **Tasa de éxito:** 15 operadoras tienen 100% porque el dataset solo registra sus cobros exitosos.
- **Hora del día:** es el factor más fuerte, y cada operadora tiene su propio horario:
  - La 82 hace el 83% de sus cobros entre las 4:00 y las 5:00.
  - La 32 hace el 86% a la 1:00 y la 29 el 71% a las 3:00.
  - La 59 y la 14 reparten los cobros a lo largo del día.
- **Día de la semana:** en la mayoría no cambia el nivel. Excepciones: la 5 cobra 2,6 veces su promedio los viernes, la 6 1,7 veces los miércoles, y la 29 y la 32 1,2 veces los viernes.
- **Día del mes:** efecto débil; solo un aumento el día 1 en la 14 (+25%) y la 6 (+37%).
- **Tendencias y cambios de esquema:** la 82 sube despacio; la 14, la 29 y la 80 bajan; la 59 repartió sus cobros en el día a fines de julio; la 5 pasó a cobrar fuerte los viernes desde el 19/06.
- **Autocorrelación:** en la 82 y la 59 predice la misma hora del día anterior (0,97), no la hora anterior; en la 14 las dos; la 6 es ruidosa, salvo el lag de una semana (0,65, la corrida de los miércoles).
- **Casos reales para validar el monitor:**
  - Operadora 6: 32 horas sin cobros (del 17/11 23:00 al 19/11 06:00), seguidas de un pico de recuperación de 6.629 cobros (19/11 07:00).
  - Operadora 29: cambio de nivel desde el 20/11, de unos 1.700 a unos 4.000 cobros por día.
  - Operadora 5: casi sin cobros del 15/06 al 18/06.

---

## Diseño del monitor

| | **Monitor diario** | **Monitor por bloques de 3 horas** |
|---|---|---|
| Operadoras | **Todas** | 82, 59, 14, 80, 32, 319 y 5 |
| Rango normal | p5-p95 | p1-p99 |
| Una fila es | Operadora × día | Operadora × bloque de 3 horas |
| Features de momento | día de la semana, día del mes, días para fin de mes | franja, día de la semana, día del mes, días para fin de mes |
| Features de estado (medianas robustas) | mediana de los últimos 7 días, mediana del mismo día de la semana en las últimas 4 semanas, media de los últimos 7 días | lo mismo, pero de la misma franja |
| Qué detecta | Caídas de un día entero, cambios de nivel, operadoras chicas | Una corrida que no se ejecutó, una caída de pocas horas |
| Demora de la alerta | ~22 h (al cerrar el día) | ~3 h (al cerrar el bloque, más la demora de carga) |

- **Un modelo global por nivel**, no uno por operadora. El target es `log1p(SUCCESS)`. La operadora **no** entra como variable: la escala y el patrón de cada una los aportan las medianas por franja y por día de la semana.
- **Regla de adaptación a cambios de nivel:** si la misma franja de los últimos 3 días quedó toda fuera del rango, y para el mismo lado, el cambio se da por confirmado y el rango se recentra en la mediana de esos 3 días. Las caídas a 0 no se adaptan, para que una interrupción larga siga alertando.
- **Umbral mínimo de desvío:** 30 cobros en el diario y 10 en bloques de 3 horas (`UMBRAL_MIN_COBROS`).
- **Posible mejora:** para alertar durante el día en el nivel diario, comparar el acumulado del día hasta la hora h con el acumulado esperado a esa hora.

### Decisiones

- ✅ **Enfoque: regresión cuantil.** El modelo estima el rango normal (p05-p95); si el valor real queda fuera y el desvío supera el mínimo, es una alerta, en cualquier dirección.
- ✅ **Modelo: Gradient Boosting cuantil**, sin la operadora como variable (con ella sobreajustaba y el límite inferior quedaba demasiado bajo).
- ✅ **Monitor diario para todas las operadoras.**
- ✅ **Bloques de 3 horas para las principales con patrón horario claro** (82, 59, 14, 80, 32, 319 y 5). Para 6, 3 y 29 alcanza con el diario. Los bloques de 1 hora no compensan: avisan 2 horas antes pero duplican o triplican las alertas.
- ✅ Se entrena con los últimos 12 meses del último tramo continuo (`VENTANA_MESES`); hoy son 7 meses.
- ✅ El notebook se ejecuta en local, no en Colab.

---

## Resultados de la comparación (test: 30/10 al 26/11/2026)

**Monitor diario (todas las operadoras):**

| Modelo | Cobertura | Alertas por operadora por semana | Ancho relativo | Caída total 24 h | Caída 50% 24 h | Caída total 6 h |
|---|---|---|---|---|---|---|
| Línea base | 82% | 0,32 | 0,81 | 90% | 76% | 41% |
| Regresión cuantil lineal | 90% | 0,19 | 0,52 | 87% | 44% | 21% |
| Random Forest + residuos | 83% | 0,43 | 0,29 | 86% | 71% | 46% |
| **Gradient Boosting cuantil** | 84% | 0,39 | 0,41 | 91% | 67% | 32% |
| Isolation Forest | – | 0,81 | – | 93% | 40% | 13% |

**Granularidad (10 operadoras principales, Gradient Boosting):**

| Bloque | Alertas por operadora por semana | Detección de una caída total de 6 h | Demora |
|---|---|---|---|
| 1 h | 13,4 | 90% | 1 h |
| **3 h** | **5,0** | **87%** | **3 h** |
| 24 h | 1,2 | 27% | 14 h |

**Casos reales:** la caída de la 6 del 18/11 alerta (y la recuperación del 19/11). La 29 alerta el 20, 21 y 22/11, y desde el 23/11 se adapta al nivel nuevo.

**Detalles de modelado:**
- Split temporal: train (hasta el 01/10) / validación (28 días) / test (últimos 28 días).
- Métricas: cobertura, alertas por operadora por semana, ancho relativo, pinball, WAPE, detección de anomalías simuladas y casos reales.
- Ningún modelo llega al 90% de cobertura en test: parte son eventos reales de noviembre y tendencias. Sin etiquetas, las alertas por semana son un techo de las falsas alarmas.

---

## Versión 1 (27/11/2026): primera versión para pruebas en producción

**Optimización de hiperparámetros** (búsqueda aleatoria de 16 combinaciones, pinball en 2 folds temporales, sin usar test):
- **Diario:** la configuración inicial ya era la mejor (learning rate 0,05, 300 iteraciones, 31 hojas, mínimo 50 por hoja).
- **Bloques de 3 horas:** 200 iteraciones, 63 hojas, mínimo 20 por hoja, L2 = 1, 80% de las variables por árbol. Mejora la pinball solo un 0,5%: el modelo es poco sensible a los hiperparámetros.
- **Ancho del rango** (elegido en validación): p5-p95 en el diario; **p1-p99** en bloques de 3 horas. En test, las alertas por operadora por semana bajan de 6,7 a 2,7 y siguen detectándose todas las caídas totales, pero la detección de caídas del 50% baja de 100% a 57%.

**Archivos:**
- `modelos/monitor_v1.joblib`: modelos de los dos niveles (un `HistGradientBoostingRegressor` por cuantil) y su configuración. Se carga solo con scikit-learn.
- `modelos/monitor_v1_config.json`: la configuración en texto.
- Entrenado con todos los datos del 01/05/2026 al 26/11/2026.

**Para correrlo en producción** falta un script que cada hora (o cada 3 horas) lea las últimas 5 semanas de datos, arme el dataset con la misma lógica de `armar_dataset` y aplique los modelos al último periodo completo (ya terminado de cargar).

---

## Etapa futura: mejora con feedback humano

Cuando el monitor esté en producción:

1. Cada alerta se registra y alguien del equipo la marca como **incidente real** o **falsa alarma** (y, si se puede, el tipo de incidente).
2. Con esas etiquetas se entrena un **clasificador** encima de la regresión cuantil. Usa como features el desvío respecto del rango, la duración, la operadora, la franja, etc. Decide qué alertas vale la pena notificar.
3. El clasificador se reentrena periódicamente con las etiquetas nuevas, así el monitor mejora con el uso y genera menos falsas alarmas.
4. Los periodos marcados como incidente se pueden excluir (o reemplazar por el valor esperado) al calcular las variables de estado y al reentrenar, para que una caída no se aprenda como "normal".

> Técnicamente no es aprendizaje por refuerzo sino aprendizaje supervisado con etiquetas humanas (*human-in-the-loop*). El efecto es el mismo que buscamos: el monitor aprende de las correcciones del equipo.

---

## Pendientes para próximas versiones

1. **Corrida de los miércoles de la operadora 6:** el diario alerta casi todos los miércoles. Revisar si la mediana del mismo día de la semana se ve afectada por la caída del 18/11 (fue miércoles) o si hace falta una feature específica.
2. **Umbral relativo al nivel:** hoy el mínimo es fijo en cobros; en las corridas grandes de la 82 alerta por desvíos de 1% o 2%.
3. **Etiquetar las alertas** de las primeras semanas con el equipo (incidente o falsa alarma): es la base de la etapa de feedback humano.
4. **Regla de adaptación:** revisar con casos reales si 3 días es el plazo correcto y si las caídas parciales sostenidas también deberían adaptarse.
5. **Operadoras de una sola corrida (29, 32):** puede convenir un chequeo específico a la hora de la corrida.
6. **Carga incompleta:** evaluar cada hora recién cuando terminó de cargarse.
7. **Reentrenamiento:** definir la frecuencia (por ejemplo, mensual) y excluir los periodos marcados como incidente.
8. **Backfill** del periodo del 22/04/2025 al 30/04/2026.
9. **Monitorear `ERROR` y `TIME_OUT`** aparte, como señal de fallas técnicas.

---

## Próximos pasos

1. **Script de producción** para evaluar cada periodo con los modelos de `modelos/monitor_v1.joblib` y enviar las alertas.
2. **Prueba en producción** de la versión 1, en paralelo, sin notificar todavía a todo el equipo.
3. Ir resolviendo los pendientes de arriba con lo que se vea en la prueba.
4. **Etapa futura:** feedback humano sobre las alertas y clasificador encima (ver arriba).

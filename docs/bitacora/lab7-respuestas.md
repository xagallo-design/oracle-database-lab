# Laboratorio 7 · Respuestas · E023

Alumno: E023
Semilla: 23
Fecha: 03/12/2026
Entorno: Oracle AI Database 26ai Free, FREEPDB1.

## Parte B · C01 · Más sesiones no es más rendimiento

### 1. Llamadas por segundo, p95 y número recomendado de sesiones

Con una sesión obtuve 7,3 llamadas/s y una p95 de 150,4 ms.
Con dos sesiones obtuve 14,5 llamadas/s y una p95 de aproximadamente 201 ms.
Con ocho sesiones obtuve 14,7 llamadas/s y una p95 de 975,5 ms.

Recomendaría dos sesiones porque prácticamente mantienen el rendimiento de ocho sesiones, pero reducen considerablemente la latencia y la cola de CPU.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T101557Z_C01_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261203T101645Z_C01_validar.txt

### 2. Evento dominante con ocho sesiones

El evento dominante fue resmgr:cpu quantum, con 241 muestras, correspondientes al 74,2 % de la actividad. Las restantes 84 muestras estaban ON CPU.

Oracle Free dispone de un límite de dos CPU. Con ocho sesiones, el AAS alcanzó 7,9, superando la capacidad disponible y provocando esperas para conseguir tiempo de CPU.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T101558Z_C01_diagnosticar.txt

### 3. Ley de Little

La ley de Little establece N = X · R, utilizando el throughput y el tiempo medio de respuesta en segundos.

- Una sesión: 7,3 × 0,1339 = 0,98.
- Dos sesiones: 14,5 × 0,1370 = 1,99.
- Ocho sesiones: 14,7 × 0,5356 = 7,87.

Los resultados se aproximan a la concurrencia de cada tanda. El aumento de sesiones por encima de la capacidad disponible incrementa principalmente el tiempo de espera.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T101646Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos

### 1. Análisis completos y tiempos

| Modalidad | Llamadas | Hard parses | Tiempo total |
|---|---:|---:|---:|
| Literales | 5000 | 5050 | 2540 ms |
| Variables de enlace | 5000 | 31 | 170 ms |
| CURSOR_SHARING = FORCE | 5000 | 31 | 290 ms |

Las variables de enlace redujeron los análisis completos aproximadamente un 99,39 % y el tiempo total un 93,31 %. También redujeron los cursores observados de 566 a uno.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T101815Z_C03_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T101816Z_C03_observar.txt

### 2. CURSOR_SHARING = FORCE como solución temporal

FORCE sustituye automáticamente los literales por variables internas, como SYS_B_0, permitiendo reutilizar cursores. Sin embargo, puede modificar las decisiones de selectividad del optimizador y no corrige el defecto original de la aplicación.

En V$SQL, numerosas sentencias con SQL_ID diferentes y una misma FORCE_MATCHING_SIGNATURE permiten identificar consultas equivalentes que solo cambian sus literales. La solución definitiva es utilizar variables de enlace en la aplicación.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T101816Z_C03_observar.txt

## Parte C · C04 · El informe que se desborda a TEMP

### 1. TEMP, tipo de pasada y tiempo

| Modalidad | Filas | Bloques TEMP escritos | Tipo de pasada | Tiempo |
|---|---:|---:|---|---:|
| LEGADO | 1000000 | 5456 | ONE PASS | 5080 ms |
| AUTO_COMPLETO | 1000000 | 0 | OPTIMAL | 770 ms |
| AUTO_TOP100 | 100 | 0 | OPTIMAL | 110 ms |

El disparador C04_LEGADO establecía WORKAREA_SIZE_POLICY = MANUAL y SORT_AREA_SIZE = 1048576, limitando la memoria de ordenación a 1 MB.

Al eliminar esta configuración heredada y utilizar la política automática, el informe completo dejó de escribir en TEMP.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T101851Z_C04_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T101858Z_C04_observar.txt

### 2. Diferencia entre TOP 100 e informe completo

El TOP 100 necesita mantener un conjunto mucho menor de filas durante la ordenación, mediante una operación TOP-N o STOPKEY.

El informe completo debe procesar un millón de filas. Con la política MANUAL y solamente 1 MB disponible, necesitaba escribir y leer datos en TEMP. Con la política automática, también pudo ejecutarse completamente en memoria en esta prueba.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T101858Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real

### 1. Predicado que identifica el problema

El predicado problemático es:

filter(TO_NUMBER("CODIGO_POSTAL")=:B1)

La aplicación enviaba el código postal como NUMBER, mientras que la columna CODIGO_POSTAL es VARCHAR2. Oracle realizaba una conversión implícita sobre la columna, impidiendo utilizar normalmente el índice existente sobre ella.

La solución consistió en utilizar un argumento VARCHAR2 compatible con el tipo de la columna.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T102005Z_C07_diagnosticar.txt

### 2. Lecturas, p95 y limitaciones de EXPLAIN PLAN

| Indicador | V1 | V2 |
|---|---:|---:|
| Lecturas por búsqueda | 5227 | 95 |
| Latencia p95 | 58,9 ms | 0,7 ms |

La reducción de lecturas fue del 98,18 %. La V2 utilizó INDEX RANGE SCAN sobre IX_T6_PED_CP.

EXPLAIN PLAN genera una estimación y no reproduce necesariamente los tipos de las variables de enlace utilizados por la aplicación durante la ejecución real. Por ello, es necesario consultar el cursor ejecutado y sus predicados mediante DBMS_XPLAN.DISPLAY_CURSOR.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T102011Z_C07_validar.txt

## Parte D · C08 · E-Rows frente a A-Rows

### 1. Estimación y filas reales

| Indicador | Antes | Después |
|---|---:|---:|
| Clientes estimados | 3 | 50 |
| Clientes reales | 56 | 56 |

La primera desviación relevante aparece en el acceso a CLIENTE, al aplicar conjuntamente los filtros de ciudad y comunidad.

Antes de crear el grupo de columnas, el optimizador subestimaba considerablemente el número de clientes. Después, la estimación quedó mucho más próxima al valor real.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T102050Z_C08_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T102054Z_C08_validar.txt

### 2. Selectividades correlacionadas

El optimizador utilizaba las estadísticas individuales de CIUDAD y COMUNIDAD, estimando sus selectividades como si ambas columnas fueran independientes.

Sin embargo, una ciudad está relacionada con su comunidad. Las estadísticas extendidas del grupo (CIUDAD, COMUNIDAD) permiten representar esa dependencia y obtener una estimación conjunta más realista.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T102055Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas

### 1. Cardinalidad, método de unión y lecturas

| Indicador | Antes | Después |
|---|---:|---:|
| Filas según estadísticas | 100 | 200100 |
| Filas reales | 200100 | 200100 |
| STALE | YES | NO |
| Método de unión | NESTED LOOPS | HASH JOIN |
| Lecturas lógicas | 212241 | 5907 |

La carga introdujo 200000 filas nuevas en CARRITO. Las estadísticas antiguas provocaban una estimación incorrecta y un número elevado de accesos mediante bucles anidados.

La actualización de estadísticas permitió elegir HASH JOIN y reducir las lecturas aproximadamente un 97,22 %.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T102228Z_C12_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T102233Z_C12_validar.txt

### 2. Recogida automática de estadísticas

La tarea automática de estadísticas se ejecuta en ventanas de mantenimiento y no garantiza una actualización inmediata después de una carga masiva.

El responsable del proceso de carga, coordinado con el DBA, debe recoger estadísticas representativas al finalizar la carga y antes de ejecutar los informes que dependen de esos datos.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T102234Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red

### 1. Ciclo de estadísticas

Primero se estableció PUBLISH = FALSE y se recogieron estadísticas pendientes, consultables en DBA_TAB_PENDING_STATS y DBA_COL_PENDING_STATS.

Después se probaron en una sesión con OPTIMIZER_USE_PENDING_STATISTICS = TRUE. Una vez comprobada la mejora, se publicaron mediante DBMS_STATS.PUBLISH_PENDING_STATS y se devolvió PUBLISH a TRUE.

La estimación del estado E pasó a coincidir con las 185277 filas reales y DBA_TAB_COL_STATISTICS mostró un histograma FREQUENCY.

El historial se comprobó en DBA_TAB_STATS_HISTORY, con una retención de 31 días. Se probó la restauración mediante RESTORE_TABLE_STATS y el bloqueo mediante LOCK_TABLE_STATS, comprobando STATTYPE_LOCKED en DBA_TAB_STATISTICS.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T102326Z_C13_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T102327Z_C13_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T102332Z_C13_observar.txt

### 2. Error de estadísticas bloqueadas

Al intentar recoger estadísticas sobre PEDIDO después de bloquearlas, Oracle devolvió:

ORA-20005: object statistics are locked (stattype = ALL)

Si es necesario actualizar deliberadamente una tabla bloqueada, puede utilizarse GATHER_TABLE_STATS con force => TRUE, o desbloquearla antes mediante UNLOCK_TABLE_STATS.

El bloqueo protege estadísticas representativas frente a recogidas no deseadas y no debe eliminarse sin valorar su finalidad.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T102332Z_C13_observar.txt

## Parte E · C14 · El índice invisible

### 1. Lecturas y prueba aislada

Las lecturas lógicas por apertura del panel disminuyeron de 5265 a 118, aproximadamente un 97,76 %.

El índice IX_T6_C14_PEND se creó inicialmente como INVISIBLE. Se habilitó OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE únicamente en la sesión de prueba, evitando que el resto de sesiones utilizara el nuevo índice.

Tras comprobar la mejora, se cambió a VISIBLE y se verificó que su estado era VALID.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T102410Z_C14_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T102411Z_C14_validar.txt

### 2. Coste de mantenimiento y redo

| Configuración | Redo generado |
|---|---:|
| Sin mantener el índice | 9007 KB |
| Índice INVISIBLE | 10403 KB |
| Índice VISIBLE | 10403 KB |

La invisibilidad impide que el optimizador utilice normalmente el índice, pero no evita su mantenimiento durante las operaciones DML.

Los índices visible e invisible generaron exactamente el mismo redo en esta prueba. La invisibilidad es una herramienta para probar planes y revertir cambios, no para eliminar el coste de escritura.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T102415Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM

### 1. SLI, SLO e instantáneas AWR

El SLI utilizado fue la latencia p95 de las búsquedas por código postal. El SLO exigía una p95 inferior a 20 ms.

| Indicador | V1 | V2 |
|---|---:|---:|
| Latencia p95 | 79,3 ms | 0,45 ms |
| Búsquedas | 4036 | 34025 |
| Ejecuciones registradas en AWR | 3989 | 32965 |
| Tiempo medio SQL | 66,85 ms | 0,23 ms |
| Lecturas por ejecución AWR | 5221 | 94 |
| PLAN_HASH_VALUE | 2571571058 | 2982358210 |

La p95 disminuyó aproximadamente un 99,43 % y la capacidad aumentó 8,43 veces.

El intervalo AWR de V1 fue 22 a 24, incluyendo una captura adicional durante la carga. Para V2 también se realizaron capturas adicionales durante la ejecución para conservar sus estadísticas y su plan.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T104607Z_C17_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261203T104848Z_C17_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T105023Z_C17_observar.txt

### 2. Diagnóstico y cambio aplicado

ASH identificó el SQL_ID 0dbx7196jdajy, con 235 muestras ON CPU y 42 muestras resmgr:cpu quantum.

AWR registró 3989 ejecuciones de la sentencia V1, 266,7 segundos acumulados y 5221 lecturas por ejecución.

ADDM identificó Top SQL Statements, con un impacto del 87,88 %, y Resource Manager CPU Throttling, con un 24,99 %. Estas herramientas identificaban el consumo y su origen, pero era necesario examinar el plan y los tipos de datos para determinar la causa concreta.

El único cambio funcional fue sustituir la llamada a BUSCAR_CP_V1, con argumento NUMBER, por BUSCAR_CP_V2, con argumento VARCHAR2. El plan pasó de TABLE ACCESS FULL a INDEX RANGE SCAN sobre IX_T6_PED_CP.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T104610Z_C17_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T104641Z_C17_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T105023Z_C17_observar.txt

### Incidencia durante la validación de C17

Durante las pruebas se observó que los cursores dejaban de estar disponibles en V$SQL al finalizar las cargas. No se pudo determinar con certeza el mecanismo responsable de su desaparición.

Se realizaron capturas adicionales mediante DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT('ALL') mientras las consultas estaban activas. Esto permitió recuperar los planes históricos y las estadísticas de ambas versiones desde AWR.

También se registraron manualmente las líneas base mediante las herramientas del kit:

- ANTES: SQL_ID 0dbx7196jdajy, 3588 ejecuciones, 66,62 ms por ejecución y 5220 lecturas.
- DESPUES: SQL_ID 53mx77snb43uw, 1417 ejecuciones, 0,35 ms por ejecución y 95 lecturas.

La segunda línea base se obtuvo mediante una carga auxiliar y no sustituye la comparación AWR de las cargas principales.

El validador automático original obtuvo tres comprobaciones OK y dos FALLO, correspondientes al registro de líneas base y a la comprobación del índice en la caché de cursores. Las pruebas complementarias demostraron posteriormente la existencia de las líneas base y el uso del índice.

Se conservaron las evidencias originales sin modificar el validador. La aceptación de estas comprobaciones complementarias queda pendiente de la verificación final.

## Parte F · C18 · SQL Plan Management

### 1. Planes y lecturas

| Situación | PLAN_HASH_VALUE | Lecturas por ejecución |
|---|---:|---:|
| Lunes | 1767728868 | 194 |
| Martes | 2571571058 | 5227 |
| Con SPM | 1767728868 | 191 |

El SQL_ID permaneció igual: 8hn59jfgw00y7. El cambio de estadísticas provocó una regresión del plan sin modificar el código de la aplicación.

Se recuperó el plan bueno mediante SQL Plan Management. Las lecturas disminuyeron aproximadamente un 96,35 % respecto al plan del martes, manteniendo las estadísticas de ese día.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T105247Z_C18_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261203T105347Z_C18_validar.txt

### 2. Evolución del plan

El plan bueno SQL_PLAN_0a27u7nan424ba00b9863 quedó habilitado y aceptado.

El nuevo plan SQL_PLAN_0a27u7nan424b95a18d93 quedó habilitado, pero no aceptado. La tarea de evolución TASK_182 comparó ambos planes y determinó que el nuevo no cumplía el criterio de beneficio.

SPM protege frente a regresiones, pero no elimina su causa. Queda pendiente corregir las preferencias de estadísticas SIZE 1 y recuperar estadísticas representativas, incluyendo el histograma necesario sobre ESTADO.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261203T105349Z_C18_observar.txt

## Parte G · Incidente 1 · INC-605

- **Síntoma (con números):** El informe de cestas abandonadas presentaba una regresión después de una carga de 173000 filas nuevas. Las estadísticas indicaban 100 filas, frente a las 173100 filas reales.

- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 y RB-2. Se consultó t6 estad CESTA para revisar la cardinalidad, el estado STALE, el bloqueo y las modificaciones de la tabla. Las vistas relevantes fueron DBA_TAB_STATISTICS y DBA_TAB_MODIFICATIONS. La verificación inicial confirmó el problema de estadísticas y del método de unión.

- **Causa raíz:** Las estadísticas estaban bloqueadas con LOCKED = ALL y obsoletas con STALE = YES. El bloqueo impedía su actualización automática y provocaba una estimación incorrecta de cardinalidad.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

  EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6','CESTA')

  EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','CESTA',CASCADE=>TRUE,NO_INVALIDATE=>FALSE)

  Se desbloquearon y actualizaron las estadísticas para representar correctamente el volumen de datos existente.

- **Verificación (archivo de evidencia con todo OK):** Las estadísticas pasaron a indicar 173100 filas, coincidiendo con las reales. STALE pasó a NO, desapareció el bloqueo y el informe volvió a utilizar HASH JOIN. Las dos comprobaciones de reparación fueron OK.

  Evidencias:
  - docs/bitacora/lab7/evidencia/incidentes/20261203T105636Z_INC-605_verificar.txt
  - docs/bitacora/lab7/evidencia/incidentes/20261203T110047Z_INC-605_verificar.txt

- **Prevención (qué evitaría que se repita):** Revisar los bloqueos y recoger estadísticas representativas después de cargas masivas. Se mantienen desbloqueadas para permitir futuras actualizaciones automáticas. En producción, probar estadísticas pendientes antes de publicarlas.

## Parte G · Incidente 2 · INC-611

- **Síntoma (con números):** El listado de clientes de Ciudad1319 y COM11 estimaba únicamente 3 clientes cuando realmente existían 49.

- **Playbook y pasos seguidos (herramientas y vistas):** PB-2 y RB-2. Se consultó t6 estad CLIENTE y se comparó la estimación con la cardinalidad real. Se comprobó la ausencia del grupo de columnas mediante las estadísticas y extensiones de CLIENTE. Las vistas relevantes fueron DBA_TAB_COL_STATISTICS y DBA_STAT_EXTENSIONS.

- **Causa raíz:** El optimizador no disponía de estadísticas conjuntas de CIUDAD y COMUNIDAD, por lo que estimaba sus selectividades sin representar correctamente la correlación existente.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

  SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6','CLIENTE','(CIUDAD,COMUNIDAD)') FROM DUAL;

  EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','CLIENTE',METHOD_OPT=>'FOR ALL COLUMNS SIZE 1 FOR COLUMNS (CIUDAD,COMUNIDAD) SIZE 1',NO_INVALIDATE=>FALSE)

  Se creó el grupo de columnas y se recogieron sus estadísticas para mejorar la estimación conjunta.

- **Verificación (archivo de evidencia con todo OK):** La estimación pasó de 3 a 50 clientes, frente a los 49 reales. El error relativo disminuyó del 93,88 % al 2,04 %. Se comprobó la existencia de la extensión SYS_STUBJHRJ63BYYQ61EBQAQU2TM_. Las dos comprobaciones de reparación fueron OK.

  Evidencias:
  - docs/bitacora/lab7/evidencia/incidentes/20261203T105811Z_INC-611_verificar.txt
  - docs/bitacora/lab7/evidencia/incidentes/20261203T110048Z_INC-611_verificar.txt

- **Prevención (qué evitaría que se repita):** Identificar columnas correlacionadas utilizadas conjuntamente en consultas frecuentes, mantener sus estadísticas extendidas y revisar las diferencias entre E-Rows y A-Rows.

## Parte G · Incidente 3 · INC-612

- **Síntoma (con números):** La búsqueda de recuperación de contraseña para Cliente19653@TiendaSur.es realizaba 1426 lecturas y recorría la tabla CLIENTE.

- **Playbook y pasos seguidos (herramientas y vistas):** PB-5 y RB-3. Se utilizó t6 indices CLIENTE, t6 top 5 cpu y la verificación del incidente. Se comprobó que existía un índice convencional sobre EMAIL, pero faltaba el índice basado en función. Las vistas relevantes fueron DBA_INDEXES, DBA_IND_EXPRESSIONS y DBA_INDEX_USAGE.

- **Causa raíz:** Se había eliminado el índice funcional necesario para resolver eficientemente el predicado UPPER(EMAIL). El índice convencional sobre EMAIL no proporcionaba la misma ruta de acceso.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

  CREATE INDEX T6.IX_T6_CLI_EMAIL_UPPER
  ON T6.CLIENTE (UPPER(EMAIL))
  TABLESPACE TBS_T6;

  EXEC DBMS_STATS.GATHER_INDEX_STATS('T6','IX_T6_CLI_EMAIL_UPPER')

  Se recuperó el acceso selectivo sobre la expresión utilizada por la consulta.

- **Verificación (archivo de evidencia con todo OK):** El índice quedó VALID y VISIBLE. La primera verificación registró 66 lecturas y la verificación final registró 35. La reducción final respecto a las 1426 lecturas iniciales fue del 97,55 %. Las tres comprobaciones de reparación fueron OK.

  Evidencias:
  - docs/bitacora/lab7/evidencia/incidentes/20261203T105935Z_INC-612_verificar.txt
  - docs/bitacora/lab7/evidencia/incidentes/20261203T110030Z_INC-612_verificar.txt
  - docs/bitacora/lab7/evidencia/incidentes/20261203T110048Z_INC-612_verificar.txt

- **Prevención (qué evitaría que se repita):** Consultar DBA_INDEX_USAGE y el historial de ejecución durante varias semanas antes de retirar índices. Utilizar INVISIBLE antes que DROP permite detectar regresiones y revertir la decisión sin reconstruir el índice. También deben revisarse consultas poco frecuentes pero importantes para la aplicación.

### Resumen de incidentes

| Incidente | Causa | Solución | Comprobaciones de reparación |
|---|---|---|---|
| INC-605 | Estadísticas bloqueadas y obsoletas | Desbloquear y actualizar | 2/2 OK |
| INC-611 | Columnas correlacionadas | Estadísticas extendidas | 2/2 OK |
| INC-612 | Ausencia de índice funcional | Índice sobre UPPER(EMAIL) | 3/3 OK |

Resultado: 3 incidentes resueltos y 7/7 comprobaciones de reparación satisfactorias en la verificación conjunta.

## Parte H · Reflexión

### 1. Cambio con mayor mejora y menor riesgo

Considero que la corrección del tipo de dato utilizado en C17 fue uno de los cambios con mayor beneficio y menor riesgo estructural.

Sustituir el argumento NUMBER por VARCHAR2 permitió utilizar el índice existente sin crear nuevos índices ni modificar parámetros globales de Oracle.

La latencia p95 disminuyó de 79,3 a 0,45 ms, las lecturas AWR por ejecución pasaron de 5221 a 94 y la capacidad aumentó de 4036 a 34025 búsquedas.

El caso demuestra que identificar la causa raíz puede ser más efectivo que aumentar recursos o modificar indiscriminadamente la configuración de la base de datos.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261203T104848Z_C17_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261203T105023Z_C17_observar.txt

### 2. Caso no evaluable

No consta la ejecución completa de ningún caso opcional independiente.

El incidente INC-612 permitió aplicar conceptos del caso C16, especialmente la diferencia entre un índice convencional y un índice basado en función. También permitió comprender la importancia de comprobar el uso de los índices antes de eliminarlos.

No se reclama la realización completa de C16 para la certificación.


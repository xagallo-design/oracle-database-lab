# Laboratorio 8 · Respuestas · E023

## Parte B · C01 · La sesión bloqueadora

1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

La sesión bloqueadora era la de Ana, que había dejado una transacción abierta sin confirmar y estaba INACTIVE. Había tres sesiones esperando por el evento enq: TX - row lock contention. Al terminar la sesión bloqueadora se deshizo su operación de -10 y se completaron las tres transferencias de 5, dejando el saldo en 1015. Me falta comprobar el SID y los segundos exactos en el diagnóstico.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143129Z_C01_diagnosticar.txt`

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Subir el aislamiento no soluciona el problema porque la transacción sigue manteniendo sus bloqueos. Reiniciar la base afectaría a todos los usuarios y no solucionaría la causa original. Configuré MAX_IDLE_BLOCKER_TIME en 5 minutos para limitar el tiempo que una sesión inactiva puede permanecer bloqueando a otras. Después del arreglo quedaron 0 sesiones esperando.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143258Z_C01_validar.txt`

## Parte B · C02 · El interbloqueo (ORA-00060)

1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

La sesión L1 realizaba una transferencia de 201 a 202 y la sesión L2 realizaba otra de 202 a 201. Cada sesión tenía bloqueada una cuenta y necesitaba acceder a la que tenía bloqueada la otra, formando una espera circular. L1 recibió ORA-00060 y L2 terminó correctamente. Los saldos quedaron en 1020 y 980, manteniendo la suma de 2000.

Las dos filas literales del grafo deben comprobarse en el diagnóstico.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143339Z_C02_diagnosticar.txt`

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshizo la sentencia que produjo el interbloqueo, no necesariamente toda la transacción. En este caso el manejador de excepciones ejecutó un ROLLBACK para deshacer la transferencia completa. Solucioné el problema utilizando FOR UPDATE con ORDER BY para bloquear las cuentas siempre en el mismo orden. Después obtuve dos transferencias correctas, ningún ORA-00060 y saldos de 1010 y 990.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143530Z_C02_validar.txt`

## Parte B · C03 · La clave ajena sin índice

1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El problema estaba relacionado con la clave ajena MOVIMIENTO.ID_CUENTA, que no tenía un índice adecuado. En Oracle 26ai la espera podía manifestarse como una contención TX, en lugar del bloqueo TM que suele aparecer en versiones anteriores. La operación DELETE entraba en conflicto con una transacción abierta en la tabla hija MOVIMIENTO. Debo comprobar el evento, REQUEST y objeto exactos en el diagnóstico.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143725Z_C03_validar.txt`

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes de crear el índice, el DELETE tenía que esperar a que terminara la transacción concurrente. Después de indexar MOVIMIENTO.ID_CUENTA, el DELETE terminó inmediatamente aunque existiera un INSERT abierto en la tabla hija. Utilicé ONLINE para reducir el impacto sobre las operaciones concurrentes durante la creación del índice. La validación mostró 0 sesiones esperando bloqueos TM o TX. Falta precisar el tiempo inicial exacto.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143725Z_C03_validar.txt`

## Parte B · C04 · La actualización perdida

1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

El saldo inicial de la cuenta 400 era 1000. Al realizar tres ingresos de 100 esperaba obtener 1300, pero el saldo incorrecto era 1100 porque las sesiones trabajaban con el mismo valor inicial.

    S1 lee 1000 -> calcula 1100
    S2 lee 1000 -> calcula 1100
    S3 lee 1000 -> calcula 1100
    S1 escribe 1100
    S2 escribe 1100
    S3 escribe 1100

Después de corregir el procedimiento obtuve un saldo de 1300 y 0 errores.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143758Z_C04_validar.txt`

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

SELECT FOR UPDATE permite bloquear la fila antes de leerla y evita que otra sesión la modifique mientras realizo los cálculos, aunque aumenta las esperas. UPDATE atómico permite incrementar directamente el saldo con saldo = saldo + cantidad y evita utilizar un valor antiguo. El control optimista utiliza una columna de versión para detectar modificaciones concurrentes, pero requiere gestionar los conflictos y reintentos. Para un incremento sencillo utilizaría el UPDATE atómico.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143758Z_C04_validar.txt`

## Parte B · C09 · ORA-00054 y la cola de pagos

1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

El ALTER TABLE falló porque una sesión mantenía una transacción abierta sobre PAGO_PENDIENTE. El bloqueo DML era incompatible con el bloqueo exclusivo necesario para modificar la estructura de la tabla. DDL_LOCK_TIMEOUT estaba inicialmente en 0, por lo que la operación devolvió ORA-00054 sin esperar. Falta comprobar el SID, MODULE/ACTION y LOCKED_MODE exactos de esta ejecución.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143945Z_C09_validar.txt`

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

El segundo cobrador pudo seleccionar las filas que no estaban bloqueadas por el primero utilizando SKIP LOCKED. NOWAIT devuelve un error inmediatamente si existe un bloqueo, WAIT n espera como máximo los segundos indicados y SKIP LOCKED omite las filas ocupadas. Configuré DDL_LOCK_TIMEOUT en 60 para permitir que el ALTER TABLE esperara. Finalmente ESTADO quedó como VARCHAR2(12) y no quedaron sesiones bloqueando la tabla. Falta comprobar los identificadores de las filas y el tiempo real de espera.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T143945Z_C09_validar.txt`

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Los saldos iniciales eran 1000 para la cuenta 501, 1000 para la 502 y 0 para la 503. Después del arreglo obtuve 900, 1100 y 0 respectivamente. Utilicé SAVEPOINT para poder deshacer la parte correspondiente a la comisión sin perder la transferencia principal. ROLLBACK TO no finaliza la transacción, por lo que todavía es necesario ejecutar COMMIT o ROLLBACK. Quedó registrada una comisión pendiente.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T142940Z_C13_validar.txt`

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 ya estaba esperando a la transacción bloqueadora antes de ejecutar ROLLBACK TO, por lo que podía continuar esperando hasta que terminara dicha transacción. S3 llegó después y pudo adquirir el bloqueo liberado. La tabla tenía un bloqueo TM ROW EXCLUSIVE, modo 3. SHARE es incompatible con ROW EXCLUSIVE y por eso produjo ORA-00054 al utilizar NOWAIT. ROW SHARE sí es compatible con ese modo.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T142923Z_C13_diagnosticar.txt`

## Parte B · C14 · Lectura consistente del cuadre

1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

Con READ COMMITTED las consultas pueden utilizar diferentes imágenes de los datos y observar el ingreso de 500 realizado entre ambas lecturas. SERIALIZABLE y READ ONLY mantienen una imagen consistente durante toda la transacción, evitando esa diferencia. En la validación con READ ONLY obtuve una diferencia de 0, mientras que el ingreso quedó confirmado y la cuenta 1 terminó con un saldo de 1500.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144027Z_C14_validar.txt`

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

El UPDATE dentro de la transacción READ ONLY produjo ORA-01456 porque este modo no permite modificar los datos. Mantener una transacción de lectura durante mucho tiempo implica que Oracle necesita conservar las versiones anteriores de los datos durante más tiempo. Si el undo necesario se reutiliza antes de que termine la consulta, puede aparecer ORA-01555.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144027Z_C14_validar.txt`

## Parte C · C05 · ORA-01555

1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

El undo inicial era de 10 MB, sin autoextensión y con UNDO_RETENTION de 900 segundos. El informe falló porque el espacio disponible no permitía conservar todas las versiones antiguas necesarias. Después amplié el undo a 200 MB, activé la autoextensión y configuré la retención en 1800 segundos. El informe terminó leyendo las 200000 filas. MAXQUERYLEN indica la duración de la consulta más larga y SSOLDERRCNT contabiliza los errores ORA-01555. Falta comprobar el segundo exacto del fallo y los valores concretos de ambos contadores.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144212Z_C05_diagnosticar.txt`

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144252Z_C05_validar.txt`

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

El error lo sufre la sesión lectora cuando necesita consultar una versión antigua de los datos que ya no está disponible. Las sesiones escritoras generan undo y pueden provocar que se reutilice el espacio. RETENTION GUARANTEE impide reutilizar el undo no expirado, pero si el espacio se agota puede provocar que fallen las escrituras. Por eso preferí aumentar el espacio disponible y permitir la autoextensión.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144252Z_C05_validar.txt`

## Parte C · C06 · ORA-30036

1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

La carga de 200000 filas necesitaba 5651 bloques de undo, equivalentes aproximadamente a 44,1 MB. El tablespace inicial tenía solamente 10 MB y no podía crecer, por lo que apareció ORA-30036. Después de ampliar el espacio disponible y activar la autoextensión, la carga pudo completarse correctamente.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144355Z_C06_validar.txt`

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Si dividiera la carga en varios lotes con COMMIT, perdería la atomicidad de la operación completa. Si fallara un lote posterior, los anteriores ya estarían confirmados y no podría deshacerlos con un único ROLLBACK. Solo aceptaría esta solución cuando los lotes fueran independientes y existiera un mecanismo para continuar la carga sin duplicar registros. En este caso preferí ampliar el undo para conservar la atomicidad.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144355Z_C06_validar.txt`

## Parte C · C12 · Recuperación de la instancia

1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Después de ejecutar SHUTDOWN ABORT y recuperar la instancia, la cuenta 1 tenía un saldo de 1111 y la cuenta 2 tenía un saldo de 1000. La primera modificación sobrevivió porque había ejecutado COMMIT antes de la caída. La segunda se deshizo porque todavía no estaba confirmada. El alert log registró Completed crash recovery y FREEPDB1 quedó abierta en READ WRITE.

    Completed crash recovery

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144457Z_C12_validar.txt`

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El roll forward utiliza el redo para reconstruir los cambios necesarios que todavía no se habían escrito en los archivos de datos. El rollback utiliza el undo para deshacer las transacciones que no estaban confirmadas. No tuve que restaurar ninguna copia de seguridad porque se trataba de una caída de la instancia y no de una pérdida de los archivos de la base de datos.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144457Z_C12_validar.txt`

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

El SCN que anoté fue 10376508. Antes del DELETE había 20 movimientos asociados a la cuenta 77 y después quedaron 0. Utilizando AS OF SCN pude consultar los 20 movimientos anteriores y recuperarlos. Podía hacerlo mientras Oracle conservara el undo necesario. UNDO_RETENTION era de 900 segundos, aunque sin RETENTION GUARANTEE ese tiempo no garantiza que el undo siga disponible.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144610Z_C15_validar.txt`

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Con TEMP_UNDO_ENABLED = FALSE, el undo de las operaciones temporales utiliza el tablespace de undo normal y genera redo asociado. Con TRUE se almacena en TEMP y se reduce el redo generado. Al cambiar UNDO_TABLESPACE, los segmentos antiguos con transacciones pendientes pueden quedar PENDING OFFLINE mientras los nuevos pasan a atender las nuevas transacciones. Finalmente restauré UNDOTBS1 y eliminé UNDO_L8B. Falta comprobar los bytes exactos de redo y los estados observados de los segmentos.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261203T144610Z_C15_validar.txt`

## Parte D · Incidente 1 · INC-807

- **Síntoma (con números):** El mantenimiento de PAGO_PENDIENTE no podía ampliar la columna ESTADO de VARCHAR2(10) a VARCHAR2(15). La verificación inicial mostró una sesión bloqueadora y la longitud incorrecta de 10 caracteres.

- **Pasos del PB-8 seguidos (herramientas y vistas):** Utilicé los apartados C y A del playbook PB-8 para diagnosticar el bloqueo. Revisé las sesiones, los bloqueos sobre PAGO_PENDIENTE y las transacciones abiertas mediante las herramientas t8 bloqueos, t8 locks y t8 transacciones.

- **Causa raíz:** Una sesión mantenía una transacción abierta sobre PAGO_PENDIENTE. El bloqueo impedía conseguir el bloqueo exclusivo necesario para modificar la estructura de la tabla. Identifiqué la sesión con SID 58.

- **Arreglo aplicado (órdenes exactas) y por qué ese:** Terminé la sesión bloqueadora mediante t8 matar 58. Después amplié la columna ESTADO a VARCHAR2(15) mediante ALTER TABLE. Elegí esta solución porque permitía liberar el bloqueo sin reiniciar toda la instancia.

- **Verificación (archivo de evidencia con todo OK):** La columna ESTADO quedó con una longitud de 15 caracteres, no quedaron sesiones bloqueadoras y los tres controles del incidente terminaron correctamente.

  `docs/bitacora/lab8/evidencia/incidentes/20261203T145258Z_INC-807_verificar.txt`

- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Evitaría mantener transacciones abiertas innecesariamente y realizaría los cambios de estructura durante periodos de menor actividad. También utilizaría un tiempo de espera razonable para el DDL. Terminar una sesión sería el último recurso porque implica deshacer su trabajo pendiente.

## Parte D · Incidente 2 · INC-805

- **Síntoma (con números):** La carga masiva fallaba con ORA-30036 porque el tablespace de undo tenía solamente 10 MB y no permitía la autoextensión.

- **Pasos del PB-8 seguidos (herramientas y vistas):** Seguí el apartado F del playbook PB-8. Revisé el espacio disponible en el undo, las transacciones activas y el error registrado mediante t8 undo, t8 transacciones y t8 alert. Comprobé también la configuración de los archivos del tablespace.

- **Causa raíz:** El espacio disponible en UNDO_L8 era insuficiente para almacenar el undo generado por la carga completa. Al estar desactivada la autoextensión, Oracle no podía conseguir más espacio.

- **Arreglo aplicado (órdenes exactas) y por qué ese:** Amplié el archivo de datos de UNDO_L8 mediante ALTER DATABASE DATAFILE con RESIZE 200M y AUTOEXTEND ON NEXT 50M MAXSIZE 2G. Elegí ampliar el undo en lugar de dividir la carga en varios COMMIT para conservar la atomicidad de la transacción.

- **Verificación (archivo de evidencia con todo OK):** Los tres controles terminaron correctamente. El undo quedó configurado con 200 MB, autoextensión activada, un máximo de 2048 MB y retención NOGUARANTEE.

  `docs/bitacora/lab8/evidencia/incidentes/20261203T145301Z_INC-805_verificar.txt`

- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Monitorizaría el consumo de undo y dimensionaría el tablespace según las transacciones más grandes. Mantendría la autoextensión con un límite máximo para evitar agotar el almacenamiento. Aceptaría utilizar más espacio en disco para garantizar que las operaciones puedan completarse sin perder su atomicidad.

## Parte E · Reflexión

1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El caso C01 me parece especialmente aplicable a sistemas con varios usuarios, porque una transacción abierta puede impedir que otros usuarios realicen sus operaciones. Ahora, antes de reiniciar una base de datos, comprobaría las sesiones activas, el árbol de bloqueos y las transacciones pendientes. Intentaría solucionar la causa del bloqueo y evitar que vuelva a producirse.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No he incluido ningún caso opcional porque las evidencias disponibles corresponden a los once casos obligatorios y los dos incidentes.


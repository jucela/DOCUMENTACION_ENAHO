# Guía de Diagnóstico y Resolución de Errores en Producción - ENAHOWEB

> **Propósito**: Manual técnico y operativo para identificar, diagnosticar y resolver los errores más frecuentes ocurridos durante las fases de **Transferencia** y **Carga a Base de Datos** de la encuesta ENAHO, basado en el análisis de logs reales de la base de datos de producción (`Envios_logxmlcargados_error` y `errores.txt`).  
> Para cada caso se detallan **dos tipos de soluciones**:
> 1. **Solución Temporal / Operativa Inmediata**: Procedimiento en caliente en la base de datos para destrabar el lote y recuperar la data.
> 2. **Solución Definitiva**: Modificaciones en código Java, arquitectura, transacciones y configuración de SQL Server para erradicar la causa raíz.

---

## 1. Mapa de Errores del Pipeline de ENAHOWEB

```
[Tablet Android]
       |
       v
+------------------------------------------------------------------------------------+
| FASE 1: RECEPCIÓN Y BACKUP (RestFileUpload)                                        |
| Posibles Fallos: NullPointerException en JSON, Timeouts HTTP, Error I/O FileServer |
+------------------------------------------------------------------------------------+
       |
       v
+------------------------------------------------------------------------------------+
| FASE 2: TRANSFERENCIA A STAGING (LogXmlTransferidoService.save)                    |
| Posibles Fallos: Deadlocks en Envios_logxmltransferidos, Server failed to resume...|
+------------------------------------------------------------------------------------+
       |
       v
+------------------------------------------------------------------------------------+
| FASE 3: CARGA A TABLAS ENAHO (AbstractDataXmlService.cargarDataXML_Tabla)          |
| Posibles Fallos: Deadlock en Campo_Hogar/Cap_XXX, Arithmetic Overflow, NullPointer |
+------------------------------------------------------------------------------------+
```

---

## 2. Catálogo de Errores Reales de Producción: Solución Temporal vs. Solución Definitiva

---

### CASO 1: Bloqueo Mutuo en SQL Server (`Deadlock Victim - Process ID was deadlocked`)

#### Síntoma Real en el Log
```text
Caused by: com.microsoft.sqlserver.jdbc.SQLServerException: Transaction (Process ID 60) 
was deadlocked on lock resources with another process and has been chosen as the deadlock victim. 
Rerun the transaction.
at com.model.service.LogXmlTransferidoService.updateFlagExisteDelRestoConMismoNombre(LogXmlTransferidoService.java:506)
o en:
at util.www.jdbc.JdbcUtil.existe(JdbcUtil.java:374)
at com.model.service.ViviendaService.actualizarActivo(ViviendaService.java:163)
at com.model.service.DataXmlCampoService.cargarDataXML(DataXmlCampoService.java:402)
```

#### Causa Raíz
1. **Concurrencia descontrolada**: Cada vez que una tablet envía un archivo a [`RestFileUpload.java`](file:///D:/enahoweb/src/java/com/webresources/controller/RestFileUpload.java#L158), se lanza un hilo asíncrono que ejecuta `CargaAutomaticaJob.ejecutar()`. Cuando 20 o 30 encuestadores transmiten simultáneamente, compiten contra el Quartz Scheduler ejecutando `UPDATE` masivos sobre la tabla `Envios_logxmltransferidos` y `Campo_Hogar` sin ordenamiento determinista de llaves.
2. **Escaneo de tabla por falta de índices**: El método `updateFlagExisteDelRestoConMismoNombre` ejecuta `UPDATE Envios_logxmltransferidos SET existe=0 WHERE nombrexmldata=?`. Sin un índice optimizado, SQL Server escala el bloqueo a nivel de página/tabla (*Page/Table Lock*), bloqueando a los demás hilos.

#### 🔧 Solución Temporal / Inmediata (En Base de Datos)
Desbloquear y reprogramar los envíos fallidos para que el Job los cargue en el siguiente ciclo:
```sql
-- 1. Ver qué envíos quedaron en estado pendiente por deadlock:
SELECT idArchivo, Nombre, Fecha, Usuario 
FROM ArchivoSubido 
WHERE estado = 0 AND Fecha >= DATEADD(HOUR, -2, GETDATE());

-- 2. Resetear el flag para reprocesamiento automático de los XMLs afectados:
UPDATE Envios_logxmltransferidos 
SET procesoCarga = 0, existe = 1 
WHERE procesoCarga = 0 AND existe = 1 
  AND fechasubidaxml >= DATEADD(HOUR, -2, GETDATE());
```

#### 🛡️ Solución Definitiva (Código y Base de Datos)

##### 1. Crear Índices Filtrados en SQL Server
Evita que las sentencias `UPDATE` y `SELECT` de la cola de carga bloqueen registros ajenos:
```sql
-- Índice para updateFlagExisteDelRestoConMismoNombre:
CREATE NONCLUSTERED INDEX IX_Envios_logxmltransferidos_nombre_existe
ON [dbo].[Envios_logxmltransferidos] ([nombrexmldata], [existe])
INCLUDE ([id_envio], [procesoCarga]);
GO

-- Índice para el polling de la carga automática:
CREATE NONCLUSTERED INDEX IX_Envios_logxmltransferidos_cola_carga
ON [dbo].[Envios_logxmltransferidos] ([tipoxml], [existe], [procesoCarga], [fechasubidaxml]);
GO
```

##### 2. Activar Snapshot Isolation en SQL Server (RCSI)
Permite que las lecturas no bloqueen escrituras y viceversa:
```sql
ALTER DATABASE enaho SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;
```

##### 3. Implementar Cola de Ejecución Serializada en `CargaAutomaticaJob.java`
En lugar de disparar hilos concurrentes infinitos desde `RestFileUpload`, usar un `AtomicBoolean` o un `ExecutorService` de un solo hilo trabajador para que las cargas se encolen secuencialmente:
```java
// En CargaAutomaticaJob.java
private static final AtomicBoolean ejecutando = new AtomicBoolean(false);

public static void ejecutarAsync() {
    if (ejecutando.compareAndSet(false, true)) {
        new Thread(() -> {
            try {
                ejecutar();
            } finally {
                ejecutando.set(false);
            }
        }).start();
    }
}
```

##### 4. Política de Reintento Automático ante Deadlock en Java
Envolver la ejecución JDBC en un helper que capture el código de error `1205` de SQL Server y reintente hasta 3 veces con espera exponencial:
```java
int intentos = 0;
while (intentos < 3) {
    try {
        // Ejecutar transacción
        break;
    } catch (SQLException ex) {
        if (ex.getErrorCode() == 1205) { // 1205 = SQL Server Deadlock Victim
            intentos++;
            Thread.sleep(200 * intentos);
        } else {
            throw ex;
        }
    }
}
```

---

### CASO 2: Fallo al Reanudar la Transacción (`The server failed to resume the transaction. Desc:XXXX`)

#### Síntoma Real en el Log
```text
Caused by: com.microsoft.sqlserver.jdbc.SQLServerException: The server failed to resume the transaction. Desc:400000034d.
at com.microsoft.sqlserver.jdbc.SQLServerPreparedStatement.executeUpdate(SQLServerPreparedStatement.java:328)
at com.model.service.LogXmlTransferidoService.updateFlagExisteDelRestoConMismoNombre(LogXmlTransferidoService.java:509)
at com.model.service.LogXmlTransferidoService.save(LogXmlTransferidoService.java:405)
```

#### Causa Raíz
Una instrucción previa dentro de la transacción sufrió un deadlock o error fatal en SQL Server, dejando la conexión en estado *Doomed Transaction* (transacción muerta). El código Java no capturó la excepción para ejecutar `con.rollback()`, e intentó ejecutar la siguiente línea SQL sobre la misma conexión ya abortada.

#### 🔧 Solución Temporal / Inmediata (En el Servidor)
1. No requiere reiniciar Tomcat. El pool DBCP descarta la conexión dañada tras cumplirse el timeout.
2. Si el archivo quedó atascado, resetear su estado en `ArchivoSubido`:
   ```sql
   UPDATE ArchivoSubido SET estado = 0 WHERE idArchivo = [ID_FALLIDO];
   ```

#### 🛡️ Solución Definitiva (En Código Java y Tomcat Pool)

##### 1. Manejo Estricto de Rollback en Bloques `finally` / `catch`
En [`LogXmlTransferidoService.java`](file:///D:/enahoweb/src/java/com/model/service/LogXmlTransferidoService.java) y [`AbstractDataXmlService.java`](file:///D:/enahoweb/src/java/com/model/service/AbstractDataXmlService.java), asegurar que **toda conexión con autocommit=false ejecute rollback en caso de cualquier excepción**:
```java
Connection con = null;
try {
    con = EnahoConexion.getConexion();
    con.setAutoCommit(false);
    
    // Operaciones SQL...
    
    con.commit();
} catch (Exception ex) {
    if (con != null) {
        try {
            con.rollback(); // Garantiza limpiar el estado de la transacción en SQL Server
        } catch (SQLException e) {
            // Log error
        }
    }
    throw ex;
} finally {
    if (con != null) con.close(); // Retorna conexión limpia al pool
}
```

##### 2. Configurar Validación de Conexiones en Tomcat (`context.xml`)
Evita que el pool reutilice conexiones cerradas o dañadas por SQL Server:
```xml
<Resource name="jdbc/enahoDB"
          testOnBorrow="true"
          validationQuery="SELECT 1"
          testWhileIdle="true"
          timeBetweenEvictionRunsMillis="30000" ... />
```

---

### CASO 3: Datos de Encuesta Cargados con Éxito pero Falla al Registrar el LOG

#### Síntoma Real en el Log
```text
java.lang.Exception: Si se cargó '/mnt/windows/ENAHO2026/backups/2026-015839-079.zip' en base de datos, pero hubo errores al registrar el LOG
Caused by: java.sql.SQLException: Error en 'UPDATE Envios_logxmltransferidos SET procesoCarga=1 WHERE id_envio=8133786'
Caused by: com.microsoft.sqlserver.jdbc.SQLServerException: Transaction (Process ID XX) was deadlocked...
```

#### Causa Raíz
La inserción de todos los capítulos (`CampoEna01_Cap_100`, `Cap_200`, `Cap_500`, etc.) se ejecutó y se confirmó con `commit`, pero la actualización posterior de `Envios_logxmltransferidos` (marcar `procesoCarga=1`) se ejecutó en una transacción separada que sufrió un bloqueo.

#### 🔧 Solución Temporal / Inmediata (En Base de Datos)
> [!CAUTION]
> **NO volver a transferir ni cargar el XML completo**, ya que los registros de los cuestionarios ya existen físicamente en la BD.

Ejecutar la regularización manual del log:
```sql
-- 1. Confirmar que la vivienda realmente existe en la BD:
SELECT * FROM Campo_Vivienda WHERE CONGLOME='015839' AND VIVIENDA='079';

-- 2. Marcar el envío como cargado sin reprocesar:
UPDATE Envios_logxmltransferidos 
SET procesoCarga = 1 
WHERE id_envio = 8133786;

-- 3. Registrar en la tabla histórica de logs exitosos:
INSERT INTO Envios_logxmlcargados (id_envio, fechasubida, estado)
VALUES (8133786, GETDATE(), 'CARGADO_REGULARIZADO_MANUAL');
```

#### 🛡️ Solución Definitiva (Unificación Transaccional en Java)
En [`AbstractDataXmlService.java`](file:///D:/enahoweb/src/java/com/model/service/AbstractDataXmlService.java#L415-L425), incluir la actualización del flag `procesoCarga = 1` **DENTRO de la misma transacción atómica de la carga de tablas**:
```java
// Dentro de cargarDataXML_unSoloArchivo():
con.setAutoCommit(false);

// 1. Carga de todos los capítulos
cargarDataXML(con, logger, logxmlcargado);

// 2. Actualización de log DENTRO de la misma transacción
logXmlTransferidoService.updateFlagProcesoCarga(con, logxmlcargado.getLogXmlTransferido().getId(), 1);
logXmlCargadoService.save(con, logxmlcargado);

// 3. Commit único y atómico
con.commit();
```

---

### CASO 4: Fallo al Cargar Registro Específico (`No se pudo cargar el registro 'Campo_Hogar' / 'CampoEna01_Cap_XXX'`)

#### Síntoma Real en el Log
```text
java.lang.Exception: No se pudo cargar el registro 'Campo_Hogar' where Anho='2026' and Conglome='016819' and Vivienda='080' and Hogar='1'.
o
java.lang.Exception: No se pudo cargar el registro 'CampoEna01_Cap_602' where Anho='2026' and Conglome='019262' and Vivienda='096' and Hogar='1' and P602n='9'.
```

#### Causa Raíz
1. **Fila bloqueada**: Otra consulta o proceso de consistencia mantenía un bloqueo exclusivo sobre la vivienda.
2. **Supervisión huérfana**: El supervisor transmitió datos de un hogar que el encuestador titular aún no ha subido a la base de datos (`fk_Campo_Hogar_Visita_Supervisor`).
3. **Tipo de dato / Columna faltante**: Algún valor no pudo convertirse a su tipo SQL correspondiente.

#### 🔧 Solución Temporal / Inmediata (En Base de Datos)
```sql
-- 1. Consultar el error específico en la tabla de trazabilidad:
SELECT id_log_cargado_error, id_envio, error 
FROM Envios_logxmlcargados_error 
WHERE id_envio = 8134033;

-- 2. Si el error fue por bloqueo o carga fuera de orden, rehabilitar el envío:
UPDATE Envios_logxmltransferidos 
SET procesoCarga = 0, existe = 1 
WHERE id_envio = 8134033;
```

#### 🛡️ Solución Definitiva (Manejo de Carga Diferida y Normalización de Datos)

##### 1. Desacoplamiento de Supervisión Huérfana
Si el XML es de supervisión y el hogar titular no existe, no lanzar excepción fatal; marcar el envío con un estado `PENDIENTE_HOGAR_TITULAR` para que el sistema lo intente cuando ingrese el hogar del encuestador.

##### 2. Normalización de Tipos en `OnSetValorEnaho.java`
Asegurar que los valores fuera de rango o decimales residuales se formateen automáticamente (ver Sección 1 de la [Guía de Mantenimiento](file:///D:/enahoweb/docs/GUIA_MANTENIMIENTO.md)).

---

### CASO 5: Errores `NullPointerException` en Subida y Trazabilidad

#### Síntoma en el Log
```text
java.lang.NullPointerException
at com.model.service.DataXmlCampoService.validacionArchivoXml(DataXmlCampoService.java:119)
o en:
at com.model.service.DataXmlCampoService$OnSetValorListener.onSetValor(...)
at com.webresources.controller.RestFileUpload.saveFile(...)
```

#### Causas Raíz Identificadas
1. Conversión de números (`Integer.parseInt(valor)`) cuando la tablet envía tags vacíos `<P314C/>` o `<P314C></P314C>`.
2. Conglomerado no cargado en el Marco Muestral (`conglomeradoService.findByCodigo(...) == null`).
3. Parámetro multipart `json` de incentivos no enviado por la app móvil.

#### 🔧 Solución Temporal / Inmediata
1. Si el fallo es por marco muestral: Cargar el archivo del marco en **Transferencia > Cargar Marco**.
2. Si el fallo es por un tag vacío en un XML urgente: Editar el XML temporalmente o subirlo por la opción **Transferencia de datos de campo sin control** con los checks administrativos activados.

#### 🛡️ Solución Definitiva (Código Defensivo Java)

##### 1. Reemplazar `Integer.parseInt` por Métodos Seguros contra Nulos
En [`DataXmlCampoService.java`](file:///D:/enahoweb/src/java/com/model/service/DataXmlCampoService.java):
```java
// Incorrecto (lanza NullPointerException / NumberFormatException):
return Integer.parseInt(valor) + "";

// Correcto y Defensivo:
if (StringUtil.esVacioONulo(valor)) {
    return null;
}
try {
    return String.valueOf(Integer.parseInt(valor.trim()));
} catch (NumberFormatException e) {
    return null;
}
```

##### 2. Validación Previa de Objetos del Marco Muestral
```java
Conglomerado c = conglomeradoService.findByCodigo(con, anho, codConglomerado);
if (c == null) {
    throw new Exception("El Conglomerado '" + codConglomerado + "' no existe en el Marco del año " + anho + ". Debe cargarse el Marco Muestral antes de procesar envíos de campo.");
}
```

##### 3. Validación de Parámetros Multipart en `RestFileUpload.java`
```java
if (json != null && !json.trim().isEmpty() && !json.equalsIgnoreCase("null")) {
    guardarIncentivos(con, json, anho);
}
```

---

## 3. Scripts SQL de Mantenimiento y Monitoreo Preventivo en Producción

### Script 1: Monitorear Bloqueos Activos en SQL Server en Tiempo Real
```sql
SELECT 
    r.session_id,
    r.status,
    r.blocking_session_id AS Bloqueado_Por_SessionID,
    r.wait_type,
    r.wait_time AS Tiempo_Espera_MS,
    r.cpu_time,
    r.total_elapsed_time,
    t.text AS Consulta_SQL_En_Ejecucion
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50;
```

### Script 2: Ver Envíos Atascados en la Última Hora
```sql
SELECT TOP 50 
    T.id_envio,
    T.nombrexmldata,
    T.fechasubidaxml,
    T.usuario,
    T.existe,
    T.procesoCarga,
    E.error
FROM Envios_logxmltransferidos T
LEFT JOIN Envios_logxmlcargados_error E ON T.id_envio = E.id_envio
WHERE T.fechasubidaxml >= DATEADD(HOUR, -2, GETDATE())
  AND T.procesoCarga = 0
ORDER BY T.id_envio DESC;
```

### Script 3: Regularizar Lotes Masivos Afectados por Bloqueos
```sql
-- Resetear XMLs que fallaron por deadlock o timeout para reprocesamiento automático
UPDATE Envios_logxmltransferidos 
SET procesoCarga = 0, existe = 1 
WHERE id_envio IN (
    SELECT DISTINCT id_envio 
    FROM Envios_logxmlcargados_error 
    WHERE fecha >= DATEADD(HOUR, -4, GETDATE())
      AND (error LIKE '%deadlock%' OR error LIKE '%timeout%' OR error LIKE '%resume the transaction%')
);
```

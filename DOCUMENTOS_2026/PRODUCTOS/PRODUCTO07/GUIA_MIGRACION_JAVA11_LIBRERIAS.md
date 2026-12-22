# Guía Técnica de Migración ENAHOWEB: Java 11, Tomcat 9 y Actualización Integral de Librerías

> **Sistema**: Integración y Recepción Web de la Encuesta Nacional de Hogares (ENAHOWEB)  
> **Ubicación Base**: `D:\enahoweb`  
> **Objetivo**: Modernización de la pila tecnológica desde Java 7 / Tomcat 6 hacia **Java 11 (LTS) / Apache Tomcat 9.0.x**, mitigando vulnerabilidades críticas de seguridad (CVEs) y manteniendo la compatibilidad binaria del espacio de nombres `javax.*`.  
> **Estrategia**: Implementación progresiva ordenada estrictamente de **MENOR IMPACTO a MAYOR IMPACTO** para garantizar estabilidad, trazabilidad y facilidad de rollback en cada fase.

---

## 1. Alcances y Estrategia de Modernización

El sistema **ENAHOWEB** entró en producción en el año 2016 bajo la plataforma **Java 7** y **Apache Tomcat 6**. Con el transcurso del tiempo, múltiples componentes y librerías de terceros han acumulado brechas de seguridad conocidas (vulnerabilidades críticas CVE como Log4Shell, XXE en parsers XML/Office, ejecución remota de código en deserializadores y DoS en subida de ficheros).

Dado que una migración directa de Java 7 a Java 21 resulta disruptiva debido al cambio drástico del espacio de nombres de Java EE (`javax.*`) a Jakarta EE (`jakarta.*`), la estrategia óptima consiste en **migrar a Java 11 sobre Apache Tomcat 9.0.x**:

```
+----------------------------------------------------------------------------------------------------+
|                                    ESTRATEGIA DE MIGRACIÓN ESCALONADA                              |
+----------------------------------------------------------------------------------------------------+
|  NIVEL 1: IMPACTO MÍNIMO / CERO EN CÓDIGO (Reemplazo Drop-in de JARs)                               |
|  - Commons FileUpload 1.3.1 -> 1.5+ | Dom4j 1.6.1 -> 2.1.4 | ASM 3.1 -> 9.6                       |
+----------------------------------------------------------------------------------------------------+
|  NIVEL 2: IMPACTO BAJO-MEDIO (Capa de Logging y Auditoría)                                         |
|  - Log4j 1.2.16 -> Log4j 2.17.1+ (vía Log4j 1.2 Bridge / SLF4J)                                    |
+----------------------------------------------------------------------------------------------------+
|  NIVEL 3: IMPACTO MEDIO (Refactorización de Utilidades y Serialización)                            |
|  - Apache POI 3.9 -> 5.2.5 (Excel XLS/XLSX) | Jackson 1.9.2 (Codehaus) -> 2.15+ (FasterXML)         |
+----------------------------------------------------------------------------------------------------+
|  NIVEL 4: IMPACTO ALTO (Framework REST y Descriptores de Despliegue)                               |
|  - Jersey 1.19.1 (com.sun.jersey) -> Jersey 2.35+ (org.glassfish.jersey) en web.xml y Endpoints    |
+----------------------------------------------------------------------------------------------------+
|  NIVEL 5: IMPACTO CRÍTICO / INFRAESTRUCTURA (Runtime, Compilador y Servidor)                       |
|  - Bytecode Java 11 (Target 11) | Apache Tomcat 9.0.x (javax.*) | Configuración JVM y JNDI          |
+----------------------------------------------------------------------------------------------------+
```

### ¿Por qué Java 11 y Tomcat 9?
1. **Conservación del Namespace `javax.*`**: Tomcat 9 implementa **Servlet 4.0 / JSP 2.3** manteniendo el paquete estándar `javax.servlet.*`. Migrar directamente a Tomcat 10+ requeriría reescribir todo el proyecto al nuevo namespace `jakarta.*`, lo cual incrementaría innecesariamente el riesgo.
2. **Java 11 LTS**: Proporciona soporte para Garbage Collector moderno (**G1GC**), eliminación de los cuellos de botella de **PermGen** (reemplazado por **Metaspace**) y compatibilidad total con librerías seguras de última generación.
3. **Refactorización Limpia**: Se eliminan librerías obsoletas sin utilizar parches temporales frágiles.

---

## 2. Matriz Consolidada de Componentes y Vulnerabilidades

| # | Componente / Librería | Versión Actual | Versión Objetivo Segura | Vulnerabilidades Mitigadas (CVEs) | Nivel de Impacto |
|---|---|---|---|---|---|
| **1** | **Commons FileUpload** | 1.3.1 | **1.5+** | CVE-2016-1000031 (RCE), CVE-2023-24998 (DoS) | **Nivel 1 (Mínimo)** |
| **2** | **Dom4j** | 1.6.1 | **2.1.4** | CVE-2018-1000632, CVE-2020-10683 (XXE Injection) | **Nivel 1 (Mínimo)** |
| **3** | **ObjectWeb ASM** | 3.1 | **9.6** | Incompatibilidad con Bytecode Java 11 (ClassFormatError) | **Nivel 1 (Mínimo)** |
| **4** | **Logging (Log4j)** | 1.2.16 | **Log4j 2.17.1+ / SLF4J** | CVE-2021-44228 (Log4Shell), CVE-2019-17571, CVE-2021-4104 | **Nivel 2 (Bajo-Medio)** |
| **5** | **Ofimática (Apache POI)** | 3.9 | **5.2.5** | CVE-2014-3529, CVE-2014-3574, CVE-2019-12415 (XXE / DoS) | **Nivel 3 (Medio)** |
| **6** | **JSON Parser (Jackson)** | 1.9.2 (Codehaus) | **2.15+ (FasterXML)** | Múltiples CVEs de deserialización polimórfica en Codehaus | **Nivel 3 (Medio)** |
| **7** | **Framework REST (Jersey)**| 1.19.1 (Sun) | **2.35+ (GlassFish)** | CVE-2021-28168, EOL de Jersey 1.x, inyección JAX-RS | **Nivel 4 (Alto)** |
| **8** | **Runtime y Servidor** | Java 7 / Tomcat 6 | **Java 11 / Tomcat 9.0.x** | EOL Java 7 / Tomcat 6, TLS 1.3, vulnerabilidades HTTP/AJP | **Nivel 5 (Crítico)** |

---

## 3. ¿Para Qué Sirve Cada Librería en ENAHOWEB? (Explicación Detallada)

Para entender el impacto de la migración, a continuación se describe **qué es cada librería en la industria**, **cuál es su función concreta dentro de los procesos de ENAHOWEB**, y **en qué clases o archivos fuente interviene**:

```mermaid
graph TD
    subgraph "1. Recepción y Servicios Web"
        REST[Jersey JAX-RS 2.x] -->|Recibe HTTP POST /webresources| R_UP[RestFileUpload.java]
        REST -->|Expone JSON /vue| VUE[Vue Controllers]
        JSON[Jackson 2.x / Gson] -->|Serializa y Deserializa JSON| DTO[DTOs y Entidades]
        UP[Commons FileUpload 1.5] -->|Procesa Multipart Form| SERV[FileUploadHandler / FileUploadService]
    end

    subgraph "2. Procesamiento y Persistencia"
        R_UP -->|Guarda ZIP / XML| FS[(File Server)]
        R_UP -->|Dispara Tarea Asíncrona| QTZ[Quartz Scheduler: CargaAutomaticaJob]
        QTZ -->|Lee XMLs y Parsea| DXML[DataXmlCampoService.java]
        DXML -->|Inserta / Actualiza| BD[(SQL Server: enaho)]
    end

    subgraph "3. Ofimática, Auditoría e Infraestructura"
        POI[Apache POI 5.x & Dom4j] -->|Genera Sábanas de Datos y Viáticos| XLS[Reportes Excel XLS / XLSX]
        ASM[ASM 9.x] -->|Escanea Bytecode en Arranque| START[Inicialización Jersey en Tomcat]
        LOG[Log4j 2 / SLF4J] -->|Trazabilidad y Errores| LOGF[(enahoweb.log / Consola)]
    end
```

---

### 3.1 Apache Commons FileUpload (`commons-fileupload-1.3.1.jar`)
* **¿Qué es?**: Componente de Apache Commons para la recepción y procesamiento de flujos HTTP `multipart/form-data` (subida de archivos binarios y formularios con adjuntos).
* **¿Para qué sirve en ENAHOWEB?**:
  * **Cargas Administrativas en la Web**: En [`FileUploadHandler.java`](file:///d:/enahoweb/src/java/com/context/servlet/FileUploadHandler.java) y [`FileUploadService.java`](file:///d:/enahoweb/src/java/com/model/service/FileUploadService.java), permite a los usuarios administradores subir archivos desde el navegador (cargas manuales de marco muestral, archivos de control y programaciones).
  * **Asignación de Conglomerados**: En [`ProgramacionConglomeradosController.java`](file:///d:/enahoweb/src/java/com/controller/ProgramacionConglomeradosController.java), procesa la subida de sábanas Excel con las asignaciones de conglomerados por ODEI y periodo.
  * **Gestión de Streams en Disco**: En [`FileUploadUtil.java`](file:///d:/enahoweb/src/java/util/file/apache_commons/FileUploadUtil.java) y `FileItemDecorator.java`, administra el almacenamiento temporal en disco y memoria de los flujos de subida sin saturar la RAM del servidor.
* **Vulnerabilidad**: `CVE-2023-24998` permite ataques de denegación de servicio (DoS) enviando miles de partes multipart en una sola petición. Se corrige subiendo a **1.5+**.

---

### 3.2 Dom4j (`dom4j-1.6.1.jar`)
* **¿Qué es?**: Biblioteca de alto rendimiento para el procesamiento, manipulación y consulta de documentos XML basada en árboles DOM y expresiones XPath.
* **¿Para qué sirve en ENAHOWEB?**:
  * **Soporte Interno de Apache POI**: Los archivos de Excel moderno (`.xlsx`) son en realidad paquetes ZIP con múltiples archivos XML internos (`sheet1.xml`, `workbook.xml`, `styles.xml`). Dom4j es el motor utilizado internamente para parsear y validar esos esquemas XML de ofimática.
  * **Manipulación de Metadatos XML**: Apoya el parseo y validación de estructuras XML de intercambio exportadas desde los cuestionarios de las encuestas.
* **Vulnerabilidad**: `CVE-2020-10683` (Inyección XXE / XML External Entity) que permite lectura de archivos del sistema operativo mediante XMLs maliciosos. Se corrige subiendo a **2.1.4**.

---

### 3.3 ObjectWeb ASM (`asm-3.1.jar`)
* **¿Qué es?**: Framework de manipulación y análisis de **bytecode Java** en archivos compilados `.class`.
* **¿Para qué sirve en ENAHOWEB?**:
  * **Descubrimiento Automático de Endpoints REST**: Cuando Tomcat arranca, Jersey escanea los paquetes Java (`com.webresources`, `com.vue`) e inspecciona el bytecode binario en busca de anotaciones JAX-RS (`@Path`, `@GET`, `@POST`, `@Consumes`, `@Produces`), permitiendo registrar automáticamente las rutas REST sin necesidad de declararlas una por una en el `web.xml`.
  * **¿Por qué es crítica su actualización?**: ASM 3.1 solo entiende bytecode hasta Java 7 (versión 51). Java 11 genera bytecode versión 55. Si se mantiene ASM 3.1, Tomcat 9 emitirá un error fatal al iniciar: `java.lang.IllegalArgumentException: Unknown Bytecode Version 55`. Se actualiza a **ASM 9.6**.

---

### 3.4 Logging: Log4j y SLF4J (`log4j-1.2.16.jar`, `slf4j-api-1.6.6.jar`)
* **¿Qué es?**: Sistema de registro de eventos y auditoría en tiempo de ejecución. Permite canalizar mensajes por severidad (`DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`) hacia archivos con rotación automática y consola.
* **¿Para qué sirve en ENAHOWEB?**:
  * **Trazabilidad de Envíos de Tablets**: En [`RestFileUpload.java`](file:///d:/enahoweb/src/java/com/webresources/controller/RestFileUpload.java), registra cada paquete `.zip` recibido desde las tablets (IP del encuestador, usuario, sede ODEI, fecha/hora y peso del archivo).
  * **Monitoreo del Procesamiento Batch**: En [`CargaAutomaticaJob.java`](file:///d:/enahoweb/src/java/com/context/job/CargaAutomaticaJob.java) y [`DataXmlCampoService.java`](file:///d:/enahoweb/src/java/com/model/service/DataXmlCampoService.java), registra los éxitos o fallas al momento de extraer los XML e insertar las respuestas de las viviendas y hogares en SQL Server.
  * **Auditoría de Errores JDBC**: Registra excepciones SQL, desconexiones del pool y bloqueos de tablas.
* **Vulnerabilidad**: Log4j 1.2.16 tiene múltiples CVEs (deserialización socket `CVE-2019-17571` y vulnerabilidades JMS). Se migra a **Log4j 2.17.1+** con el puente `log4j-1.2-api` para mitigar **Log4Shell (`CVE-2021-44228`)** manteniendo intacto el código Java existente.

---

### 3.5 Apache POI (`poi-3.9.jar`, `poi-ooxml-3.9.jar`, `xmlbeans-2.6.0.jar`)
* **¿Qué es?**: Conjunto de APIs de Apache para leer, escribir y dar formato a hojas de cálculo de Microsoft Excel (`.xls` HSSF y `.xlsx` XSSF).
* **¿Para qué sirve en ENAHOWEB?**:
  * **Consolidados Nacionales de Transferencia**: En [`ReporteTransferenciaController.java`](file:///d:/enahoweb/src/java/com/controller/ReporteTransferenciaController.java), genera reportes consolidados del avance de recolección de información a nivel nacional.
  * **Gestión de Viáticos y Programación**: En [`ProgramacionConglomeradosController.java`](file:///d:/enahoweb/src/java/com/controller/ProgramacionConglomeradosController.java), genera y descarga los libros Excel con los pagos por conglomerado, techos presupuestales y reembolsos de movilidad del personal de campo.
  * **Reportes de Inconsistencias**: En [`ConsistenciaController.java`](file:///d:/enahoweb/src/java/com/controller/ConsistenciaController.java), exporta las observaciones de validación para los supervisores del INEI.
  * **Motor de Formato y Celdas**: En [`POIUtil.java`](file:///d:/enahoweb/src/java/util/excel/poi/POIUtil.java) y [`ExcelXlsxEscritura.java`](file:///d:/enahoweb/src/java/rmdl/util/libs/poi/excel/poi3_9/ExcelXlsxEscritura.java), manipula tipos de datos de celda, estilos, fuentes, formatos numéricos y fórmulas.
* **Vulnerabilidad**: POI 3.9 tiene fallas de denegación de servicio y vulnerabilidades XXE al parsear libros XML maliciosos (`CVE-2014-3529`, `CVE-2019-12415`). Se actualiza a **POI 5.2.5**.

---

### 3.6 Jackson JSON Parser (`jackson-core-asl-1.9.2.jar`, `jackson-mapper-asl-1.9.2.jar`)
* **¿Qué es?**: Motor de serialización y deserialización de datos en formato JSON de alta velocidad. Convierte objetos Java (POJOs) en cadenas JSON y viceversa.
* **¿Para qué sirve en ENAHOWEB?**:
  * **Media Provider de Servicios Web**: Sirve como el puente automático de Jersey para que cuando un cliente HTTP solicite `application/json`, el servidor transforme automáticamente las entidades del modelo (`Usuario`, `Conglomerado`, `Mensaje`, `Personal`) en respuestas JSON estructuradas para el navegador o las tablets.
* **Vulnerabilidad**: Jackson 1.9.2 (`org.codehaus.jackson`) está obsoleto desde 2012 con vulnerabilidades críticas de deserialización polimórfica. Se actualiza al estándar moderno **Jackson 2.15+ (`com.fasterxml.jackson`)**.

---

### 3.7 Framework REST Jersey (`jersey-core`, `jersey-server`, `jersey-multipart`, `jsr311-api`)
* **¿Qué es?**: Implementación oficial de la especificación Java EE **JAX-RS (Java API for RESTful Web Services)**.
* **¿Para qué sirve en ENAHOWEB?**:
  * **Recepción Central de Encuestas de Campo (Tablet Android $\rightarrow$ Servidor)**: Es el núcleo de [`RestFileUpload.java`](file:///d:/enahoweb/src/java/com/webresources/controller/RestFileUpload.java). El endpoint `/webresources/files/uploadMultiple_v2` recibe mediante `@FormDataParam` los paquetes ZIP con los XML de cada vivienda encuestada en campo.
  * **Backend de la Interfaz Web Vue.js**: Expone todos los endpoints REST bajo `/vue/*` ([`ProgramacionConglomeradosVueController.java`](file:///d:/enahoweb/src/java/com/vue/controller/ProgramacionConglomeradosVueController.java), `ConglomeradoController.java`, etc.) que permiten consultar filtros, datos de personal y consistencias en tiempo real.
* **Vulnerabilidad**: Jersey 1.19.1 no tiene soporte para Java 11, carece de parches de seguridad para inyección de encabezados HTTP y no es compatible con los contenedores modernos de Servlets 4.0. Se actualiza a **Jersey 2.35+**.

---

### 3.8 Runtime Java 11 y Servidor Apache Tomcat 9
* **¿Qué es?**: La Máquina Virtual Java (JVM) y el Servidor Web / Contenedor de Servlets Java EE.
* **¿Para qué sirve en ENAHOWEB?**:
  * **Ejecución y Gestión de Recursos**: Aloja la aplicación `EnahoWeb.war`, administra los hilos de atención para peticiones simultáneas desde tablets en todo el país, gestiona el pool de conexiones a la base de datos SQL Server (`jdbc/enahoDB`), ejecuta los filtros de seguridad (XSS, Clickjacking) y administra la memoria con recolector **G1GC** y **Metaspace**.

---

### 3.9 Librerías Complementarias en el Directorio `lib/`
Para una visión completa de la arquitectura, estas son las librerías auxiliares presentes en el proyecto:
* **`quartz-2.2.1.jar`**: Motor de tareas programadas que ejecuta en segundo plano [`CargaAutomaticaJob.java`](file:///d:/enahoweb/src/java/com/context/job/CargaAutomaticaJob.java) para procesar los XML pendientes y subirlos a SQL Server sin bloquear la interfaz web.
* **`zip4j_1.3.2.jar`**: Utilizado para descomprimir los archivos `.zip` enviados por las tablets y extraer los archivos `.xml` en el File Server.
* **`gson-2.3.1.jar`**: Librería de Google para la manipulación directa de JSON utilizada ampliamente en los controladores y servicios de Vue.js (`JsonObject`, `Gson`).
* **`jdom2-2.0.6.jar`**: Utilizado en [`RecuperacionEnvioService.java`](file:///d:/enahoweb/src/java/com/model/service/RecuperacionEnvioService.java) para la reconstrucción de paquetes XML de envío.
* **`commons-codec-1.9.jar`**: Funciones de codificación/decodificación Base64 y algoritmos de hash (SHA, MD5) para firmas de archivos.
* **`commons-lang3-3.3.2.jar`**: Utilidades auxiliares de manipulación de cadenas, validaciones de nulos y reflexión.
* **`xssflt.jar`**: Filtro de seguridad que intercepta peticiones HTTP para desinfectar entradas maliciosas y prevenir ataques de Cross-Site Scripting (XSS).

---

## 4. Fase 0: Preparación del Entorno y Respaldo

Antes de iniciar cualquier modificación en el árbol de código:

### 4.1 Respaldo y Ramas de Git
```bash
# 1. Crear y cambiarse a la rama de migración
git checkout -b feature/migracion-java11-librerias

# 2. Respaldar la carpeta de librerías actual
cp -r D:\enahoweb\lib D:\enahoweb\lib_backup_java7
```

### 4.2 Requisitos de Software en el Servidor / Estación de Desarrollo
1. **JDK**: Eclipse Temurin OpenJDK 11.0.22+ o Amazon Corretto 11.
2. **Servidor Web**: Apache Tomcat 9.0.86+ (descarga versión zip/tar.gz de Tomcat 9 Core).
3. **IDE / Build Tool**: Apache NetBeans 12.6+ / 18+ o Ant 1.10.x.

---

## 5. Fase 1 / Nivel 1: Reemplazo Directo de JARs (Impacto Mínimo / Cero en Código)

Estas librerías mantienen 100% de retrocompatibilidad binaria y a nivel de API en sus métodos públicos. No requieren cambiar líneas de código de negocio.

```mermaid
graph LR
    subgraph "Nivel 1 - Drop-in JARs"
        A[commons-fileupload-1.3.1.jar] -->|Reemplazar| A1[commons-fileupload-1.5.jar]
        B[dom4j-1.6.1.jar] -->|Reemplazar| B1[dom4j-2.1.4.jar]
        C[asm-3.1.jar] -->|Reemplazar| C1[asm-9.6.jar]
    end
```

### 5.1 Apache Commons FileUpload (1.3.1 -> 1.5+)
- **Ubicación actual**: `D:\enahoweb\lib\commons-fileupload-1.3.1.jar`
- **Archivos del sistema que lo usan**: 
  - `src/java/com/context/servlet/FileUploadHandler.java`
  - `src/java/com/model/service/FileUploadService.java`
  - `src/java/com/controller/ProgramacionConglomeradosController.java`
  - `src/java/util/file/apache_commons/FileUploadUtil.java`
- **Procedimiento de Actualización**:
  1. Eliminar `lib/commons-fileupload-1.3.1.jar`.
  2. Copiar `commons-fileupload-1.5.jar` y `commons-io-2.11.0.jar` (o superior) en `lib/`.
  3. No se requiere ningún cambio de `import` ni de sintaxis ya que el paquete sigue siendo `org.apache.commons.fileupload.*`.

### 5.2 Dom4j (1.6.1 -> 2.1.4)
- **Ubicación actual**: `D:\enahoweb\lib\dom4j-1.6.1.jar`
- **Procedimiento de Actualización**:
  1. Eliminar `lib/dom4j-1.6.1.jar`.
  2. Copiar `dom4j-2.1.4.jar` y `jaxen-1.2.0.jar` (necesario si se evalúan expresiones XPath con Dom4j) en `lib/`.
  3. Mantiene el paquete `org.dom4j.*` y resuelve vulnerabilidades de inyección de entidades externas XML (XXE).

### 5.3 ObjectWeb ASM (3.1 -> 9.6)
- **Ubicación actual**: `D:\enahoweb\lib\jersey\asm-3.1.jar`
- **Procedimiento de Actualización**:
  1. Eliminar `lib/jersey/asm-3.1.jar`.
  2. Copiar `asm-9.6.jar`, `asm-commons-9.6.jar` y `asm-tree-9.6.jar` en `lib/`.

---

## 6. Fase 2 / Nivel 2: Modernización de Logging (Impacto Bajo-Medio)

### 6.1 Estrategia de Migración: Log4j 2 con Adaptador 1.2 (Zero-Code Breaking)
Para actualizar el motor a **Log4j 2.17.1+** (inmune a Log4Shell) sin tener que reescribir inmediatamente todas las clases que invocan `org.apache.log4j.Logger`, se utiliza el **puente oficial de compatibilidad `log4j-1.2-api`**:

```
+-------------------------------------------------------------+
| Código Legacy ENAHO (org.apache.log4j.Logger)               |
+-------------------------------------------------------------+
                              | (Llamadas de log)
                              v
+-------------------------------------------------------------+
| log4j-1.2-api-2.17.1.jar (Puente de compatibilidad)         |
+-------------------------------------------------------------+
                              | (Redirección interna)
                              v
+-------------------------------------------------------------+
| log4j-core-2.17.1.jar  /  log4j-api-2.17.1.jar (Motor Real) |
+-------------------------------------------------------------+
                              | (Salida configurada)
                              v
+-------------------------------------------------------------+
| Archivo de Registro: logs/enahoweb.log (Rotación diaria)   |
+-------------------------------------------------------------+
```

### 6.2 JARs a Reemplazar en `lib/`
- **Eliminar**:
  - `lib/log4j-1.2.16.jar`
  - `lib/slf4j-log4j12-1.6.6.jar`
- **Agregar**:
  - `lib/log4j-api-2.17.1.jar`
  - `lib/log4j-core-2.17.1.jar`
  - `lib/log4j-1.2-api-2.17.1.jar` *(permite que `org.apache.log4j.Logger` siga funcionando)*
  - `lib/log4j-slf4j-impl-2.17.1.jar`
  - `lib/slf4j-api-1.7.36.jar`

### 6.3 Archivo de Configuración `log4j2.xml`
Crear el archivo `log4j2.xml` dentro del directorio `src/java/`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
    <Properties>
        <Property name="LOG_PATTERN">%d{yyyy-MM-dd HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n</Property>
        <Property name="LOG_DIR">${sys:catalina.base}/logs</Property>
    </Properties>
    
    <Appenders>
        <!-- Consola de Tomcat (catalina.out) -->
        <Console name="ConsoleAppender" target="SYSTEM_OUT">
            <PatternLayout pattern="${LOG_PATTERN}"/>
        </Console>
        
        <!-- Archivo rotativo de EnahoWeb -->
        <RollingFile name="FileAppender" 
                     fileName="${LOG_DIR}/enahoweb.log"
                     filePattern="${LOG_DIR}/enahoweb-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="${LOG_PATTERN}"/>
            <Policies>
                <TimeBasedTriggeringPolicy interval="1" modulate="true"/>
                <SizeBasedTriggeringPolicy size="50MB"/>
            </Policies>
            <DefaultRolloverStrategy max="30"/>
        </RollingFile>
    </Appenders>
    
    <Loggers>
        <Logger name="com" level="INFO" additivity="false">
            <AppenderRef ref="ConsoleAppender"/>
            <AppenderRef ref="FileAppender"/>
        </Logger>
        <Logger name="rmdl" level="INFO" additivity="false">
            <AppenderRef ref="ConsoleAppender"/>
            <AppenderRef ref="FileAppender"/>
        </Logger>
        <Logger name="util" level="INFO" additivity="false">
            <AppenderRef ref="ConsoleAppender"/>
            <AppenderRef ref="FileAppender"/>
        </Logger>
        <Root level="WARN">
            <AppenderRef ref="ConsoleAppender"/>
            <AppenderRef ref="FileAppender"/>
        </Root>
    </Loggers>
</Configuration>
```

---

## 7. Fase 3 / Nivel 3: Ofimática y Serialización JSON (Impacto Medio)

### 7.1 Apache POI (3.9 -> 5.2.5)

#### 7.1.1 JARs a Reemplazar en `lib/`
- **Eliminar**:
  - `lib/poi-3.9-20121203.jar`
  - `lib/poi-ooxml-3.9.jar`
  - `lib/poi-ooxml-schemas-3.9.jar`
  - `lib/xmlbeans-2.6.0.jar`
- **Agregar**:
  - `lib/poi-5.2.5.jar`
  - `lib/poi-ooxml-5.2.5.jar`
  - `lib/poi-ooxml-full-5.2.5.jar` (o `poi-ooxml-lite-5.2.5.jar`)
  - `lib/xmlbeans-5.2.0.jar`
  - `lib/commons-compress-1.26.0.jar`
  - `lib/commons-collections4-4.4.jar`
  - `lib/SparseBitSet-1.3.jar`

#### 7.1.2 Cambios Requeridos en Código Java
En POI 5.x las constantes numéricas enteras como `Cell.CELL_TYPE_STRING` fueron eliminadas y reemplazadas por el `enum CellType`.

##### Archivo: `src/java/util/excel/poi/POIUtil.java`
```diff
 package util.excel.poi;
 
 import java.text.DateFormat;
 import java.text.SimpleDateFormat;
 import org.apache.poi.ss.usermodel.Cell;
+import org.apache.poi.ss.usermodel.CellType;
 import util.StringUtil;
 
 public class POIUtil {
     
     public static String getValorString(Cell celda, String valorDefault) {
         if(celda!=null) {
             try {                
-                celda.setCellType(Cell.CELL_TYPE_STRING);
+                celda.setCellType(CellType.STRING);
                 return celda.getStringCellValue();
             }
             catch(NullPointerException ex) {
                 
             }
         }
         return valorDefault;
     }
```

##### Archivo: `src/java/rmdl/util/libs/poi/excel/poi3_9/ExcelXlsxEscritura.java`
```java
@Override
protected Workbook crearWorkbook(InputStream streamExcelLectura) throws IOException {
    if (streamExcelLectura == null) {
        return new XSSFWorkbook();
    } else {
        return new XSSFWorkbook(streamExcelLectura);
    }
}

@Override
protected void cerrarWorkbook(Workbook libro) throws IOException {
    if (libro != null) {
        libro.close();
    }
}
```

---

### 7.2 Jackson JSON Parser (1.9.2 Codehaus -> 2.15+ FasterXML)

#### 7.2.1 JARs a Reemplazar en `lib/`
- **Eliminar**:
  - `lib/jersey/jackson-core-asl-1.9.2.jar`
  - `lib/jersey/jackson-mapper-asl-1.9.2.jar`
  - `lib/jersey/jackson-jaxrs-1.9.2.jar`
  - `lib/jersey/jackson-xc-1.9.2.jar`
- **Agregar**:
  - `lib/jackson-core-2.15.3.jar`
  - `lib/jackson-databind-2.15.3.jar`
  - `lib/jackson-annotations-2.15.3.jar`
  - `lib/jackson-jaxrs-json-provider-2.15.3.jar`
  - `lib/jackson-jaxrs-base-2.15.3.jar`
  - `lib/jackson-module-jaxb-annotations-2.15.3.jar`

#### 7.2.2 Cambios en Código Java
```diff
-import org.codehaus.jackson.map.ObjectMapper;
-import org.codehaus.jackson.JsonNode;
+import com.fasterxml.jackson.databind.ObjectMapper;
+import com.fasterxml.jackson.databind.JsonNode;
```

---

## 8. Fase 4 / Nivel 4: Framework REST Jersey (Impacto Alto)

La migración de **Jersey 1.19.1 (`com.sun.jersey`)** a **Jersey 2.35+ (`org.glassfish.jersey`)** es el cambio de mayor impacto a nivel de arquitectura web porque afecta tanto a la configuración de `web.xml` como a las anotaciones de recepción de archivos multipart en el controlador REST de recepción de datos de tablets (`RestFileUpload.java`).

```mermaid
graph TD
    subgraph "Jersey 1.19 (Legacy)"
        J1[com.sun.jersey.spi.container.servlet.ServletContainer]
        J2[com.sun.jersey.multipart.FormDataParam]
        J3[com.sun.jersey.config.property.packages]
    end

    subgraph "Jersey 2.35 (Target Seguro - javax.*)"
        K1[org.glassfish.jersey.servlet.ServletContainer]
        K2[org.glassfish.jersey.media.multipart.FormDataParam]
        K3[jersey.config.server.provider.packages]
        K4[org.glassfish.jersey.media.multipart.MultiPartFeature]
    end

    J1 -->|Migrar a| K1
    J2 -->|Migrar a| K2
    J3 -->|Migrar a| K3
    K1 -.-> K4
```

### 8.1 JARs a Reemplazar en `lib/jersey/`
- **Eliminar (Jersey 1.x)**:
  - `jersey-core-1.19.1.jar`
  - `jersey-server-1.19.1.jar`
  - `jersey-servlet-1.19.1.jar`
  - `jersey-client-1.19.1.jar`
  - `jersey-json-1.19.1.jar`
  - `jersey-multipart-1.19.1.jar`
  - `jersey-apache-client-1.19.1.jar`
  - `jersey-atom-abdera-1.19.1.jar`
  - `jersey-guice-1.19.1.jar`
  - `jersey-simple-server-1.19.1.jar`
  - `jersey-spring-1.19.1.jar`
  - `jsr311-api-1.1.1.jar` *(reemplazado por JAX-RS 2.1)*
  - `mimepull-1.6.jar`
- **Agregar (Jersey 2.35+ compatible con Tomcat 9 / javax.*)**:
  - `jersey-container-servlet-2.35.jar`
  - `jersey-container-servlet-core-2.35.jar`
  - `jersey-server-2.35.jar`
  - `jersey-client-2.35.jar`
  - `jersey-common-2.35.jar`
  - `jersey-hk2-2.35.jar`
  - `jersey-media-multipart-2.35.jar`
  - `jersey-media-json-jackson-2.35.jar`
  - `javax.ws.rs-api-2.1.1.jar`
  - `hk2-api-2.6.1.jar`
  - `hk2-locator-2.6.1.jar`
  - `hk2-utils-2.6.1.jar`
  - `aopalliance-repackaged-2.6.1.jar`
  - `javassist-3.29.0-GA.jar`
  - `mimepull-1.9.15.jar`

---

### 8.2 Modificación de Descriptores de Despliegue (`web/WEB-INF/web.xml`)

#### Archivo: `web/WEB-INF/web.xml`
```diff
     <!--Servlet Jersey 1: Para webServices -->
     <servlet>
         <servlet-name>ServletContainer1</servlet-name>
-        <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
+        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
         <init-param>
-            <param-name>com.sun.jersey.config.property.packages</param-name>
+            <param-name>jersey.config.server.provider.packages</param-name>
             <param-value>com.webresources</param-value>
         </init-param>
+        <init-param>
+            <param-name>jersey.config.server.provider.classnames</param-name>
+            <param-value>org.glassfish.jersey.media.multipart.MultiPartFeature</param-value>
+        </init-param>
     </servlet>
     <servlet-mapping>
         <servlet-name>ServletContainer1</servlet-name>
         <url-pattern>/webresources/*</url-pattern>
     </servlet-mapping>
 
     <!--Servlet Jersey 2: Para solicitudes vue locales -->
     <servlet>
         <servlet-name>ServletContainer2</servlet-name>
-        <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
+        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
         <init-param>
-            <param-name>com.sun.jersey.config.property.packages</param-name>
+            <param-name>jersey.config.server.provider.packages</param-name>
             <param-value>com.vue</param-value>
         </init-param>
     </servlet>
     <servlet-mapping>
         <servlet-name>ServletContainer2</servlet-name>
         <url-pattern>/vue/*</url-pattern>
     </servlet-mapping>
```

---

### 8.3 Refactorización de Endpoints Multipart y REST

#### Archivo: `src/java/com/webresources/controller/RestFileUpload.java`
```diff
 package com.webresources.controller;
 
-import com.sun.jersey.core.header.FormDataContentDisposition;
-import com.sun.jersey.multipart.BodyPartEntity;
-import com.sun.jersey.multipart.FormDataBodyPart;
-import com.sun.jersey.multipart.FormDataParam;
+import org.glassfish.jersey.media.multipart.FormDataContentDisposition;
+import org.glassfish.jersey.media.multipart.FormDataBodyPart;
+import org.glassfish.jersey.media.multipart.FormDataParam;
```

#### Archivo: `src/java/com/webresources/servlet/ApplicationConfig.java`
```java
package com.webresources.servlet;

import java.util.Set;
import javax.ws.rs.core.Application;
import org.glassfish.jersey.media.multipart.MultiPartFeature;

@javax.ws.rs.ApplicationPath("webresources")
public class ApplicationConfig extends Application {

    @Override
    public Set<Class<?>> getClasses() {
        Set<Class<?>> resources = new java.util.HashSet<Class<?>>();
        resources.add(MultiPartFeature.class);
        addRestResourceClasses(resources);
        return resources;
    }

    private void addRestResourceClasses(Set<Class<?>> resources) {
        resources.add(com.vue.controller.ConglomeradoController.class);
        resources.add(com.vue.controller.ConsistenciaController.class);
        resources.add(com.vue.controller.MonitoreoController.class);
        resources.add(com.vue.controller.ProgramacionConglomeradosVueController.class);
        resources.add(com.vue.controller.UsuarioVueController.class);
        resources.add(com.webresources.controller.RestFileUpload.class);
    }
}
```

---

## 9. Fase 5 / Nivel 5: Runtime, Plataforma y Servidor Tomcat 9 (Impacto Crítico)

### 9.1 Soporte para Módulos Removidos en Java 11 (JAXB y Activación)
En Java 11 se eliminaron los paquetes `javax.xml.bind` (JAXB) y `javax.activation` del JDK base. Para mantener compatibilidad:
- `lib/jakarta.xml.bind-api-2.3.3.jar` (mantiene el namespace `javax.xml.bind.*`)
- `lib/jaxb-runtime-2.3.3.jar`
- `lib/javax.activation-api-1.2.0.jar`

---

### 9.2 Actualización de `nbproject/project.properties`
```properties
javac.source=11
javac.target=11
j2ee.platform=1.8
j2ee.server.type=Tomcat

file.reference.commons-fileupload-1.5.jar=lib/commons-fileupload-1.5.jar
file.reference.dom4j-2.1.4.jar=lib/dom4j-2.1.4.jar
file.reference.poi-5.2.5.jar=lib/poi-5.2.5.jar
file.reference.poi-ooxml-5.2.5.jar=lib/poi-ooxml-5.2.5.jar
file.reference.poi-ooxml-full-5.2.5.jar=lib/poi-ooxml-full-5.2.5.jar
file.reference.xmlbeans-5.2.0.jar=lib/xmlbeans-5.2.0.jar
file.reference.log4j-api-2.17.1.jar=lib/log4j-api-2.17.1.jar
file.reference.log4j-core-2.17.1.jar=lib/log4j-core-2.17.1.jar
file.reference.log4j-1.2-api-2.17.1.jar=lib/log4j-1.2-api-2.17.1.jar
file.reference.jersey-container-servlet-2.35.jar=lib/jersey/jersey-container-servlet-2.35.jar
file.reference.jersey-server-2.35.jar=lib/jersey/jersey-server-2.35.jar
file.reference.jersey-media-multipart-2.35.jar=lib/jersey/jersey-media-multipart-2.35.jar
file.reference.javax.ws.rs-api-2.1.1.jar=lib/jersey/javax.ws.rs-api-2.1.1.jar
```

---

### 9.3 Configuración de Apache Tomcat 9.0.x para Producción

#### Parámetros JVM en `bin/setenv.sh` (Linux):
```bash
#!/bin/sh
export JAVA_HOME=/usr/lib/jvm/temurin-11-jdk-amd64
export CATALINA_PID=$CATALINA_BASE/temp/tomcat.pid

export CATALINA_OPTS="$CATALINA_OPTS -Xms2048m -Xmx4096m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
export CATALINA_OPTS="$CATALINA_OPTS -Dfile.encoding=UTF-8"
export CATALINA_OPTS="$CATALINA_OPTS -Duser.timezone=America/Lima"
export CATALINA_OPTS="$CATALINA_OPTS -Djava.awt.headless=true"
```

#### Parámetros JVM en `bin/setenv.bat` (Windows):
```cmd
@echo off
set "JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-11.0.22.7-hotspot"
set "CATALINA_OPTS=%CATALINA_OPTS% -Xms2048m -Xmx4096m"
set "CATALINA_OPTS=%CATALINA_OPTS% -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m"
set "CATALINA_OPTS=%CATALINA_OPTS% -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
set "CATALINA_OPTS=%CATALINA_OPTS% -Dfile.encoding=UTF-8"
set "CATALINA_OPTS=%CATALINA_OPTS% -Duser.timezone=America/Lima"
set "CATALINA_OPTS=%CATALINA_OPTS% -Djava.awt.headless=true"
```

---

## 10. Inventario Completo de JARs: Antes vs Después

| Categoría | JAR Actual (Java 7 / Obsoleto) | JAR Nuevo (Java 11 / Seguro) | Directorio Destino |
|---|---|---|---|
| **Carga de Archivos** | `commons-fileupload-1.3.1.jar` | `commons-fileupload-1.5.jar` | `D:\enahoweb\lib\` |
| **Carga de Archivos** | `commons-io-2.2.jar` | `commons-io-2.11.0.jar` | `D:\enahoweb\lib\` |
| **XML Parser** | `dom4j-1.6.1.jar` | `dom4j-2.1.4.jar` | `D:\enahoweb\lib\` |
| **Bytecode Parser** | `asm-3.1.jar` | `asm-9.6.jar` | `D:\enahoweb\lib\` |
| **Logging** | `log4j-1.2.16.jar` | `log4j-core-2.17.1.jar` | `D:\enahoweb\lib\` |
| **Logging** | `slf4j-log4j12-1.6.6.jar` | `log4j-api-2.17.1.jar` | `D:\enahoweb\lib\` |
| **Logging** | *(Nuevo)* | `log4j-1.2-api-2.17.1.jar` | `D:\enahoweb\lib\` |
| **Logging** | `slf4j-api-1.6.6.jar` | `slf4j-api-1.7.36.jar` | `D:\enahoweb\lib\` |
| **Ofimática** | `poi-3.9-20121203.jar` | `poi-5.2.5.jar` | `D:\enahoweb\lib\` |
| **Ofimática** | `poi-ooxml-3.9.jar` | `poi-ooxml-5.2.5.jar` | `D:\enahoweb\lib\` |
| **Ofimática** | `poi-ooxml-schemas-3.9.jar` | `poi-ooxml-full-5.2.5.jar` | `D:\enahoweb\lib\` |
| **Ofimática** | `xmlbeans-2.6.0.jar` | `xmlbeans-5.2.0.jar` | `D:\enahoweb\lib\` |
| **Ofimática** | *(Nuevo)* | `commons-compress-1.26.0.jar` | `D:\enahoweb\lib\` |
| **JSON Parser** | `jackson-core-asl-1.9.2.jar` | `jackson-core-2.15.3.jar` | `D:\enahoweb\lib\jersey\` |
| **JSON Parser** | `jackson-mapper-asl-1.9.2.jar`| `jackson-databind-2.15.3.jar` | `D:\enahoweb\lib\jersey\` |
| **JSON Parser** | `jackson-jaxrs-1.9.2.jar` | `jackson-jaxrs-json-provider-2.15.3.jar`| `D:\enahoweb\lib\jersey\` |
| **JSON Parser** | `jackson-xc-1.9.2.jar` | `jackson-module-jaxb-annotations-2.15.3.jar`| `D:\enahoweb\lib\jersey\` |
| **Framework REST** | `jersey-core-1.19.1.jar` | `jersey-common-2.35.jar` | `D:\enahoweb\lib\jersey\` |
| **Framework REST** | `jersey-server-1.19.1.jar` | `jersey-server-2.35.jar` | `D:\enahoweb\lib\jersey\` |
| **Framework REST** | `jersey-servlet-1.19.1.jar` | `jersey-container-servlet-2.35.jar` | `D:\enahoweb\lib\jersey\` |
| **Framework REST** | `jersey-multipart-1.19.1.jar`| `jersey-media-multipart-2.35.jar`| `D:\enahoweb\lib\jersey\` |
| **Framework REST** | `jsr311-api-1.1.1.jar` | `javax.ws.rs-api-2.1.1.jar` | `D:\enahoweb\lib\jersey\` |
| **Framework REST** | `mimepull-1.6.jar` | `mimepull-1.9.15.jar` | `D:\enahoweb\lib\jersey\` |
| **Framework REST** | *(Nuevo - HK2 DI)* | `jersey-hk2-2.35.jar` | `D:\enahoweb\lib\jersey\` |
| **Java 11 JAXB** | *(Integrado en Java 7)* | `jakarta.xml.bind-api-2.3.3.jar` | `D:\enahoweb\lib\` |
| **Java 11 JAXB** | *(Integrado en Java 7)* | `jaxb-runtime-2.3.3.jar` | `D:\enahoweb\lib\` |

---

## 11. Plan de Pruebas y Validación Post-Migración

```mermaid
graph TD
    T1[1. Compilación Limpia Ant] --> T2[2. Despliegue en Tomcat 9 / Java 11]
    T2 --> T3[3. Prueba de Autenticación y Filtros]
    T3 --> T4[4. Prueba REST Multipart - Subida Tablet]
    T4 --> T5[5. Prueba de Exportación Excel POI 5.x]
    T5 --> T6[6. Prueba de Endpoints Vue.js]
    T6 --> T7[7. Verificación de Logs y Quartz Scheduler]
```

### Checklist de Pruebas

| # | Módulo / Función | Procedimiento de Prueba | Criterio de Aceptación |
|---|---|---|---|
| **CP-01** | **Compilación NetBeans/Ant** | Ejecutar `ant clean dist` desde la terminal o NetBeans con JDK 11. | Generación de `dist/EnahoWeb.war` sin advertencias de bytecode ni errores de imports. |
| **CP-02** | **Despliegue en Tomcat 9** | Desplegar el archivo `.war` en Tomcat 9.0.x y verificar `catalina.out`. | Inicio exitoso (`Deployment of web application archive has finished in ... ms`), sin excepciones `ClassNotFoundException` ni `NoSuchMethodError`. |
| **CP-03** | **Recepción REST Multipart** | Enviar paquete ZIP mediante Postman o Tablet a `/webresources/files/uploadMultiple_v2`. | Retorno HTTP `200 OK` con JSON `{ "tag": "UPLOAD_SUCCESS", ... }`, registro en tabla `ArchivoSubido` y guardado del archivo en el File Server. |
| **CP-04** | **Exportación Excel (POI 5.x)**| Generar reporte de transferencias y programación desde `/excel` o `/dispatcher`. | Descarga correcta de archivos `.xlsx` y `.xls`, sin corrupción de celdas ni errores de estilo. |
| **CP-05** | **Servicios Vue.js** | Acceder a la interfaz de programación de conglomerados y ejecutar filtros de búsqueda. | Endpoints `/vue/programacion_conglomerados/*` responden con JSON válido y tiempos de respuesta normales. |
| **CP-06** | **Motor Asíncrono Quartz** | Verificar la ejecución de `CargaAutomaticaJob` en segundo plano. | Procesamiento correcto de XMLs, inserción en tablas de base de datos relacional y actualización de estados. |
| **CP-07** | **Rotación de Logs (Log4j2)**| Provocar un error controlado y revisar el directorio `logs/`. | Creación y escritura correcta en `enahoweb.log` con formato estructurado de fecha y nivel de log. |

---

## 12. Plan de Contingencia y Rollback Inmediato

1. **Reversión de WAR**:
   - Detener el servicio Apache Tomcat 9: `systemctl stop tomcat` o `shutdown.bat`.
   - Restaurar el archivo `.war` anterior generado con Java 7 en `webapps/`.
2. **Reversión del Servidor**:
   - Si se requiere volver a Tomcat 6/Java 7 de forma urgente, redirigir el puerto en el reverse proxy (Nginx / Apache HTTPD) hacia la instancia anterior de Tomcat 6.
3. **Reversión en el Repositorio**:
   - `git checkout master` o `git checkout main`.
   - Restaurar la carpeta `lib/` desde `lib_backup_java7`.

---

## 13. Conclusiones y Recomendaciones

1. **Proceder Fase por Fase**: No intentar cambiar Jersey, POI y Java 11 simultáneamente en un solo paso. Validar la compilación tras completar cada uno de los 5 niveles de impacto.
2. **Monitoreo de Metaspace**: En las primeras 48 horas de despliegue en producción con Java 11, monitorear el uso de memoria Metaspace con `jconsole` o `jcmd <PID> VM.metaspace` para afinar el parámetro `-XX:MaxMetaspaceSize`.
3. **Próxima Etapa Futura**: Con esta migración completada a Java 11 y Tomcat 9, el sistema queda técnicamente preparado para un salto posterior a **Java 17/21 (LTS)** y **Tomcat 10.1+ (Jakarta EE)** minimizando cualquier fricción futura.

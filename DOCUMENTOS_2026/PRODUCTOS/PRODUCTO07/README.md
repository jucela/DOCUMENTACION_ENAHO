# Documentación Técnica del Sistema Integrado ENAHOWEB

> **Sistema**: Integración y Recepción Web de la Encuesta Nacional de Hogares (ENAHO)  
> **Ubicación**: `D:\enahoweb`  
> **Tecnología**: Java EE (Servlets, JSP, Jersey JAX-RS REST, Quartz Scheduler, JDBC Dinámico)  
> **Base de Datos**: Microsoft SQL Server (`jdbc/enahoDB`)  
> **Servidor Web**: Apache Tomcat 7.x / 8.x / 9.x (Linux / Windows)  
> **File Server**: Almacenamiento en red CIFS/NFS (`/mnt/windows` en Linux o `\\192.168.10.150\InfoEnahoXML`)

---

## 1. Visión General del Sistema

El sistema **ENAHOWEB** es el componente central de integración y consolidación de datos de la **Encuesta Nacional de Hogares (ENAHO)**. Su propósito fundamental es:

1. **Recepción de Datos de Campo desde Tablets Android**: Recibir mediante servicios web REST y formularios multipart los paquetes comprimidos (`.zip` con archivos `.xml`) que contienen la información recolectada por los encuestadores en campo para cada vivienda y hogar encuestado.
2. **Recepción del Marco Muestral (Marco)**: Recibir los archivos XML del marco muestral mensual y anual por ODEI y mes (`Campo_Conglomerado`, `Campo_Vivienda_Marco`, `PERSONA_PANEL`, etc.).
3. **Almacenamiento en File Server**: Preservar los archivos originales en su formato comprimido y en XML en rutas estructuradas por año y tipo de envío en un servidor de archivos dedicado.
4. **Staging y Trazabilidad**: Registrar cada envío en tablas de auditoría (`ArchivoSubido`, `Envios_logxmltransferidos`, `Envios_hogarxmltransferidos`, `Envios_viviendaxmltransferidos`).
5. **Carga Automática a Base de Datos Relacional**: Ejecutar un motor de procesamiento en segundo plano (vía Quartz Scheduler `CargaAutomaticaJob` y disparos asíncronos) que lee, valida, transforma e inserta/actualiza los datos de los cuestionarios directamente en las tablas relacionales de la BD SQL Server (`Campo_Vivienda`, `Campo_Hogar`, `CampoEna01_Cap_*`, `CampoEna01A_Cap_*`, `CampoEna01B_*`, `CampoEna02_Cap_*`, `CampoEna04_Cap_*`, etc.).
6. **Módulos de Gestión y Consistencia**: Proporcionar funcionalidades de monitoreo de transferencias, recuperación de envíos, consistencias en línea, seguimiento de rutas GPS, gestión de incentivos y exportación de diccionarios SPSS.

```
+------------------+         HTTP POST (Zip/XML)        +-----------------------------------+
|  Tablet Android  | ---------------------------------> | ENAHOWEB (Apache Tomcat / Jersey) |
|  (Captura ENAHO) |                                    +-----------------------------------+
+------------------+                                              /          \
                                       Guarda Backup ZIP         /            \  Inserta Log y Metadatos
                                                                v              v
                                                    +---------------+    +------------------------+
                                                    |  File Server  |    |  BD SQL Server (enaho) |
                                                    | (InfoEnahoXML)|    | (Control y Auditoría)  |
                                                    +---------------+    +------------------------+
                                                                ^              ^
                                       Lee XML / Extrae         |              |  Inserta/Actualiza Datos
                                                                \              /  de Cuestionarios
                                                                 \            /
                                                              +--------------------+
                                                              | CargaAutomaticaJob |
                                                              |  (Motor Quartz)    |
                                                              +--------------------+
```

---

## 2. Arquitectura de Software y Tecnologías

El sistema está construido siguiendo el patrón **MVC (Modelo - Vista - Controlador)** adaptado para aplicaciones empresariales Java EE con procesamiento batch asíncrono e introspección de metadatos SQL:

```mermaid
graph TD
    subgraph "Capa de Presentación y API"
        A[Tablet Android] -->|POST /webresources/files/uploadMultiple_v2| B(RestFileUpload)
        C[Navegador Web Admin] -->|GET/POST /dispatcher| D(DataXmlCampoController / DataXmlMarcoController)
    end

    subgraph "Capa de Servicios y Negocio"
        B --> E[FileUploadService]
        B --> F[CargaAutomaticaJob]
        D --> G[DataXmlCampoService]
        D --> H[DataXmlMarcoService]
        F --> G
        G --> I[AbstractDataXmlService]
        H --> I
        I --> J[LogXmlTransferidoService]
        I --> K[LogXmlCargadoService]
    end

    subgraph "Capa de Metadatos e Introspección"
        I --> L[TablaSql]
        I --> M[JdbcUtil]
        L --> N[MetadataXmlEnaho Enums]
    end

    subgraph "Capa de Persistencia y Almacenamiento"
        E --> O[(File Server /mnt/windows)]
        J --> P[(BD SQL Server - Control)]
        L --> Q[(BD SQL Server - Encuestas)]
    end
```

### Componentes Principales

| Componente | Paquete / Ruta | Descripción |
| :--- | :--- | :--- |
| **`RestFileUpload`** | [`com.webresources.controller`](file:///D:/enahoweb/src/java/com/webresources/controller/RestFileUpload.java) | Endpoint RESTful JAX-RS para la recepción de envíos móviles desde tablets. |
| **`DataXmlCampoController`** | [`com.controller`](file:///D:/enahoweb/src/java/com/controller/DataXmlCampoController.java) | Controlador web para la subida manual de datos de campo, monitoreo y comparación de recuperaciones. |
| **`DataXmlMarcoController`** | [`com.controller`](file:///D:/enahoweb/src/java/com/controller/DataXmlMarcoController.java) | Controlador web para la subida y mantenimiento del Marco Muestral de viviendas y conglomerados. |
| **`AbstractDataXmlController`** | [`com.controller`](file:///D:/enahoweb/src/java/com/controller/AbstractDataXmlController.java) | Controlador base abstracto que coordina el Proceso 1 (transferencia) y Proceso 2 (carga). |
| **`CargaAutomaticaJob`** | [`com.context.job`](file:///D:/enahoweb/src/java/com/context/job/CargaAutomaticaJob.java) | Tarea programada Quartz que ejecuta `DataXmlCampoService.cargasAutomaticas()` periódicamente. |
| **`DataXmlCampoService`** | [`com.model.service`](file:///D:/enahoweb/src/java/com/model/service/DataXmlCampoService.java) | Motor de validación, limpieza y definición de tablas a cargar para la data de campo. |
| **`DataXmlMarcoService`** | [`com.model.service`](file:///D:/enahoweb/src/java/com/model/service/DataXmlMarcoService.java) | Servicio para desactivar marco previo y cargar tablas del marco muestral. |
| **`AbstractDataXmlService`** | [`com.model.service`](file:///D:/enahoweb/src/java/com/model/service/AbstractDataXmlService.java) | Motor genérico de carga XML que genera dinámicamente sentencias SQL `INSERT`/`UPDATE`. |
| **`TablaSql` & `JdbcUtil`** | [`util.www.sql.domain`](file:///D:/enahoweb/src/java/util/www/sql/domain/TablaSql.java) / [`util.www.jdbc`](file:///D:/enahoweb/src/java/util/www/jdbc/JdbcUtil.java) | Introspección dinámica de metadatos SQL Server (columnas, tipos de datos y Primary Keys). |
| **`EnahoConexion`** | [`com.context.conexion`](file:///D:/enahoweb/src/java/com/context/conexion/EnahoConexion.java) | Factoría de conexiones JDBC mediante JNDI DataSource (`jdbc/enahoDB`). |
| **`Configuracion` & `AppContext`** | [`com.context`](file:///D:/enahoweb/src/java/com/context/Configuracion.java) | Singleton de contexto de la aplicación, configuración de rutas de fileserver y año activo. |

---

## 3. Flujo Detallado de Subida y Carga de Datos

El ciclo de vida de un archivo que proviene desde una tablet Android comprende 3 fases:

![Diagrama de Flujo de Subida](diagrams/flujo_subida_tablet.puml)

### Fase 1: Recepción y Almacenamiento Inicial (REST Web Service)
1. La tablet Android realiza un `HTTP POST` multipart al endpoint `/webresources/files/uploadMultiple_v2` enviando:
   - Archivo `.zip` (que contiene el archivo `.xml` con la data de la vivienda/hogar).
   - Parámetros: `usuario`, `conexion`, `modo` (0=Móvil, 1=Web), `base` (0=Campo, 1=Reentrevista, 2=Supervisión), `pin`, `json` (datos complementarios como incentivos).
2. [`RestFileUpload.java`](file:///D:/enahoweb/src/java/com/webresources/controller/RestFileUpload.java) ejecuta [`FileUploadService.grabarArchivo()`](file:///D:/enahoweb/src/java/com/model/service/FileUploadService.java):
   - Inserta un registro en la tabla `ArchivoSubido` con `estado = 0` (SUBIDO).
   - Guarda el archivo físico `.zip` en la ruta del File Server:
     `/mnt/windows/ENAHO{ANHO}/backups/{tipo}/{idArchivo}-{nombreOriginal}.zip`
3. Si el JSON incluye datos de incentivos, se insertan en `campo.INCENTIVO`.
4. El servicio web responde inmediatamente a la tablet con un JSON exitoso (`{"result": "100", "status": true}`) para no mantener bloqueado el dispositivo móvil.
5. Inmediatamente después, [`RestFileUpload.java`](file:///D:/enahoweb/src/java/com/webresources/controller/RestFileUpload.java) lanza un hilo en segundo plano (`Thread`) para ejecutar [`CargaAutomaticaJob.ejecutar()`](file:///D:/enahoweb/src/java/com/context/job/CargaAutomaticaJob.java).

### Fase 2: Transferencia a Staging (`cargarDataFilesTransferencia`)
1. El proceso automático consulta los registros pendientes en la base de datos:
   ```sql
   SELECT idArchivo, Nombre, Fecha, Usuario, modo, reentrevista 
   FROM ArchivoSubido 
   WHERE estado = 0
   ```
2. Para cada archivo pendiente, [`LogXmlTransferidoService.save()`](file:///D:/enahoweb/src/java/com/model/service/LogXmlTransferidoService.java):
   - Descomprime el archivo `.zip` en memoria.
   - Parsea el contenido XML y valida el tag raíz `<ENAHO{ANHO}>`.
   - Inserta el registro en la tabla `Envios_logxmltransferidos`:
     - Almacena el documento XML completo en la columna `xml_data` (tipo de dato `XML` de SQL Server).
     - Inicializa los flags: `existe = 1` y `procesoCarga = 0`.
   - Registra el desglose de viviendas y hogares en `Envios_viviendaxmltransferidos` y `Envios_hogarxmltransferidos`.
   - Actualiza la tabla `ArchivoSubido` fijando `estado = 1` (TRANSFERIDO).

### Fase 3: Procesamiento e Inserción en Tablas SQL Server (`cargarDataXML_Automatica`)
1. [`AbstractDataXmlService.cargarDataXML_Automatica()`](file:///D:/enahoweb/src/java/com/model/service/AbstractDataXmlService.java) consulta los XML pendientes en lotes de hasta 50 archivos:
   ```sql
   SELECT id_envio, rutaxmldata, nombrexmldata, xml_data, fechasubidaxml, nombrebackup, reentrevista 
   FROM Envios_logxmltransferidos 
   WHERE tipoxml = 'C' AND existe = 1 AND procesoCarga = 0 
   ORDER BY fechasubidaxml ASC
   ```
2. Por cada XML, [`DataXmlCampoService.cargarDataXML()`](file:///D:/enahoweb/src/java/com/model/service/DataXmlCampoService.java):
   - Valida que el conglomerado y vivienda existan en el marco cargado en BD.
   - Valida que exista al menos un hogar con resultado final de encuesta (`RESFIN`).
   - Define la lista secuencial de tablas a procesar (Vivienda, Hogar, Capítulos 100, 200, 300, 400, 500, 600, 700, 800, 2000, 04, etc.).
3. [`AbstractDataXmlService.cargarDataXML_Tabla()`](file:///D:/enahoweb/src/java/com/model/service/AbstractDataXmlService.java):
   - Introspecciona la tabla SQL Server mediante [`EnahoConexion.getTablaEnaho()`](file:///D:/enahoweb/src/java/com/context/conexion/EnahoConexion.java) y [`JdbcUtil.java`](file:///D:/enahoweb/src/java/util/www/jdbc/JdbcUtil.java) obteniendo la lista de columnas y claves primarias (`Primary Keys`).
   - Itera los registros del XML para dicha tabla.
   - Ejecuta un `SELECT` por las columnas clave primarias (ej. `ANHO`, `CONGLOME`, `VIVIENDA`, `HOGAR`, `P201`):
     - **Si el registro ya existe en la BD**: Genera y ejecuta un `UPDATE` dinámico (`tsql.scriptUpdate(r, condicionWhere)`).
     - **Si el registro no existe**: Genera y ejecuta un `INSERT` dinámico (`tsql.scriptInsert(r)`).
4. **Finalización del Lote**:
   - **Éxito**: Actualiza `Envios_logxmltransferidos` con `procesoCarga = 1` y registra la entrada en `Envios_logxmlcargados`.
   - **Fallo / Error**: Realiza rollback de la transacción, registra el error y stacktrace en `Envios_logxmlcargados_error`, y copia el XML con error a `/mnt/windows/ENAHO{ANHO}/xml/errores/T{id_envio}-{nombre}.xml`.

---

## 4. Estructura y Rutas del File Server

Las rutas están centralizadas en [`Configuracion.java`](file:///D:/enahoweb/src/java/com/context/Configuracion.java) y [`TipoRuta.java`](file:///D:/enahoweb/src/java/com/context/TipoRuta.java).

### Raíz del File Server
- **Linux (Producción)**: `/mnt/windows` (directorio montado al recurso compartido Samba/Windows `\\192.168.10.150\InfoEnahoXML`).
- **Windows (Desarrollo/Pruebas)**: `//192.168.10.150/InfoEnahoXML` o directorio local configurado.

### Árbol de Carpetas por Año

```
/mnt/windows/
│
├── ENAHO2023/                         <-- Carpeta raíz del año en curso
│   ├── backups/                       <-- Archivos ZIP originales tal como vienen de la tablet
│   │   ├── 0/                         <-- Subsistema CAMPO (0)
│   │   ├── 1/                         <-- Subsistema REENTREVISTA (1)
│   │   └── 2/                         <-- Subsistema SUPERVISIÓN (2)
│   │
│   ├── xml/                           <-- Archivos XML extraídos
│   │   ├── copia/                     <-- Copias de seguridad de los XML
│   │   └── errores/                   <-- XMLs que produjeron errores durante la carga en BD (T{id}-...)
│   │
│   ├── log/                           <-- Archivos de registro de carga (cargaAutomatica.log)
│   ├── xls/                           <-- Archivos Excel generados/exportados
│   └── evaluacion/
│       └── imagen/                    <-- Fotografías e imágenes del módulo de evaluación
│
├── ENAHO2024/                         <-- Carpeta para el siguiente año
└── bienestar/                         <-- Archivos de encuestas de bienestar social
```

---

## 5. Diccionario de Tablas de Base de Datos

### 5.1 Tablas de Control, Staging y Trazabilidad

| Tabla | Esquema | Descripción y Uso |
| :--- | :--- | :--- |
| **`Configuracion`** | `dbo` | Parámetros del sistema (`enaho.anho`, `enaho.url_sistema_integrado`, `enaho.maximo_archivos_cargar`, etc.). |
| **`ArchivoSubido`** | `dbo` | Registro de cada archivo subido desde tablet o web. `estado=0` (Subido), `estado=1` (Transferido), `estado=2` (Descartado). |
| **`Envios_logxmltransferidos`** | `dbo` | Registro del archivo XML procesado. Almacena el XML completo en columna `xml_data`, con flags `existe` y `procesoCarga`. |
| **`Envios_viviendaxmltransferidos`** | `dbo` | Relación de viviendas contenidas en cada `id_envio`. |
| **`Envios_hogarxmltransferidos`** | `dbo` | Relación de hogares contenidos en cada `id_envio` con su `RESFIN`. |
| **`Envios_logxmlcargados`** | `dbo` | Historial de cargas ejecutadas a la BD. |
| **`Envios_logxmlcargados_error`** | `dbo` | Registro de errores con mensaje y stack trace para depuración. |
| **`INCENTIVO`** | `campo` | Datos de incentivos económicos otorgados a informantes. |
| **`seguimiento_ruta`** | `dbo` | Registro de rutas y geolocalización de encuestadores en campo. |

### 5.2 Tablas del Marco Muestral (Marco)

| Tabla | Esquema | Descripción |
| :--- | :--- | :--- |
| **`Campo_Conglomerado`** | `dbo` | Conglomerados asignados por ODEI, periodo y mes de la muestra. |
| **`Campo_Vivienda_Marco`** | `dbo` | Viviendas seleccionadas en la muestra del marco mensual. |
| **`Campo_Vivienda_Reemplazo`**| `dbo` | Viviendas de reemplazo autorizadas. |
| **`PERSONA_PANEL`** | `dbo` | Personas panel de seguimiento interanual. |
| **`CAP100PANEL`** | `dbo` | Características de vivienda del panel. |
| **`Conglomerado_Equipo`** | `campo` | Asignación de equipos de trabajo a conglomerados. |

### 5.3 Tablas de Cuestionarios ENAHO (Data de Campo)

Las tablas de cuestionarios se organizan según los módulos de la encuesta y se encuentran mapeadas en los enums de [`com.model.dao.mapping.campo`](file:///D:/enahoweb/src/java/com/model/dao/mapping/campo):

#### A. Vivienda y Hogar (Cabeceras)
- `Campo_Vivienda`: Características generales de la vivienda (`ANHO`, `CONGLOME`, `VIVIENDA`).
- `Campo_Hogar`: Datos del hogar y resultado final (`ANHO`, `CONGLOME`, `VIVIENDA`, `HOGAR`, `RESFIN`).
- `Campo_Visita_Encuestador` / `supervision.Campo_Visita_Supervisor`: Registro de visitas del encuestador y supervisor.
- `CAMPO_LOG_HOGAR_CAMBIOS`, `CAMPO_LOG_TIEMPOS`, `CampoEna01_FechaVisita`, `CampoEna01_Observaciones`.

#### B. Cuestionario 01 (Características de Vivienda, Hogar y Gastos)
- `CampoEna01_Cap_100`: Características de la vivienda.
- `CampoEna01_Cap_100A`: Agua y saneamiento.
- `CampoEna01_Cap_100B`: Agua segura y cloro residual.
- `CAMPOENA01_CAP_130`: Módulo complementario 130.
- `CampoEna01_Cap_200`: Composición del hogar y características sociodemográficas de los miembros.
- `CampoEna01_Cap_200_Adicional`: Datos adicionales de miembros del hogar.
- `CampoEna01_Cap_600` a `CampoEna01_Cap_613H`: Módulos de gastos en alimentos, bebidas, vestido, calzado, alquiler, combustible, equipamiento, transporte, esparcimiento y otros bienes/servicios.
- `CampoEna01_Cap_700A` a `CampoEna01_Cap_700D`: Equipamiento del hogar y transferencias.
- `CampoEna01_Cap_800A` y `CampoEna01_Cap_800B`: Programas sociales alimentarios y de apoyo social.
- `CAMPO_MIGRACION`, `CAMPO_MIGRACION200B`, `CAMPO_MIGRACION200C`, `CAMPO_TELEFONOS`.

#### C. Cuestionario 01A (Educación, Salud y Empleo)
- `CampoEna01A_Cap_300`, `Cap_300A`, `Cap_300_A`: Educación, matrícula, nivel alcanzado y gastos educativos.
- `CampoEna01A_Cap_400`, `Cap_400A`: Salud, síntomas, atención médica, seguros de salud.
- `CampoEna01A_Cap_500`, `Cap_500A` a `Cap_500E`: Empleo, actividad principal, secundaria, ocupación, horas trabajadas, ingresos monetarios y no monetarios.
- `CAMPOENA01_CAP_118`: Tenencia de animales domésticos / mascotas.
- `CampoEna01A_Observaciones_Persona`, `CampoEna01A_Otros_Persona`.

#### D. Cuestionario 01B (Programas Sociales y Módulos Especiales)
- `CampoEna01B_A`, `CampoEna01B_A_221`, `CampoEna01B_B`, `CampoEna01B_C`, `CampoEna01B_Persona`.

#### E. Cuestionario 02 (Negocios del Hogar - Empresas no Constituidas en Sociedad)
- `CampoEna02_Cap_2000` a `CampoEna02_Cap_2700`: Datos del negocio, ventas, costos de producción, mano de obra, activos e inventarios.
- `CAMPOENA02_PRODSUBPRO`, `CAMPOENA02_DETALLECALCULO`, `CampoEna02_FechaVisita`, `CampoEna02_Observacion`.

#### F. Cuestionario 04 (Subempleo y Horas de Trabajo)
- `CampoEna04_Cap_1` a `CampoEna04_Cap_4`: Ingresos del trabajo, ingresos extraordinarios y detalle de cálculo de horas.

---

## 6. Motor Quartz y Job de Carga Automática

El job [`CargaAutomaticaJob.java`](file:///D:/enahoweb/src/java/com/context/job/CargaAutomaticaJob.java) se inicializa en el arranque de la aplicación mediante el listener [`ServletContextListenerImpl.java`](file:///D:/enahoweb/src/java/com/context/listener/ServletContextListenerImpl.java):

```java
// Patrón de ejecución de horas fijas:
private static final String HORAS = "2,4,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,0";
String patron = "0 0 " + horas + " * * ?"; // Cada día a las horas programadas
```

### Mecanismo de Bloqueo Concurrente
Para evitar condiciones de carrera cuando múltiples subidas o jobs se ejecutan en paralelo, el sistema utiliza flags estáticos de estado:
- `AppContext.transferenciaDataXML_Automatica`: Previene transferencias simultáneas a la tabla de staging.
- `AppContext.cargarDataXML_Automatica`: Previene que dos ejecuciones carguen el mismo lote de XML a las tablas de la BD.
- Control por Usuario: [`Usuario.getEstado()`](file:///D:/enahoweb/src/java/com/model/domain/usuario/EstadoUsuario.java) (`SUBIENDO_XML`, `CARGANDO_XML`, `SIN_ACTIVIDAD`).

---

## 7. Configuración y Despliegue

### 7.1 Configuración de Base de Datos (`web.xml` / Tomcat JNDI)
En el servidor Apache Tomcat (`conf/server.xml` o `conf/context.xml`), el DataSource debe configurarse con el nombre JNDI:

```xml
<Resource name="jdbc/enahoDB"
          auth="Container"
          type="javax.sql.DataSource"
          driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver"
          url="jdbc:sqlserver://IP_BD:1433;databaseName=enaho;sendStringParametersAsUnicode=false;"
          username="usuario_enaho"
          password="password_seguro"
          maxActive="100"
          maxIdle="30"
          maxWait="10000"
          removeAbandoned="true"
          removeAbandonedTimeout="60"
          logAbandoned="true" />
```

### 7.2 Modo Desarrollo vs. Producción
[`AppContext.java`](file:///D:/enahoweb/src/java/com/context/AppContext.java) evalúa la existencia del directorio señuelo `C:\EnahoWeb`:
- **Si `C:\EnahoWeb` existe**: La aplicación se inicia en **Modo Desarrollo** (imprime logs en consola, `enProduccion = false`).
- **Si no existe**: La aplicación se inicia en **Modo Producción** (`enProduccion = true`, usa el DataSource JNDI del Tomcat y file server de producción).

---

## 8. Guías Técnicas y Documentación de Apoyo

1. [GUIA_MIGRACION_JAVA11_LIBRERIAS.md](file:///D:/enahoweb/docs/GUIA_MIGRACION_JAVA11_LIBRERIAS.md): **Guía integral de modernización a Java 11, Tomcat 9 y actualización de librerías seguras** (ordenada de menor a mayor impacto).
2. [GUIA_MANTENIMIENTO.md](file:///D:/enahoweb/docs/GUIA_MANTENIMIENTO.md): Manual operativo de mantenimiento preventivo, correctivo y de infraestructura.
3. [GUIA_ERRORES.md](file:///D:/enahoweb/docs/GUIA_ERRORES.md): Catálogo de incidencias, errores comunes y soluciones paso a paso.

---

## 9. Diagramas de Apoyo en PlantUML

Los archivos `.puml` correspondientes a la documentación se encuentran en la carpeta `docs/diagrams/`:

1. [flujo_subida_tablet.puml](file:///D:/enahoweb/docs/diagrams/flujo_subida_tablet.puml): Diagrama de secuencia del envío desde tablet Android hasta la inserción en BD SQL Server.
2. [arquitectura_sistema.puml](file:///D:/enahoweb/docs/diagrams/arquitectura_sistema.puml): Diagrama de arquitectura de componentes y capas de software.
3. [flujo_carga_marco.puml](file:///D:/enahoweb/docs/diagrams/flujo_carga_marco.puml): Diagrama de secuencia para la subida y procesamiento del Marco Muestral.
4. [flujo_mantenimiento.puml](file:///D:/enahoweb/docs/diagrams/flujo_mantenimiento.puml): Diagrama de flujo de actividades para realizar procedimientos de mantenimiento.
5. [mapeo_modulos_bd.puml](file:///D:/enahoweb/docs/diagrams/mapeo_modulos_bd.puml): Diagrama de relaciones entre cuestionarios, entidades Java y tablas de BD.


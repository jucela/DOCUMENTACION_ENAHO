# Guía Completa de Mantenimiento del Sistema Integrado ENAHOWEB

> **Objetivo**: Proveer un manual operativo paso a paso para desarrolladores, administradores de base de datos y personal de soporte del INEI para realizar el mantenimiento técnico de **ENAHOWEB** ante cambios en los cuestionarios de la encuesta ENAHO, transiciones anuales de periodo y creación de nuevos módulos.

---

## Tabla de Contenidos
1. [Principios de Funcionamiento del Motor de Inserción Dinámica](#1-principios-de-funcionamiento-del-motor-de-inserción-dinámica)
2. [Procedimiento 1: Adición, Modificación o Eliminación de Variables](#2-procedimiento-1-adición-modificación-o-eliminación-de-variables)
3. [Procedimiento 2: Cambio de Año (Rollover Anual de la Encuesta ENAHO)](#3-procedimiento-2-cambio-de-año-rollover-anual-de-la-encuesta-enaho)
4. [Procedimiento 3: Creación de un Nuevo Capítulo o Módulo](#4-procedimiento-3-creación-de-un-nuevo-capítulo-o-módulo)
5. [Procedimiento 4: Mantenimiento y Carga del Marco Muestral](#5-procedimiento-4-mantenimiento-y-carga-del-marco-muestral)
6. [Procedimiento 5: Diagnóstico y Resolución de Errores Comunes](#6-procedimiento-5-diagnóstico-y-resolución-de-errores-comunes)
7. [Consultas SQL de Diagnóstico y Monitoreo](#7-consultas-sql-de-diagnóstico-y-monitoreo)

---

## 1. Principios de Funcionamiento del Motor de Inserción Dinámica

Para realizar cualquier mantenimiento sin romper el sistema, es indispensable comprender cómo **ENAHOWEB** procesa la información:

```
[XML desde Tablet]  -->  [Tags XML: <P601A>...</P601A>]
                                   |
                                   v  (Compara nombre de tag con columnas SQL)
[Motor TablaSql]    -->  [Introspección JDBC: ResultSetMetaData]
                                   |
              +--------------------+--------------------+
              |                                         |
    (Columna EXISTE en BD)                    (Columna NO EXISTE en BD)
              v                                         v
   Genera SELECT/INSERT/UPDATE                Lanza Excepción Crítica:
   con los valores del XML                   "NO EXISTE COLUMNA 'P601A' (INSERT)"
```

### Regla de Oro del Sistema
> [!IMPORTANT]
> El motor [`TablaSql.java`](file:///D:/enahoweb/src/java/util/www/sql/domain/TablaSql.java) examina cada tag presente en el registro XML. **Si el XML enviado por la tablet contiene un campo que no existe físicamente como columna en la tabla de SQL Server, la carga se abortará con un error.** Por ello, antes de desplegar un cambio en las tablets, la base de datos SQL Server debe tener creada la columna correspondiente.

### ¿Qué rol cumplen las clases Entity (`gob.inei.enaho.model.entity.*`)?
* **Para la Carga Automática de Campo (XML $\rightarrow$ BD)**: El motor **NO usa los atributos de las clases Entity** para realizar los `INSERT` o `UPDATE`. Toda la lectura del XML es genérica (`RegistroXml` en base a pares clave-valor) y la persistencia se hace por introspección directa de columnas en SQL Server (`ResultSetMetaData`). Por esta razón, si surgen nuevas variables o desagregaciones (ej. `P300A11..P300A110`, `P5291..P5296`) y solo se crean en SQL Server, **el sistema las guardará correctamente aunque el Entity Java no las tenga declaradas**.
* **¿Podrían ir vacías las Entities?**: Técnicamente, para el flujo de carga automática, una clase Entity solo necesita existir para que los enums de mapeo (`EnahoHogar01A.CAP_300A(..., CAMPOENA01A_CAP_300A.class)`) obtengan el nombre simple de la clase (`ReflectUtil.getNombreClase(entityClass)` $\rightarrow$ `"CAMPOENA01A_CAP_300A"`).
* **¿Cuándo sí se usan sus campos/atributos?**:
  1. En **Módulos de Consistencia en Línea** (ej. `Cap200Entity`, `Cap500Entity`, `CAMPOENA01A_CAP_500C`, `Enaho04PriEntity` en `ConsistenciaController` y `Consistencia*Service`).
  2. En **Catálogos y Tablas Maestras** (ej. `CarreraSuperior`, `NivelMedioBasico`, `ConglomeradoEntity`).
  3. Como **buena práctica de ingeniería**, para mantener sincronizado el modelo de datos Java ante futuros desarrollos de pantallas o validaciones web.

---

## 2. Procedimiento 1: Adición, Modificación o Eliminación de Variables

Este procedimiento se aplica cuando en el cuestionario de la ENAHO se añade una nueva pregunta (ej. `P602B1`), se modifica la longitud o tipo de un dato existente, o surgen variables de emergencia.

```mermaid
graph TD
    A[Nueva Variable en Tablet] --> B[Paso 1: ALTER TABLE en SQL Server]
    B --> C[Paso 2: Actualizar Entity Java en gob.inei.enaho.model.entity]
    C --> D{¿Requiere Transformación o Limpieza?}
    D -- Sí --> E[Paso 3: Agregar Listener en DataXmlCampoService.java]
    D -- No --> F[Paso 4: Actualizar Consistencias y SPSS si aplica]
    E --> F
    F --> G[Paso 5: Compilar, Desplegar y Probar con XML de Prueba]
```

### Paso 1: Modificación en Base de Datos SQL Server
Identifique la tabla correspondiente al capítulo de la variable y ejecute el script `ALTER TABLE`:

```sql
-- Ejemplo: Agregar la variable P602B1 al Capítulo 600
ALTER TABLE CampoEna01_Cap_600 
ADD P602B1 VARCHAR(10) NULL;

-- Ejemplo: Si la variable es numérica (ingreso o gasto)
ALTER TABLE CampoEna01_Cap_601 
ADD P601C1 NUMERIC(10,2) NULL;

-- Si se requiere modificar la longitud de una variable existente:
ALTER TABLE CampoEna01_Cap_100 
ALTER COLUMN P104 VARCHAR(50) NULL;
```

### Paso 2: Actualizar la Clase Entity en Java (Si aplica)
Ubique la clase Entity en [`gob.inei.enaho.model.entity`](file:///D:/enahoweb/src/java/gob/inei/enaho/model/entity) correspondiente al capítulo (por ejemplo, [`Cap600Entity.java`](file:///D:/enahoweb/src/java/gob/inei/enaho/model/entity/Cap600Entity.java) o [`CAMPOENA01A_CAP_300.java`](file:///D:/enahoweb/src/java/gob/inei/enaho/model/entity/CAMPOENA01A_CAP_300.java)):

> [!NOTE]
> Siguiendo el estándar de desarrollo DNCE del INEI en este proyecto, los atributos en las entidades se declaran como **`public`**:

```java
// Declaración con modificador de acceso public (convención del proyecto):
public String p602b1 = null;
public Integer p602b2 = null;
public BigDecimal p602b3 = null;
```

### Paso 3: Aplicar Reglas de Transformación y Preprocesamiento en `DataXmlCampoService`

Antes de insertar los datos en SQL Server, [`DataXmlCampoService.java`](file:///D:/enahoweb/src/java/com/model/service/DataXmlCampoService.java) intercepta cada registro y cada columna a través de listeners ([`CargarDataListener`](file:///D:/enahoweb/src/java/com/model/service/listener/CargarDataListener.java), [`OnSetValorListener`](file:///D:/enahoweb/src/java/util/www/sql/domain/OnSetValorListener.java) y [`AntesCargarDataListener`](file:///D:/enahoweb/src/java/com/model/service/listener/AntesCargarDataListener.java)).

Esto permite **corregir inconsistencias, redondeos y desbordamientos aritméticos (Arithmetic Overflow)** antes de que lleguen a la base de datos:

#### A. Manejo de Decimales Largos y Desbordamiento Aritmético (Arithmetic Overflow)
En las tablets Android, las operaciones matemáticas internas y SQLite utilizan representación de punto flotante de doble precisión (IEEE 754). Con frecuencia, un número como `12.4` se serializa en el XML como `12.39999999999999999999999999999` o un missing `999999.9` se convierte en `999999.900000000023283064365386962890625`.

Si la columna en SQL Server está definida como `NUMERIC(7,2)` o `DECIMAL(6,3)`, SQL Server rechazará la inserción lanzando un error de **fuera de límite (`Arithmetic overflow error converting varchar to numeric`)**.

El listener global [`OnSetValorEnaho.java`](file:///D:/enahoweb/src/java/com/model/domain/proceso/envio/carga/OnSetValorEnaho.java) y los listeners particulares resuelven esto de las siguientes formas:

```java
// 1. Redondeo automático al número de decimales exactos de la columna SQL (escala):
if(columna.isDecimal()) {
    int precision = columna.getPrecision(); // Total de dígitos (enteros + decimales)
    int escala = columna.getEscala();       // Número de dígitos decimales
    
    if(escala > 0 && !StringUtil.esVacioONulo(valor)) {
        // Redondea 12.39999999999999999 -> "12.40"
        valor = NumberUtil.redondearToString(Double.parseDouble(valor), escala);
    } else if(escala == 0 && valor.contains(".")) {
        // Si el campo SQL es entero o numeric(p,0), descarta los decimales basura
        valor = valor.split("\\.")[0];
    }
}

// 2. Normalización de valores "MISSING" fuera de escala:
// Por ejemplo, si viene "99996699.00" o "999999966.00" y la columna es NUMERIC(7,2):
if(valor.equals("99996699.00") || valor.equals("999999966.00")) {
    valor = "99999.99"; // Valor missing máximo permitido por la precisión NUMERIC(7,2)
}

// 3. Casos particulares de sobrepasar escala (ej. Módulo de Negocios Cap. 2000):
if(columna.getNombre().equalsIgnoreCase("CANTIDAD")) {
    if(valor.equals("1000000.00")) return "100000.00";
    if(valor.equals("4000000.00")) return "400000.00";
}
```

#### B. Truncamiento y Relleno de Ceros a la Izquierda (Padding)
Para asegurar que los códigos numéricos mantengan la longitud fija exigida por la llave primaria o catálogo:

```java
// Ejemplo: Número de orden de persona NORDEN debe tener siempre 2 dígitos ('01', '02', etc.)
if(columna.getNombre().equalsIgnoreCase("NORDEN")) {
    return NumberUtil.intStringToString(valor, 2); // Convierte "1" -> "01"
}

// Ejemplo: Campo KM de vivienda con longitud máxima de 5 dígitos enteros
if(columna.getNombre().equalsIgnoreCase("km")) {
    int longitudKm = 5;
    if(valor.length() > longitudKm) {
        String parte[] = valor.split("\\.");
        valor = parte[0];
        if(valor != null && valor.length() > longitudKm)
            valor = valor.substring(0, longitudKm);
        return valor;
    }
}
```

#### C. Limpieza de Caracteres Invisibles y Espacios
Para evitar fallos de llaves foráneas o búsquedas por caracteres no imprimibles:

```java
// Ejemplo en visitas del encuestador (DNI_ENC):
if(columna.isNombre("DNI_ENC")) {
    String dni = StringUtil.trim(valor)
                   .replace(" ", ""); // Elimina espacio duro no rompible (&nbsp; / \u00a0)
    return dni;
}
```

#### D. Corrección de Códigos Literales a Numéricos
```java
// Ejemplo en Capítulo 602A (P602AN / P602A1):
private String corregirP602A1(String valor) {
    if(valor.equals("D")) return "1";
    if(valor.equals("E")) return "2";
    if(valor.equals("F")) return "3";
    if(valor.equals("G")) return "4";
    if(valor.equals("H")) return "5";
    return valor;
}
```

#### E. Codificación Automática de Actividad Económica (CIIU)
En el Capítulo 500 (Empleo), si el encuestador digitó la descripción textual del trabajo pero no el código CIIU (`P506R3`, `P506R4`), ENAHOWEB ejecuta el clasificador automático durante la carga:

```java
// Dentro de DataXmlCampoService.cargarDataXML() para Cap_500:
.agregarAntesListener(new AntesCargarDataListener() {
    @Override
    public void onIterar(MetadataXmlEnaho metadataXml, RegistroXml reg) throws Exception {                   
        if(StringUtil.esVacioONulo(reg.getValorString("P506R3"))) {
            String texto = reg.getValorString("P506"); // Descripción del oficio/empresa
            CodificacionLiteral cod = new CodificarActividadEconomicaCommand(con, texto).execute();
            if(cod.literalCoincidente != null) {                            
                reg.addValor("P506R3", cod.literalCoincidente.getCodigo1()); // Código CIIU división
                reg.addValor("P506R4", cod.literalCoincidente.getCodigo2()); // Código CIIU grupo
                reg.addValor("P506_TEXTO", cod.literalCoincidente.getDescripcion());
            }
        }
    }
})
```

---

### ¿De dónde sale el campo `ANHO` si no está en cada registro del XML?

En la base de datos, todas las tablas de la encuesta tienen `ANHO` como primer campo de su clave primaria (`PRIMARY KEY (Anho, CONGLOME, VIVIENDA, ...)`). Sin embargo, en el archivo XML que genera la tablet, **las etiquetas individuales `<CampoEna01_Cap_100>`, `<CampoEna01_Cap_200>`, etc., no incluyen la etiqueta `<ANHO>`**.

El sistema resuelve y asigna el año mediante el siguiente mecanismo en 2 etapas:

```
[XML desde Tablet]
  <ENAHO2024>                   <-- 1. Tag Raíz del Archivo XML
     <CampoEna01_Cap_100>
        <CONGLOME>019262</CONGLOME>
        <VIVIENDA>096</VIVIENDA>
     </CampoEna01_Cap_100>
  </ENAHO2024>
        |
        v  (Extrae "2024" quitando el prefijo "ENAHO")
  ArchivoXmlEnaho.getAnhoCalculadoConglomerado() -> "2024"
        |
        v  (Inyecta el valor en cada RegistroXml antes del INSERT/UPDATE)
  antesAnhoListener.onIterar():
     if(!reg.isExisteCampo("ANHO")) {
         reg.addValor("ANHO", "2024");
     }
        |
        v
  INSERT INTO CampoEna01_Cap_100 (ANHO, CONGLOME, VIVIENDA, ...) VALUES ('2024', '019262', '096', ...)
```

1. **Extracción del Año desde el Tag Raíz**:  
   [`ArchivoXmlEnaho.getAnhoCalculadoConglomerado()`](file:///D:/enahoweb/src/java/com/model/domain/proceso/envio/subida/xml/ArchivoXmlEnaho.java#L41-L45) lee el nombre del nodo raíz del documento XML (ej. `<ENAHO2024>`) y le remueve la constante `Configuracion.PREFIJO_TAG_RAIZ` (`"ENAHO"`), obteniendo `"2024"`.
2. **Inyección en Tiempo de Ejecución con `antesAnhoListener`**:  
   En [`DataXmlCampoService.java`](file:///D:/enahoweb/src/java/com/model/service/DataXmlCampoService.java#L253-L278), antes de que cada tabla comience su iteración para armar la sentencia SQL, el listener `antesAnhoListener` intercepta el `RegistroXml` y le añade la columna:
   ```java
   if(!reg.isExisteCampo("ANHO")) {
       reg.addValor("ANHO", anhoCalculado);
   }
   ```
De esta forma, cuando [`TablaSql.java`](file:///D:/enahoweb/src/java/util/www/sql/domain/TablaSql.java) genera el `INSERT` o `UPDATE`, el campo `ANHO` ya existe en el mapa de valores con el año correcto.

### Paso 4: Actualizar Módulos de Consistencia y Exportación SPSS
- Si la variable interviene en consistencias lógicas en línea, actualice [`ConsistenciaController.java`](file:///D:/enahoweb/src/java/com/controller/ConsistenciaController.java).
- Si la variable debe ser exportada en los archivos de diccionario SPSS (`.sps` / `.sav`), actualice [`SpssService.java`](file:///D:/enahoweb/src/java/com/model/service/SpssService.java) y [`SpssController.java`](file:///D:/enahoweb/src/java/com/controller/SpssController.java).

### Paso 5: Compilación y Despliegue
1. Limpie y compile el proyecto con Ant (`build.xml`):
   ```bash
   ant clean dist
   ```
2. Despliegue el archivo `EnahoWeb.war` generado en el Apache Tomcat.
3. Suba un archivo XML de prueba que contenga la nueva variable y verifique que inserte correctamente.

---

## 3. Procedimiento 2: Cambio de Año (Rollover Anual de la Encuesta ENAHO)

La ENAHO se ejecuta anualmente. Al iniciar un nuevo año operativo (por ejemplo, transición de `2023` a `2024`), deben realizarse los siguientes pasos:

```mermaid
graph TD
    A[Inicio Rollover de Año] --> B[Paso 1: Cambiar VERSION en Configuracion.java]
    B --> C[Paso 2: Actualizar 'enaho.anho' en BD SQL Server]
    C --> D[Paso 3: Crear Carpetas en el File Server con Permisos]
    D --> E[Paso 4: Actualizar Tag Raíz en App Tablet Android]
    E --> F[Paso 5: Cargar el Marco Muestral del Nuevo Año]
    F --> G[Paso 6: Reiniciar Tomcat y Validar Logs]
```

### Paso 1: Actualizar la Versión en el Código Fuente
Abra [`Configuracion.java`](file:///D:/enahoweb/src/java/com/context/Configuracion.java) y actualice la constante `VERSION`:

```java
// Archivo: D:\enahoweb\src\java\com\context\Configuracion.java
// Cambiar la versión anterior por la del nuevo año:
// public static final String VERSION = "2023.6";
public static final String VERSION = "2024.1";
```

### Paso 2: Actualizar el Parámetro de Año en la Base de Datos
Ejecute el siguiente script en SQL Server para fijar el año activo en la tabla `Configuracion`:

```sql
-- 1. Actualizar el año de la encuesta
UPDATE Configuracion 
SET valor = '2024' 
WHERE codigo = 'enaho.anho';

-- 2. Actualizar el año de recuperación si aplica
UPDATE Configuracion 
SET valor = '2024' 
WHERE codigo = 'enaho.anho_importacion_recuperaciones';

-- 3. Verificar el cambio
SELECT id, codigo, valor FROM Configuracion WHERE codigo LIKE 'enaho.anho%';
```

> [!NOTE]
> Cuando se actualiza el registro en `Configuracion`, el listener [`ConfiguracionServiceListener`](file:///D:/enahoweb/src/java/com/model/service/listener/ConfiguracionServiceListener.java) invoca automáticamente `appContext.finalizar()` e `appContext.inicializar()`, recargando la configuración en memoria. No obstante, se recomienda reiniciar el servicio de Tomcat para un inicio limpio.

### Paso 3: Crear la Estructura de Carpetas en el File Server
En el servidor de archivos (Linux `/mnt/windows` o recurso compartido Windows), cree el árbol de directorios del nuevo año y asigne permisos de lectura y escritura al usuario de ejecución de Tomcat:

```bash
# Conectarse al servidor Linux donde corre Tomcat y está montado /mnt/windows:
NUEVO_ANHO="2024"
BASE_DIR="/mnt/windows/ENAHO${NUEVO_ANHO}"

mkdir -p ${BASE_DIR}/backups/0
mkdir -p ${BASE_DIR}/backups/1
mkdir -p ${BASE_DIR}/backups/2
mkdir -p ${BASE_DIR}/xml/copia
mkdir -p ${BASE_DIR}/xml/errores
mkdir -p ${BASE_DIR}/log
mkdir -p ${BASE_DIR}/xls
mkdir -p ${BASE_DIR}/evaluacion/imagen

# Asignar permisos completos al usuario tomcat:
chmod -R 775 ${BASE_DIR}
chown -R tomcat:tomcat ${BASE_DIR}
```

### Paso 4: Ajuste del Tag Raíz en la App Android de la Tablet
Verifique que la aplicación móvil de las tablets esté configurada para generar el tag raíz XML correspondiente al nuevo año:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ENAHO2024>
    <!-- Contenido de viviendas y hogares -->
</ENAHO2024>
```
El backend calcula el tag raíz mediante `Configuracion.getTagRaizXml(anho)` -> `"ENAHO" + ANHO`.

### Paso 5: Cargar el Marco Muestral del Nuevo Año
1. Inicie sesión en **ENAHOWEB** con perfil de Administrador del Sistema.
2. Diríjase a la opción de menú: **Transferencia > Cargar Marco**.
3. Suba los archivos XML del Marco Muestral del nuevo año (conglomerados, viviendas marco y panel).
4. Verifique que los conglomerados se listen correctamente en las tablas `Campo_Conglomerado` y `Campo_Vivienda_Marco`.

---

## 4. Procedimiento 3: Creación de un Nuevo Capítulo o Módulo

Cuando la encuesta introduce un capítulo completamente nuevo (ej. `CampoEna01_Cap_950` para un nuevo módulo de tecnologías de información o inclusión financiera):

### Paso 1: Crear la Tabla en SQL Server
Cree la tabla en la base de datos definiendo obligatoriamente las columnas de llave primaria compuestas:

```sql
CREATE TABLE CampoEna01_Cap_950 (
    ANHO VARCHAR(4) NOT NULL,
    CONGLOME VARCHAR(6) NOT NULL,
    VIVIENDA VARCHAR(3) NOT NULL,
    HOGAR VARCHAR(2) NOT NULL,
    P950_1 VARCHAR(2) NULL,
    P950_2 VARCHAR(100) NULL,
    P950_3 NUMERIC(10,2) NULL,
    activo CHAR(1) DEFAULT '1',
    CONSTRAINT PK_CampoEna01_Cap_950 PRIMARY KEY (ANHO, CONGLOME, VIVIENDA, HOGAR)
);
```
*(Si la tabla es a nivel de persona, agregue `CODPERSO` a la llave primaria; si es a nivel de producto/bien, agregue `P950_ITEM`).*

### Paso 2: Crear la Clase Entity en Java
Cree la clase [`Cap950Entity.java`](file:///D:/enahoweb/src/java/gob/inei/enaho/model/entity) en el paquete `gob.inei.enaho.model.entity` extendiendo de `EntityWithoutID`:

```java
package gob.inei.enaho.model.entity;

import gob.inei.enaho.dnce.components.EntityWithoutID;
import java.io.Serializable;

public class Cap950Entity extends EntityWithoutID implements Serializable {
    private static final long serialVersionUID = 1L;

    public String anho = null;
    public String conglome = null;
    public String vivienda = null;
    public String hogar = null;
    public String p950_1 = null;
    public String p950_2 = null;
    public Double p950_3 = null;

    public Cap950Entity() {}
}
```

### Paso 3: Registrar el Capítulo en el Enum de Mapeo
Abra el enum de mapeo correspondiente (ej. [`EnahoHogar01.java`](file:///D:/enahoweb/src/java/com/model/dao/mapping/campo/EnahoHogar01.java)) y añada el nuevo elemento:

```java
public enum EnahoHogar01 implements SeccionEnum, MetadataXmlEnaho {
    // ... Capítulos anteriores ...
    CAP_950(null, "CampoEna01_Cap_950", Cap950Entity.class, true),
    // ...
```

### Paso 4: Registrar la Carga de la Tabla en `DataXmlCampoService`
Abra [`DataXmlCampoService.java`](file:///D:/enahoweb/src/java/com/model/service/DataXmlCampoService.java) y agregue la llamada dentro del método `cargarDataXML()`:

```java
cargarDataXML_Tabla(con, logger, logxmlcargado, 
    convertir(EnahoHogar01.CAP_950, reentrevista), 
    new CargarDataListener()
        .setOnGetValorListener(listenerDefault)
        .agregarAntesListener(antesAnhoListener)
);
```

---

## 5. Procedimiento 4: Mantenimiento y Carga del Marco Muestral

El Marco Muestral define la muestra autorizada de conglomerados y viviendas para cada ODEI y mes del año.

### ¿Cómo Funciona la Carga del Marco?
1. [`DataXmlMarcoController.upload()`](file:///D:/enahoweb/src/java/com/controller/DataXmlMarcoController.java) recibe el archivo XML del marco (ej. `Marco_Odei_01_Mes_03.xml`).
2. [`DataXmlMarcoService.desactivarMarcoDelMes()`](file:///D:/enahoweb/src/java/com/model/service/DataXmlMarcoService.java):
   - Extrae el número de **ODEI** y el **Mes** del nombre del archivo.
   - Desactiva las viviendas y conglomerados anteriores de esa ODEI/Mes en `Campo_Vivienda_Marco` y `Campo_Conglomerado` fijando `activo = 0`.
3. [`DataXmlMarcoService.cargarDataXML()`](file:///D:/enahoweb/src/java/com/model/service/DataXmlMarcoService.java) inserta o actualiza las tablas:
   - `Campo_Conglomerado`
   - `Campo_Vivienda_Marco`
   - `Campo_Vivienda_Reemplazo`
   - `PERSONA_PANEL`
   - `CAP100PANEL`
   - `campo.CONGLOMERADO_EQUIPO`

---

## 6. Procedimiento 5: Diagnóstico y Resolución de Errores Comunes

### Error 1: `Tabla 'XXX': NO EXISTE COLUMNA 'YYY' (INSERT)`
- **Causa**: La tablet Android envió un campo `YYY` en el XML que no existe en la tabla `XXX` de SQL Server.
- **Solución**:
  1. Identifique el nombre exacto de la columna en el mensaje de error.
  2. Ejecute `ALTER TABLE [Tabla] ADD [Columna] VARCHAR(50) NULL;` en SQL Server.
  3. No requiere reiniciar Tomcat; en la siguiente iteración el motor introspeccionará la columna automáticamente.

---

### Error 2: `No existe en la base de datos el Conglomerado 'XXXX'`
- **Causa**: Se intentó cargar datos de campo de una vivienda perteneciente a un conglomerado que aún no ha sido cargado en el Marco Muestral.
- **Solución**:
  1. Cargar previamente el archivo del Marco Muestral correspondiente a la ODEI y mes del conglomerado mediante la opción **Cargar Marco**.

---

### Error 3: `La vivienda XXX-YY no tiene "Resultado Final de la encuesta" en el hogar Nº Z`
- **Causa**: El archivo XML de campo carece del valor en la etiqueta `<RESFIN>` del hogar.
- **Solución**:
  1. Si es una carga de administración de emergencia, el administrador puede usar la opción **Transferencia de datos de campo sin control** (`upload_cargar` con check `sin_resfin = 1`).
  2. En flujo regular, solicitar al encuestador que complete el resultado final en la tablet y retransmita.

---

### Error 4: `fk_Campo_Hogar_Visita_Supervisor: Debido a que el encuestador aún no ha subido el hogar`
- **Causa**: El supervisor subió datos de supervisión de un hogar antes de que el encuestador titular haya subido los datos de campo del mismo hogar.
- **Solución**:
  1. El sistema registrará el XML de supervisión en espera.
  2. Cuando el encuestador transmita el hogar de campo, ejecute la carga automática o reprocese el archivo desde **Monitoreo de Envíos**.

---

### Error 5: `PermGen space / Java Heap Space / OutOfMemoryError`
- **Causa**: Gran volumen de archivos XML procesados simultáneamente o retención de clases en el ClassLoader de Tomcat.
- **Solución**:
  1. [`AbstractDataXmlService.java`](file:///D:/enahoweb/src/java/com/model/service/AbstractDataXmlService.java) limita los lotes a un máximo de 50 archivos por iteración (`NRO_MAXIMO_ARCHIVOS_CARGAR = 50`).
  2. Ajustar los parámetros de memoria JVM en `setenv.sh` (Linux) o `setenv.bat` (Windows):
     ```bash
     CATALINA_OPTS="-Xms2048m -Xmx4096m -XX:MaxPermSize=512m -XX:+UseG1GC"
     ```

---

## 7. Consultas SQL de Diagnóstico y Monitoreo

### Ver los últimos errores de carga registrados
```sql
SELECT TOP 20 
    E.id_log_cargado_error,
    E.id_envio,
    LT.nombrexmldata,
    LT.fechasubidaxml,
    LT.usuario,
    E.error
FROM Envios_logxmlcargados_error E
INNER JOIN Envios_logxmltransferidos LT ON E.id_envio = LT.id_envio
ORDER BY E.id_log_cargado_error DESC;
```

### Ver archivos pendientes de carga automática
```sql
SELECT id_envio, nombrexmldata, fechasubidaxml, usuario, reentrevista 
FROM Envios_logxmltransferidos 
WHERE tipoxml = 'C' AND existe = 1 AND procesoCarga = 0 
ORDER BY fechasubidaxml ASC;
```

### Ver archivos subidos pendientes de transferir a XML
```sql
SELECT idArchivo, Nombre, Fecha, Usuario, modo, reentrevista 
FROM ArchivoSubido 
WHERE estado = 0 
ORDER BY idArchivo ASC;
```

### Forzar reprocesamiento de un archivo XML específico
```sql
-- Resetear el flag de proceso de carga para que el Job lo vuelva a intentar
UPDATE Envios_logxmltransferidos 
SET procesoCarga = 0, existe = 1 
WHERE id_envio = 12345;
```

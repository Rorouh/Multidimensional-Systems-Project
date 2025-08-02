# Sistemas Multidimensionales – Prácticas con Power BI / Power Query, Pentaho PDI y Mondrian

> **Asignatura:** Sistemas Multidimensionales (3.º Grado Ingeniería Informática, UGR)
> **Autor del proyecto:** *\[Miguel Angel Lopez Sanchez]*
> **Profesorado / Guion base:** José Samos Jiménez — enero 2024

Este repositorio contiene **todas las entregas prácticas** de la asignatura, completamente reproducibles en local. Siguen paso a paso el libro-guion «Prácticas con Power BI y Power Query, Pentaho y Mondrian»

---

## 0 · Tabla rápida de contenidos

| Fase    | Carpeta        | Herramienta                    | Qué se hace                                                           |
| ------- | -------------- | ------------------------------ | --------------------------------------------------------------------- |
| **I**   | `01-datos/`    | Scripts Python ⇢ CSV / XLSX    | Descarga del Padrón municipal (INE) + datos INE/CNIG comunes.         |
|         | `02-diseno/`   | Draw\.io + Markdown            | Diseño conceptual & lógico (estrella ROLAP).                          |
| **II**  | `03-power-bi/` | Power BI Desktop + Power Query | Importación, transformación, modelo, jerarquías y visuales.           |
| **III** | `04-pentaho/`  | Pentaho PDI (Spoon)            | Job ETL ⇢ MySQL staging → DW. Transformaciones de hechos/dimensiones. |
| **IV**  | `05-mondrian/` | Mondrian 4 + BA Server         | Definición del esquema XML, cubo OLAP y consultas MDX (Saiku).        |
| **doc** | `docs/`        | PDF + capturas                 | Memoria con capturas y explicaciones.                                 |

---

## 1 · Caso práctico y datos

1. **Fuente principal:** Padrón municipal (INE) para tu provincia asignada (1996–último año). Se descarga en **CSV** y **XLSX**.
2. **Datos complementarios:**

   * `cod-habitantes.csv` – intervalos de población.
   * `municipios.csv` – capital, comarca agraria, CCAA, altitud y superficie.
3. **Granularidad básica:** *municipio × año*.
4. **Medidas base:** `hombres`, `mujeres`; derivadas: `habitantes`, `densidad_ha`, `densidad_km2`.
5. **Dimensiones iniciales:** **Dónde** (Municipio → Comarca → Provincia) y **Cuándo** (Año → Decenio).   fileciteturn6file0

---

## 2 · Diseño multidimensional

El capítulo 1 del guion guía el paso desde los datos brutos al **diseño conceptual** (fig. 1.7) y luego al **diseño lógico** en estrella (fig. 1.8).

* **Hechos:** tabla `padron_hechos` con PK compuesta `(id_tiempo, id_municipio)` y medidas numéricas.
* **Dimensiones:** `dim_tiempo`, `dim_municipio`, más pseudo‑dimensiones “nivel\_habitantes”, “nivel\_altitud” y “nivel\_superficie”.

> Los scripts SQL de creación se encuentran en `02-diseno/star_schema.sql`.

---

## 3 · Power BI + Power Query (`03-power-bi/`)

### 3.1 Importación

1. **CSV plano**: Inicio → Datos → Obtener datos → Texto/CSV.
2. **Excel (tabla dinámica)**: Transformar datos ⇢ Power Query Editor.

### 3.2 Transformaciones clave

| Paso                   | Operación                                 | Power Query menu                |
| ---------------------- | ----------------------------------------- | ------------------------------- |
| Eliminar cabecera/pie  | `Quitar filas superiores / inferiores`    | Inicio → Reducir filas          |
| Rellenar códigos       | `Rellenar ↓`                              | Transformar → Cualquier columna |
| Anular dinamización    | `Despivot Other Columns`                  | Transformar                     |
| Crear medidas          | `Agregar columna → Columna personalizada` | Agregar columna                 |
| Columnas condicionales | Tramos de población                       | Agregar columna                 |

Se guardan dos *queries* finales: `hechos_powerbi` y `dim_municipio_powerbi`. Puedes publicar el informe `.pbix` exportado.

---

## 4 · Pentaho PDI (`04-pentaho/`)

### 4.1 Entorno

* Requiere **Java 8+**, **Pentaho Data Integration 9.4** y una BD MySQL/PostgreSQL.
* Archivo `local.properties` con credenciales.

### 4.2 Job ETL (`job_load_dw.kjb`)

1. **`download_files.ktr`** – descarga y descomprime fuentes si no existen.
2. **`staging_load.ktr`** – carga CSV/XLSX → tablas `stg_*`.
3. **`dim_build.ktr`** – genera dimensiones con SK autonumérico.
4. **`fact_build.ktr`** – lookup dims + inserta hechos.
   *Se ejecuta todo con `kitchen.sh -file=job_load_dw.kjb`.*

---

## 5 · Mondrian + BA Server (`05-mondrian/`)

1. Copia `dw_bi.xml` dentro de `${CATALINA_HOME}/webapps/mondrian/WEB-INF/`.
2. Arranca **Pentaho BA Server 9.x**.
3. Abre **Saiku** (o JPivot) y selecciona cubo *PadronCube*.
4. Consulta ejemplos MDX en `queries/ejemplos.mdx`:

   * Población por comarca y año
   * Densidad km² por decenio

---

## 6 · Ejecución rápida (todo en containers)

```bash
# 1. Arrancar MySQL & Pentaho in Docker
$ docker-compose up -d mysql pdi

# 2. Cargar DW
$ docker exec pdi spoon.sh -file=/etl/job_load_dw.kjb -level=Minimal

# 3. Levantar Pentaho BA (Mondrian)
$ docker-compose up -d ba_server
# Navega a http://localhost:8080/ -> Saiku
```

*(docker‑compose.yml incluido en la raíz)*

---

## 7 · Dependencias mínimas

| Software          | Versión probada | Uso                      |
| ----------------- | --------------- | ------------------------ |
| Python            | 3.11            | Descarga INE + helpers   |
| Power BI Desktop  | 2.126           | Modelado y visualización |
| Pentaho PDI       | 9.4             | ETL a DW                 |
| Pentaho BA Server | 9.4             | Motor Mondrian OLAP      |
| MySQL             | 8.0             | Almacén de datos         |

---

## 8 · Licencia y créditos

*Código bajo MIT.*
Datos: © INE & © CNIG (licencia CC‑BY).
Guion y figuras del libro utilizados con fines docentes only.

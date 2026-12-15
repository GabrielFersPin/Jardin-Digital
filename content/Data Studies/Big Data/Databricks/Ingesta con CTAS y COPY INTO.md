---
created: 2026-12-15
modified: 2026-12-15
area: Databricks
tipo_nota: tecnica
status: 🌱 Semilla
nivel-comprension: "❓"
proxima-revision: 2026-12-16
ultima-revision: ""
veces-revisado: 0
intervalo-dias: 1
tiempo-repaso: 10min
prioridad: alta
cards-deck: Databricks
origen: Curso Data Ingestion with Lakeflow Connect
---

# Ingesta con CTAS y COPY INTO

> [!tip] Idea clave
> CTAS crea una tabla a partir de una consulta sobre archivos; `COPY INTO` carga archivos nuevos de forma incremental en una tabla existente.

## Cuándo usar cada opción

### CTAS con `read_files()`

`CREATE TABLE AS SELECT` (CTAS) lee archivos y crea una tabla con el resultado. Es útil para una carga inicial o una tabla derivada de una consulta.

```sql
CREATE TABLE catalogo.bronze.usuarios
AS SELECT *
FROM read_files('/ruta/usuarios/', format => 'parquet');
```

La instrucción crea la tabla; por sí sola no mantiene sincronizada la tabla cuando aparecen archivos nuevos.

### `COPY INTO`

`COPY INTO` carga archivos de una ubicación en una tabla existente. Registra los archivos ya procesados para que las ejecuciones posteriores puedan incorporar archivos nuevos sin volver a cargar los anteriores.

```sql
COPY INTO catalogo.bronze.usuarios
FROM '/ruta/usuarios/'
FILEFORMAT = PARQUET;
```

En el curso se utiliza para ingesta incremental desde almacenamiento de objetos hacia tablas de Unity Catalog. Para una ingesta continua y escalable de archivos, compara este patrón con [[Auto Loader y tablas de streaming]].

## Decisión rápida

- **Crear una tabla desde los archivos disponibles ahora**: CTAS con `read_files()`.
- **Añadir periódicamente archivos nuevos a una tabla**: `COPY INTO`.
- **Procesar nuevos archivos como flujo continuo**: Auto Loader.

Antes de ejecutar CTAS, comprueba el esquema y el destino. Para cargas repetibles, define el formato y el esquema de forma explícita cuando la inferencia no sea suficientemente fiable.

## 🎴 Flashcards

¿Qué hace CTAS con `read_files()`?::Crea una tabla a partir de los datos leídos desde archivos mediante una consulta. #card

¿Qué aporta `COPY INTO` frente a una carga inicial con CTAS?::Permite incorporar archivos nuevos a una tabla existente de manera incremental y evita volver a procesar archivos ya cargados. #card

¿CTAS mantiene automáticamente la tabla sincronizada con archivos que lleguen después?::No. CTAS crea la tabla con el resultado de esa ejecución; se necesita otro mecanismo para procesar llegadas posteriores. #card

## 🧩 Conexiones

- [[Data Lakehouse]] — las tablas almacenan datos del lakehouse.
- [[Lectura y escritura de datos]] — comparte los conceptos de formato, ruta y esquema de archivos.
- [[Auto Loader y tablas de streaming]]

## 🧪 Recuperación activa

- [ ] Explicar cuándo elegir CTAS y cuándo `COPY INTO` sin mirar la nota.
- [ ] Describir qué ocurre si se ejecuta de nuevo `COPY INTO` sobre la misma ubicación.
- [ ] Crear una tabla de ejemplo desde archivos Parquet.

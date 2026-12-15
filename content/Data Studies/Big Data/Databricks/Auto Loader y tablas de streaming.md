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

# Auto Loader y tablas de streaming

> [!tip] Idea clave
> Auto Loader detecta y procesa archivos nuevos en almacenamiento en la nube de forma incremental; en SQL puede alimentar una tabla de streaming.

## Cómo encaja en la ingesta

Auto Loader está pensado para incorporar archivos que llegan a una ubicación con el tiempo. En vez de volver a leer todo el conjunto en cada ejecución, mantiene el estado necesario para descubrir y procesar las llegadas nuevas.

En el curso, el patrón SQL combina `CREATE STREAMING TABLE` con `STREAM read_files()`:

```sql
CREATE OR REFRESH STREAMING TABLE catalogo.bronze.eventos
AS SELECT *
FROM STREAM read_files(
  '/ruta/eventos/',
  format => 'json'
);
```

La tabla de streaming expresa una carga incremental. La ejecución y el estado del flujo los gestiona la pipeline declarativa; no es equivalente a ejecutar una lectura batch aislada.

## Auto Loader o `COPY INTO`

- Usa **Auto Loader** para una llegada continua de archivos y una ingesta incremental administrada como streaming.
- Usa **`COPY INTO`** para una carga incremental basada en ejecuciones sobre archivos nuevos.
- Usa **CTAS** para crear una tabla a partir de los archivos disponibles en una lectura.

Las tres opciones pueden leer desde almacenamiento de objetos, pero difieren en cómo se descubren y procesan las nuevas llegadas. Consulta [[Ingesta con CTAS y COPY INTO]] para los patrones batch.

## Qué comprobar en una pipeline

- La ruta y el formato de origen son correctos.
- La tabla de destino y su esquema son los esperados.
- Se han definido opciones de esquema adecuadas para la calidad de los archivos de entrada.
- Los datos que no coinciden con el esquema se pueden investigar mediante [[La columna _rescued_data y los desajustes de esquema]].

## 🎴 Flashcards

¿Para qué se utiliza Auto Loader?::Para detectar y procesar archivos nuevos de forma incremental desde almacenamiento en la nube. #card

¿Qué diferencia principal hay entre una tabla de streaming y una lectura batch?::La tabla de streaming representa un procesamiento incremental de las llegadas, mientras que una lectura batch procesa los datos disponibles para esa ejecución. #card

¿Qué patrón SQL del curso combina Auto Loader con una tabla de streaming?::`CREATE STREAMING TABLE` con `STREAM read_files(...)`. #card

## 🧩 Conexiones

- [[Spark]]
- [[Data Lakehouse]]
- [[Ingesta con CTAS y COPY INTO]]
- [[La columna _rescued_data y los desajustes de esquema]]

## 🧪 Recuperación activa

- [ ] Escribir de memoria la forma general de una tabla de streaming que lee JSON.
- [ ] Explicar cuándo elegir Auto Loader en lugar de `COPY INTO`.
- [ ] Identificar qué revisar si la pipeline no incorpora los archivos esperados.

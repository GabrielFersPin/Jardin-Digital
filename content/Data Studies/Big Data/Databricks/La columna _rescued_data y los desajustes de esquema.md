---
created: 2026-12-15
modified: 2026-12-15
area: Databricks
tipo_nota: tecnica
status: 🌱 Semilla
nivel-comprension: "❓"
proxima-revision: 2026-12-17
ultima-revision: ""
veces-revisado: 0
intervalo-dias: 1
tiempo-repaso: 10min
prioridad: alta
cards-deck: Databricks
origen: Curso Data Ingestion with Lakeflow Connect
---

# La columna _rescued_data y los desajustes de esquema

> [!tip] Idea clave
> `_rescued_data` conserva como JSON información de entrada que no pudo asignarse correctamente al esquema esperado, para poder inspeccionarla en vez de perderla silenciosamente.

## Por qué aparece

Durante la ingesta, una fila puede contener campos ausentes, adicionales o incompatibles con el esquema definido. La columna de datos rescatados conserva los datos que no encajan para que puedan diagnosticarse y tratarse después.

El curso la presenta en patrones con `read_files()`, `spark.read` y Auto Loader. El contenido rescatado se representa como una cadena JSON en `_rescued_data`.

## Ejemplo con PySpark

Al leer CSV, se puede definir un esquema conocido y habilitar la columna de rescate:

```python
df = (
    spark.read
    .format("csv")
    .option("header", "true")
    .option("rescuedDataColumn", "_rescued_data")
    .schema(esquema)
    .load("/ruta/clientes/")
)
```

El nombre de la opción y el soporte concreto dependen del lector utilizado. En SQL, revisa las opciones de `read_files()` de la versión y el formato del curso.

## Qué hacer con los datos rescatados

1. Inspeccionar `_rescued_data` para identificar los campos y valores que no encajaron.
2. Determinar si el problema está en el esquema declarado, en la calidad de origen o en un cambio legítimo del formato.
3. Corregir el esquema o la transformación y decidir cómo volver a procesar los registros.

Rescatar datos **no significa que el esquema de destino se actualice automáticamente**. Es una forma de preservarlos para poder investigar el desajuste. No confundas el rescate con la evolución automática del esquema.

## 🎴 Flashcards

¿Qué guarda `_rescued_data`?::Datos de entrada que no pudieron asignarse correctamente al esquema esperado, serializados como JSON. #card

¿La columna `_rescued_data` corrige el esquema de destino?::No. Conserva los datos no conformes para inspección; el esquema o el procesamiento se deben revisar aparte. #card

¿Qué pasos seguirías ante un valor inesperado en `_rescued_data`?::Inspeccionar el valor, identificar la causa del desajuste y corregir el esquema o la transformación antes de reprocesar si corresponde. #card

## 🧩 Conexiones

- [[Auto Loader y tablas de streaming]]
- [[Ingesta con CTAS y COPY INTO]]
- [[Lectura y escritura de datos]]

## 🧪 Recuperación activa

- [ ] Explicar con un ejemplo cómo un campo de entrada puede acabar en `_rescued_data`.
- [ ] Diferenciar rescatar datos de evolucionar el esquema.
- [ ] Explicar cómo investigarías un aumento repentino de valores rescatados.

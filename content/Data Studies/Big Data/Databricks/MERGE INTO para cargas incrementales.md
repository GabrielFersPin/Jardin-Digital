---
created: 2026-12-15
modified: 2026-12-15
area: Databricks
tipo_nota: tecnica
status: 🌱 Semilla
nivel-comprension: "❓"
proxima-revision: 2026-12-18
ultima-revision: ""
veces-revisado: 0
intervalo-dias: 1
tiempo-repaso: 15min
prioridad: alta
cards-deck: Databricks
origen: Curso Data Ingestion with Lakeflow Connect
---

# MERGE INTO para cargas incrementales

> [!tip] Idea clave
> `MERGE INTO` compara una fuente con una tabla Delta de destino y permite actualizar filas coincidentes e insertar las que todavía no existen.

## Patrón de upsert

Un *upsert* combina actualización e inserción. La condición `ON` relaciona las filas —normalmente mediante una clave— y las cláusulas determinan qué hacer con las coincidencias:

```sql
MERGE INTO catalogo.bronze.usuarios AS destino
USING actualizaciones AS origen
ON destino.id = origen.id
WHEN MATCHED THEN
  UPDATE SET
    nombre = origen.nombre,
    estado = origen.estado
WHEN NOT MATCHED THEN
  INSERT (id, nombre, estado)
  VALUES (origen.id, origen.nombre, origen.estado);
```

La tabla de destino debe ser Delta. Si la fuente contiene varias filas para la misma clave, resuelve los duplicados antes del `MERGE` para evitar actualizaciones ambiguas.

## Borrados y esquema

`MERGE INTO` también admite cláusulas condicionales para eliminar filas, cuando ese comportamiento forma parte de la lógica requerida. Define la condición explícitamente: un borrado accidental en una carga incremental puede eliminar datos válidos.

La **imposición del esquema** valida la compatibilidad de los datos con el destino. La **evolución del esquema** permite incorporar cambios de esquema bajo las opciones compatibles. No son lo mismo, y la evolución no debe darse por supuesta: habilítala deliberadamente cuando corresponda.

## Cuándo elegirlo

- Usa `MERGE INTO` cuando necesitas aplicar cambios de una fuente a una tabla Delta existente mediante una clave.
- Para una carga de archivos nuevos sin actualizar filas existentes, considera [[Ingesta con CTAS y COPY INTO]].
- Para ingestión continua de archivos, compara con [[Auto Loader y tablas de streaming]].

## 🎴 Flashcards

¿Qué hace `MERGE INTO` con filas coincidentes y no coincidentes?::Puede actualizar las filas coincidentes e insertar las no coincidentes, según las cláusulas definidas. #card

¿Qué formato debe tener la tabla de destino del ejemplo del curso?::Delta. #card

¿Imposición del esquema y evolución del esquema son equivalentes?::No. La imposición valida compatibilidad; la evolución permite cambios compatibles si se configura de forma deliberada. #card

## 🧩 Conexiones

- [[Data Lakehouse]]
- [[Ingesta con CTAS y COPY INTO]]
- [[Auto Loader y tablas de streaming]]

## 🧪 Recuperación activa

- [ ] Explicar el papel de la condición `ON` en un `MERGE`.
- [ ] Escribir un ejemplo con actualización e inserción para una clave `id`.
- [ ] Explicar por qué conviene deduplicar la fuente antes de fusionarla.

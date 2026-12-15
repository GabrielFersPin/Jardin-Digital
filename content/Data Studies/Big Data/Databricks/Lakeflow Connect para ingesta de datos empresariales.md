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

# Lakeflow Connect para ingesta de datos empresariales

> [!tip] Idea clave
> Lakeflow Connect ofrece conectores administrados para llevar datos de fuentes empresariales —como bases de datos y aplicaciones SaaS— al lakehouse y a Unity Catalog.

## Cuándo utilizarlo

La ingesta desde bases de datos empresariales o aplicaciones SaaS no es igual que leer archivos de un almacenamiento de objetos. Lakeflow Connect proporciona conectores administrados y una configuración guiada para crear pipelines de ingesta desde las fuentes compatibles.

El flujo general es:

1. Elegir un conector disponible para la fuente.
2. Configurar la conexión y seleccionar los datos que se desean sincronizar.
3. Elegir el catálogo y el esquema de Unity Catalog de destino.
4. Ejecutar y supervisar la pipeline de ingesta.

La disponibilidad y las capacidades dependen del conector y de la fuente concretos; no todos los sistemas tienen necesariamente el mismo soporte.

## Lakeflow Connect y Partner Connect

- **Lakeflow Connect**: conectores administrados por Databricks para fuentes compatibles.
- **Partner Connect**: alternativa para explorar integraciones de socios, incluida la conexión con fuentes que no tengan un conector administrado nativo adecuado.

Frente a [[Auto Loader y tablas de streaming]], que se centra en archivos que llegan al almacenamiento en la nube, Lakeflow Connect se orienta a integrar fuentes empresariales.

## 🎴 Flashcards

¿Qué tipo de fuentes aborda Lakeflow Connect?::Fuentes empresariales, como bases de datos y aplicaciones SaaS compatibles. #card

¿Qué información de destino se configura al crear una pipeline de ingesta empresarial?::El catálogo y el esquema de Unity Catalog donde se sincronizan los datos. #card

¿Cuándo considerar Partner Connect?::Cuando se exploran integraciones de socios o una fuente no tiene un conector administrado nativo adecuado. #card

## 🧩 Conexiones

- [[Databricks]]
- [[Data Lakehouse]]
- [[Auto Loader y tablas de streaming]]

## 🧪 Recuperación activa

- [ ] Explicar por qué la ingesta desde SaaS no es el mismo problema que leer archivos de un bucket.
- [ ] Describir el flujo desde la selección del conector hasta la tabla de Unity Catalog.
- [ ] Comparar Lakeflow Connect con Partner Connect.

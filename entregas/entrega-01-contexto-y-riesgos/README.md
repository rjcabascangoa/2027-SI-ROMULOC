# Entrega 01 — Contexto organizacional, fundamentos y gestión de riesgos

> **Estado:** **Completada en Markdown** (pendiente completar datos personales/periodo de portada si aplica y grabar el video).  
> **Organización:** Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (**GADIPMC**), Pichincha, Ecuador.  
> **Fuentes públicas:** Portal oficial `https://municipiocayambe.gob.ec/` y LOTAIP noviembre 2026 (`https://transparencia.dpe.gob.ec/entidades/973`).  
> **Cobertura de la guía:** Actividades **1, 2 y 3**.

## Objetivo de esta etapa

Caracterizar el entorno real del GADIP Municipio de Cayambe a partir de fuentes públicas oficiales (sin escaneos ni pruebas activas), modelar académicamente su infraestructura interna bajo un escenario realista de **bajo presupuesto y escasos controles iniciales**, aplicar fundamentos y estándares (ISO/IEC 27001/27002:2022, NIST CSF 2.0, ISO/IEC 27005:2022, EGSI v3.0, LOPDP y LOTAIP) y elaborar la matriz básica de riesgos priorizada.

---

## Actividades de la guía cubiertas

### Actividad 1 — Caracterización del entorno organizacional y activos de información
- [x] **1.1** Selección del entorno organizacional (GADIP Municipio de Cayambe + escenario interno modelado).
- [x] **1.2** Contexto general: 433 servidores/trabajadores en 2 sedes, 20 áreas, 8 técnicos TIC, servicios observados y brecha de cobro presencial.
- [x] **1.3** Identificación de 16 activos de información en todas las categorías de la guía.
- [x] **1.4** Clasificación por confidencialidad, integridad y disponibilidad (10 críticos, 5 altos, 1 medio).
- [x] **1.5** Diagrama general del entorno tecnológico en Mermaid.

### Actividad 2 — Análisis de fundamentos, modelos y estándares de seguridad informática
- [x] **2.1** Aplicación de los 8 conceptos básicos de seguridad al escenario municipal.
- [x] **2.2** Relación con ISO/IEC 27001/27002:2022, NIST CSF 2.0, ISO/IEC 27005:2022, EGSI v3.0, LOPDP y LOTAIP.
- [x] **2.3** Medidas físicas y lógicas estándar viables con presupuesto limitado.
- [x] **2.4** Tabla de 12 pares activo–amenaza–vulnerabilidad–impacto–control recomendado (`C-01` a `C-12`).

### Actividad 3 — Gestión del riesgo, amenazas y vulnerabilidades
- [x] **3.1** Identificación de las 11 amenazas internas y externas aplicadas al municipio.
- [x] **3.2** Caracterización de los 7 perfiles de atacantes.
- [x] **3.3** Matriz básica de riesgos 5 × 5 (`R-01` a `R-14`) con mapa de calor.
- [x] **3.4** Priorización de riesgos (3 críticos inmediatos, 7 altos prioritarios y 4 medios/bajos).

---

## Archivos generados en esta entrega

### Documento de avance (`documento-avance/`)
- [`ENTREGA-01-COMPLETA.md`](documento-avance/ENTREGA-01-COMPLETA.md) — **Consolidado único** listo para revisar o trasladar al formato UEA.
- [`00-resumen-y-ficha.md`](documento-avance/00-resumen-y-ficha.md) — Ficha técnica, alcance ético y metodología realista.
- [`01-introduccion-marco-teorico.md`](documento-avance/01-introduccion-marco-teorico.md) — Introducción y marco teórico con citas ≤ 5 años.
- [`02-actividad-1-contexto-y-activos.md`](documento-avance/02-actividad-1-contexto-y-activos.md) — Desarrollo Actividad 1.
- [`03-actividad-2-fundamentos-y-estandares.md`](documento-avance/03-actividad-2-fundamentos-y-estandares.md) — Desarrollo Actividad 2.
- [`04-actividad-3-gestion-de-riesgos.md`](documento-avance/04-actividad-3-gestion-de-riesgos.md) — Desarrollo Actividad 3.
- [`05-resultados-conclusiones-y-bibliografia.md`](documento-avance/05-resultados-conclusiones-y-bibliografia.md) — Resultados, conclusiones y bibliografía APA 7.

### Guion y diapositivas
- [`guion-video/guion-video-entrega-01.md`](guion-video/guion-video-entrega-01.md) — Guion cronometrado de 5–6 minutos.
- [`diapositivas/diapositivas-entrega-01.md`](diapositivas/diapositivas-entrega-01.md) — 12 láminas en Markdown (compatible con Marp y fácil de pasar a PowerPoint/Canva).

### Evidencias (`evidencias/`)
- [`01-inventario-activos.md`](evidencias/01-inventario-activos.md) — Inventario y clasificación CIA de 16 activos.
- [`02-diagrama-entorno-tecnologico.md`](evidencias/02-diagrama-entorno-tecnologico.md) — Diagrama general en Mermaid.
- [`03-tabla-activo-amenaza-control.md`](evidencias/03-tabla-activo-amenaza-control.md) — Tabla 2.4 de controles estándar.
- [`04-matriz-de-riesgos.md`](evidencias/04-matriz-de-riesgos.md) — Matriz 5 × 5, mapa de calor y priorización.
- [`05-registro-fuentes-publicas.md`](evidencias/05-registro-fuentes-publicas.md) — URLs exactas de DPE nov. 2026 y portal municipal.

## Lo que queda listo para la Entrega 02

- Contexto del GADIPMC cerrado sobre datos reales de noviembre 2026 y escenario de presupuesto ajustado.
- Definido el módulo a simular en entorno controlado para la Entrega 02: aplicación web de consultas/teletrámites inspirada en `impuestos.gadipmc.gob.ec` y su base de datos catastral/tributaria.

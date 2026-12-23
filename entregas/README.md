# Plan de entregas parciales e incrementales

El desarrollo de la **Guía de Prácticas #01** (`UEA-L-UFPTI-015`) se organiza en **4 entregas parciales e incrementales**. Cada entrega construye sobre los resultados de la anterior hasta conformar el informe final, la presentación y el video requeridos al cierre de la semana 16.

> **Estado actual:** **Entrega 01 completada en Markdown** sobre el **GADIP Municipio de Cayambe** (corte LOTAIP noviembre 2026). Pendiente grabar el video de la Entrega 01 y continuar con la Entrega 02.

---

## Resumen de etapas

| Entrega | Carpeta | Actividades de la guía | Enfoque principal | Referencia temporal |
| :---: | :--- | :--- | :--- | :---: |
| **01** | [`entrega-01-contexto-y-riesgos/`](entrega-01-contexto-y-riesgos/) | Actividades **1, 2 y 3** | Caracterización de la organización, activos, fundamentos/estándares y gestión de riesgos | Semanas 1–4 *(referencial)* |
| **02** | [`entrega-02-seguridad-web-y-bd/`](entrega-02-seguridad-web-y-bd/) | Actividades **4 y 5** | Seguridad en aplicación web (OWASP) y seguridad en bases de datos | Semanas 5–8 *(referencial)* |
| **03** | [`entrega-03-redes-y-monitoreo/`](entrega-03-redes-y-monitoreo/) | Actividades **6 y 7** | Seguridad en redes LAN e inalámbricas, análisis de tráfico y monitoreo/logs | Semanas 9–12 *(referencial)* |
| **04** | [`entrega-04-propuesta-y-entrega-final/`](entrega-04-propuesta-y-entrega-final/) | Actividades **8 y 9** | Propuesta integral consolidada, informe final UEA, diapositivas y video (10–15 min) | Semanas 13–16 *(entrega final)* |

*(Nota: los rangos de semanas son referenciales; la guía oficial establece el desarrollo entre las semanas 1 y 15, y la entrega final al concluir la semana 16.)*

---

## Estructura estándar de cada entrega

Cada carpeta de entrega contiene las mismas 4 subcarpetas para mantener el proyecto ordenado:

```text
entrega-XX-.../
├── documento-avance/   # Documento escrito de avance de la etapa (en la 04: informe final UEA)
├── guion-video/        # Guion estructurado para grabar el video de presentación de la etapa
├── diapositivas/       # Diapositivas de apoyo visual para exponer mientras se presenta
├── evidencias/         # Diagramas, tablas, matrices, scripts, simulaciones y capturas
└── README.md           # Alcance, tareas e insumos de esa entrega
```

## Cómo funciona el enfoque incremental

1. **Entrega 01** establece la base: la organización elegida, sus usuarios, áreas, activos, estándares aplicables y matriz de riesgos.
2. **Entrega 02** toma esos activos y riesgos para aterrizarlos en una **aplicación web** y una **base de datos** concretas del escenario.
3. **Entrega 03** integra la aplicación web y la base de datos dentro de la **red LAN e inalámbrica**, agregando simulación, tráfico y monitoreo.
4. **Entrega 04** consolida todo lo producido en las entregas 01–03 en la **propuesta integral**, el **informe final en formato UEA**, las **diapositivas finales** y el **video de 10 a 15 minutos**.

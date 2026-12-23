# Ficha y alcance — Documento de Avance #01

| Campo | Detalle |
| :--- | :--- |
| **Institución académica** | Universidad Estatal Amazónica (UEA) |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 — Entrega parcial 01 (Actividades 1, 2 y 3) |
| **Periodo académico** | *[Completar según matrícula]* |
| **Modalidad / Integrantes** | *[Individual / Grupal (máx. 3) — Completar nombres]* |
| **Organización analizada** | Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (**GADIPMC**) |
| **Ubicación** | Cantón Cayambe, Provincia de Pichincha, Ecuador |
| **Fuentes públicas base** | Portal oficial `https://municipiocayambe.gob.ec/` y Portal Nacional de Transparencia DPE (`https://transparencia.dpe.gob.ec/entidades/973`, corte **noviembre 2026**) |
| **Fecha de elaboración** | 23 de diciembre de 2026 |

---

## Alcance ético y metodológico

1. **Cero escaneo ni intrusión:** El GADIPMC es una institución pública real. Bajo principios éticos, académicos y legales, **no se realizó ni se realizará ningún escaneo de puertos, análisis activo de vulnerabilidades ni intento de acceso sobre sus servidores o sistemas reales**.
2. **Fuentes públicas pasivas:** La caracterización organizacional, sedes, direcciones, conteo de usuarios (433 funcionarios) y listado de portales proviene únicamente de navegación pública normal y de los datos abiertos LOTAIP de **noviembre de 2026**.
3. **Escenario interno realista (bajo presupuesto y controles escasos):** Como la arquitectura interna no es pública, se modela académicamente una realidad habitual de municipios pequeños: **bajo presupuesto e inversión limitada en ciberseguridad** (reflejado en 0 adquisiciones de TI en el Numeral 8 de nov. 2026 y 8 técnicos TIC para 433 funcionarios), con **controles estándar mínimos** (red plana, router básico, respaldos locales manuales, sin WAF/EDR/SIEM). Las mejoras propuestas se enfocan en **controles estándar, viables y de bajo costo**.
4. **Brecha digital observada:** Aunque el municipio ofrece consultas en línea (impuestos, avalúos, IRM/ICUS y teletrámites), **no dispone de cobro de impuestos por medios digitales** (la tarjeta de recaudación bancaria en portada carece de enlace funcional), lo que obliga a los ciudadanos a desplazarse presencialmente a ventanillas para pagar.
5. **Privacidad (LOPDP):** No se incluyen nombres ni remuneraciones individuales de servidores públicos; todo análisis laboral se expresa por cargos, unidades y totales agregados.

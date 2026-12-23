# Guion de video — Entrega 01 (Avance parcial: Actividades 1, 2 y 3)

**Duración objetivo:** 5 a 6 minutos  
**Formato sugerido:** Grabación de pantalla mostrando las diapositivas (`../diapositivas/diapositivas-entrega-01.md`) y el diagrama Mermaid en el repositorio.

---

## Distribución de tiempos

| Bloque | Tiempo | Qué mostrar en pantalla | Objetivo |
| :--- | :---: | :--- | :--- |
| 1. Apertura y alcance ético | 0:00 – 0:45 | Láminas 1 y 2 | Presentar proyecto, entidad y declaración ética (cero escaneos) |
| 2. Contexto real del GADIPMC | 0:45 – 1:50 | Láminas 3 y 4 | Mostrar datos LOTAIP nov. 2026 y brecha de cobro presencial |
| 3. Activos y diagrama realista | 1:50 – 3:05 | Láminas 5 y 6 + Mermaid | Explicar los 16 activos y la infraestructura con presupuesto ajustado |
| 4. Estándares y controles estándar | 3:05 – 4:05 | Láminas 7 y 8 | Vincular ISO 27001/27002, NIST, EGSI/LOPDP y controles viables |
| 5. Amenazas, matriz y priorización | 4:05 – 5:15 | Láminas 9 y 10 | Explicar riesgos críticos (`R-01` a `R-03`) y rotación 23,3% (`R-11`) |
| 6. Cierre y enlace a Entrega 02 | 5:15 – 5:45 | Láminas 11 y 12 | Conclusiones y qué sigue en la Entrega 02 (Web y BD) |

---

## Guion escena por escena

### Escena 1 — Apertura y alcance ético (0:00 – 0:45)
- **Pantalla:** Lámina 1 (Portada) → Lámina 2 (Alcance y ética).
- **Locución:**
  > *"Saludos. Este es el primer avance de la Guía de Prácticas #01 de Seguridad Informática de la Universidad Estatal Amazónica. Para este proyecto seleccioné como escenario al Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe, en Pichincha. Antes de iniciar, aclaro que todo el análisis se basa únicamente en información pública oficial y modelado académico: no se realizó ningún escaneo ni prueba activa sobre los sistemas reales del municipio."*

### Escena 2 — Contexto organizacional LOTAIP nov. 2026 (0:45 – 1:50)
- **Pantalla:** Lámina 3 (Datos reales nov. 2026) → Lámina 4 (Servicios digitales y brecha).
- **Locución:**
  > *"A partir del portal de transparencia LOTAIP con corte a noviembre de 2026 y la web institucional `municipiocayambe.gob.ec`, se verificó que el municipio cuenta con 433 servidores y trabajadores distribuidos en dos sedes físicas: la matriz en Terán y Sucre con 347 funcionarios, y Rocafuerte y Bolívar con 86. En la estructura orgánica existen 20 direcciones y unidades, pero la Dirección de TIC tiene solo 8 personas, lo que representa aproximadamente 1 técnico por cada 54 usuarios, y en noviembre de 2026 no registró contrataciones de TI.*
  > *Respecto a servicios digitales, la ciudadanía puede consultar impuestos, avalúos e IRM/ICUS en `impuestos.gadipmc.gob.ec`, además de usar teletrámites y el sistema documental interno `sisdoc.gadipmc.gob.ec`. Sin embargo, no existe un cobro de impuestos completamente en línea, lo que obliga a los contribuyentes a desplazarse presencialmente para pagar."*

### Escena 3 — Activos e infraestructura realista (1:50 – 3:05)
- **Pantalla:** Lámina 5 (Inventario CIA) → Lámina 6 (Diagrama Mermaid del entorno).
- **Locución:**
  > *"Se identificaron 16 activos de información valorados en confidencialidad, integridad y disponibilidad: 10 críticos, 5 altos y 1 medio. Como la red interna no es pública, modelamos un escenario realista de municipio pequeño con bajo presupuesto y controles escasos: un router de borde básico sin WAF ni SIEM, una red LAN plana sin segmentación VLAN estricta, Wi-Fi WPA2 con contraseña compartida, antivirus estándar sin EDR y respaldos locales manuales en la misma red. En el diagrama también señalamos detalles observados en navegación normal, como un enlace externo en HTTP sin cifrar y mantenimiento reactivo del portal WordPress."*

### Escena 4 — Fundamentos, estándares y controles viables (3:05 – 4:05)
- **Pantalla:** Lámina 7 (Estándares y normativa) → Lámina 8 (Controles estándar de bajo costo).
- **Locución:**
  > *"El análisis aplica los ocho principios de seguridad —confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad— alineados con ISO/IEC 27001 y 27002:2022, NIST CSF 2.0, ISO 27005 y el marco ecuatoriano vigente: EGSI v3.0, LOPDP y LOTAIP. En lugar de proponer equipos costosos fuera del alcance municipal, se plantean 12 controles estándar de bajo costo: activar MFA gratuito en correo y paneles, automatizar respaldos en disco desconectado, crear VLANs en los switches existentes, aplicar mínimo privilegio en bases de datos y usar consultas preparadas."*

### Escena 5 — Gestión de riesgos y priorización (4:05 – 5:15)
- **Pantalla:** Lámina 9 (Amenazas y atacantes) → Lámina 10 (Matriz de riesgos 5×5 y top críticos).
- **Locución:**
  > *"Evaluamos las 11 amenazas y los 7 perfiles de atacantes en una matriz 5 por 5 con 14 riesgos. Los 3 riesgos críticos de atención inmediata son: `R-01`, phishing y robo de credenciales sobre cuentas `@gadipmc.gob.ec`; `R-02`, malware o ransomware con pérdida de información por respaldos en la misma red; y `R-03`, ataques web o a la base de datos de impuestos y catastro. Además, el análisis de LOTAIP reveló que el 23,3% del personal —101 de 433 puestos— tiene contratos temporales o provisionales, lo que convierte la baja oportuna de cuentas en un control indispensable (`R-11`)."*

### Escena 6 — Cierre y paso a Entrega 02 (5:15 – 5:45)
- **Pantalla:** Lámina 11 (Conclusiones) → Lámina 12 (Siguiente etapa).
- **Locución:**
  > *"En conclusión, los mayores riesgos en un municipio pequeño provienen de controles básicos ausentes que pueden mitigarse con medidas estándar y gratuitas. Con esta base cerrada, en la Entrega 02 diseñaremos y evaluaremos en un entorno controlado un sistema web tipo teletrámites y su base de datos catastral aplicando buenas prácticas de desarrollo seguro. Muchas gracias."*

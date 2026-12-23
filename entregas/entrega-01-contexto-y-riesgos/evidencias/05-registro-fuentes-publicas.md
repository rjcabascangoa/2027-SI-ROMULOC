# Evidencia 05 — Registro de fuentes públicas consultadas

**Fecha de consulta:** 23 de diciembre de 2026  
**Modalidad de recolección:** Navegación pasiva y pública únicamente (sin inicio de sesión, sin envío de formularios, sin escaneos ni pruebas activas).  
**Política de privacidad aplicada:** No se copiaron ni publicaron nombres individuales de servidores públicos, números de cédula, correos personales ni salarios individuales provenientes de los distributivos.

---

## 1. Portal Nacional de Transparencia — Defensoría del Pueblo (DPE)

- **Página principal de la entidad:** `https://transparencia.dpe.gob.ec/entidades/973`
- **ID entidad:** `973` | **Slug:** `GADIYPDMDC-d3lx` | **RUC:** `1760003680001`
- **Corte disponible 2026:** enero a **noviembre 2026** (11 meses publicados; diciembre 2026 figura como no publicado al 23/12/2026).
- **Numerales aprobados en noviembre 2026:** 26 numerales en formato `.csv`, publicados entre el **11/12/2026** y el **15/12/2026**.

| Fuente / Numeral (Nov. 2026) | Dato utilizado en la Entrega 01 | URL pública exacta |
| :--- | :--- | :--- |
| API ficha de entidad | Nombre oficial, RUC, dirección, datos de cabecera | `https://transparencia.dpe.gob.ec/backend/v1/admin/public/establishment/973` |
| API listado activo nov. 2026 | Verificación de 26 numerales y fechas de publicación | `https://transparencia.dpe.gob.ec/backend/v1/transparency/transparency/active/public?month=11&year=2026&establishment_id=973` |
| **Numeral 1.1** — Estructura orgánica | 43 filas; órganos, direcciones sustantivas, asesoría (2 unidades internas TIC) y apoyo | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%201.1/2026/11/1.Conjunto%20de%20datos.csv` |
| **Numeral 1.2** — Base legal | 23 registros normativos (incluye LOSNCP y reglamento) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%201.2/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 2** — Directorio / distributivo | Conteo total (433), distribución por 2 sedes (347/86), por unidad (TIC: 8), dominio `@gadipmc.gob.ec` (430/433) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%202/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 3** — Remuneraciones | Solo conteo por régimen laboral (215 CT, 215 LOSEP, 3 LOCS = 433) y rotación temporal (23,3%) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%203/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 5-22** — Servicios y trámites | 35 filas; enlaces a `impuestos.gadipmc.gob.ec`, `sisdoc.gadipmc.gob.ec` y Contraloría | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%205-22/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 8** — Contratación pública | 2 registros en nov. 2026 (0 coincidencias con términos de TI/software/conectividad) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%208/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 10** — Planes y programas | 1 registro (0 coincidencias con TI/software/conectividad) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%2010/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 14** — Responsables de acceso | Confirmación de canales institucionales y teléfonos (`22360052`) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%2014/2026/11/Conjunto%20de%20datos.csv` |
| **Numeral 20** — Activos de información | 5 registros (PDOT/PUGS, POA 2026, Plan CNE, Ordenanza Participación, Presupuestos Participativos 2026) | `https://transparencia.dpe.gob.ec/backend/v1/transparency/media/transparencia/1760003680001/Numeral%2020/2026/11/Conjunto%20de%20datos.csv` |

*Documentos PDF 2026 enlazados desde Numeral 20:*
- `https://municipiocayambe.gob.ec/images/ley_transparencia/Ordenanzas/2026/Ordnz_sustitutiva_a_la_ordenanza_codificada_contiene_pdot_reforma_adecua_el_pugs_.pdf`
- `https://municipiocayambe.gob.ec/images/ley_transparencia/LOTAIP/2026/DOCS/plan_operativo_anual_gadipmc_2026.pdf`
- `https://municipiocayambe.gob.ec/images/ley_transparencia/LOTAIP/2026/DOCS/presupuesto_participativo_gadipmc_2026.pdf`

---

## 2. Sitio web oficial del GADIP Municipio de Cayambe

| Sección / Portal | URL pública observada | Notas pasivas de observación |
| :--- | :--- | :--- |
| Portada principal | `https://municipiocayambe.gob.ec/` | WordPress + Divi 4.27.0; último boletín visible `Sep 22, 2026`; shortcode sin interpretar en bloque de enlaces |
| Institución | `https://municipiocayambe.gob.ec/institucion/` | Autoridades, Concejo 2023–2027, misión y visión |
| Transparencia | `https://municipiocayambe.gob.ec/transparencia-3/` | Enlaces a LOTAIP, ordenanzas, resoluciones, compras, rendición; aún enlaza `PAC 2025` |
| Contáctanos | `https://municipiocayambe.gob.ec/contactanos/` | Av. Terán y C. Sucre, `(02) 236-1591` / `236-0052`, `info@gadipmc.gob.ec`, WhatsApp Joinchat `+593 99 632 9084` |
| LOTAIP institucional | `https://lotaip.municipiocayambe.gob.ec/` | HTTPS activo |
| Consulta de Impuestos | `https://impuestos.gadipmc.gob.ec/Virtual/DetalleImp.php` | HTTPS activo |
| Consulta de Avalúos | `https://impuestos.gadipmc.gob.ec/Avaluo/index.php` | HTTPS activo |
| IRM / ICUS en Línea | `https://impuestos.gadipmc.gob.ec/` | HTTPS activo |
| Teletrámites (Login) | `https://impuestos.gadipmc.gob.ec/Virtual/Login.php` | Referenciado también en Numeral 5-22 |
| Sistema Documental | `https://sisdoc.gadipmc.gob.ec` | Referenciado en Numeral 5-22 (no enlazado en portada) |
| Registro de la Propiedad | `https://www.rpcayambe.gob.ec/site/` | Entidad vinculada, HTTPS activo |
| Cayambe Turismo | `https://cayambeturismo.gob.ec/` | Portal vinculado, HTTPS activo |
| Contraloría (externo) | `https://servicios.contraloria.gob.ec:4443/cge_arquitecturaexterna_web/WFInicio.aspx?apl=2` | Referenciado en Numeral 5-22 |
| Geoportal Sigtierras (externo) | `http://geoportal.agricultura.gob.ec/index.php` | Único enlace externo observado en **`http://`** sin cifrar |

## 3. Alcance no inspeccionado

- No se revisó el contenido interno de los numerales `1.3`, `6`, `16`, `18` ni `Art. 24` de noviembre 2026 (no requeridos para el alcance de la Entrega 01).
- No se realizó ningún escaneo de puertos, análisis activo de vulnerabilidades ni acceso autenticado a ninguno de los sistemas listados.
- Las capturas/grabaciones de navegación pasiva de esta sesión quedaron almacenadas localmente en los artefactos de la conversación (sin subirse al repositorio por higiene de tamaño).

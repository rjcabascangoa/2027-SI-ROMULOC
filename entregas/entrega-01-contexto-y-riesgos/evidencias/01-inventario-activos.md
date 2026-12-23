# Evidencia 01 — Inventario y clasificación de activos de información

**Organización:** Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (**GADIPMC**)  
**Corte de referencia pública:** LOTAIP noviembre 2026 (`transparencia.dpe.gob.ec/entidades/973`) y portal oficial (`municipiocayambe.gob.ec`), consultados el 23/12/2026.

## Criterios de valoración (escala CIA)

Cada activo se valora en **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)** usando una escala de 1 a 3:

| Nivel | Valor | Significado operativo |
| :---: | :---: | :--- |
| **Bajo** | 1 | Afectación menor; impacto limitado y fácil recuperación |
| **Medio** | 2 | Afectación relevante a procesos internos o atención temporalmente degradada |
| **Alto** | 3 | Afectación grave a datos personales, recaudación, continuidad de servicios públicos u obligaciones legales (LOPDP/LOTAIP/EGSI) |

**Criticidad global** (suma C + I + D, rango 3–9):
- **Crítico:** 8–9
- **Alto:** 6–7
- **Medio:** 4–5
- **Bajo:** 3

> **Nota metodológica:** La columna **Origen** distingue entre activos **Observado (público)** (confirmados en fuentes oficiales) y **Modelado (supuesto académico)** (componentes internos inferidos para fines de diseño y análisis académico, sin realizar pruebas ni escaneos).

---

## Tabla de inventario y clasificación de activos

| ID | Categoría (guía 1.3) | Activo de información | Descripción / alcance en el GADIPMC | Área responsable principal | Origen | C | I | D | Total | Criticidad |
| :---: | :--- | :--- | :--- | :--- | :---: | :-: | :-: | :-: | :-: | :---: |
| **ACT-01** | Información sensible | Datos personales, tributarios y catastrales de ciudadanos | Predios, avalúos, impuestos, exoneraciones, reclamos, registros de contribuyentes y solicitudes de teletrámites (alcance LOPDP) | Avalúos y Catastros / Financiera | Observado (por servicios públicos) | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-02** | Bases de datos | Base de datos tributaria, catastral y de teletrámites | Repositorio relacional que soporta impuestos, avalúos, IRM/ICUS y trámites en línea (`impuestos.gadipmc.gob.ec`) | TIC / Avalúos y Catastros / Financiera | Modelado | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-03** | Aplicaciones web | Sistema tributario y de Teletrámites (`impuestos.gadipmc.gob.ec`) | Módulos `Login.php`, `DetalleImp.php`, `Avaluo/index.php` y emisión IRM/ICUS | TIC / Financiera / Avalúos | Observado | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-04** | Aplicaciones web | Sistema documental interno (`sisdoc.gadipmc.gob.ec`) | Elaboración y despacho de informes y memorandos entre direcciones municipales | TIC / Secretaría General | Observado (Numeral 5-22) | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-05** | Sistemas de autenticación | Control de acceso e identidad institucional (cuentas `@gadipmc.gob.ec` y credenciales de apps) | Autenticación de los 433 funcionarios y usuarios ciudadanos registrados en teletrámites (AD/LDAP/SSO modelado) | TIC / Talento Humano | Mixto (dominio observado; arquitectura modelada) | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-06** | Información sensible | Expedientes administrativos, legales, de nómina y contratación | Contratos, resoluciones, procesos jurídicos, auditoría, talento humano (433 registros LOSEP/Código del Trabajo/LOCS) | Talento Humano / Procuraduría / Financiera | Observado (LOTAIP) | 3 | 3 | 2 | 8 | **Crítico** |
| **ACT-07** | Servidores | Servidores de aplicaciones, bases de datos y virtualización (Data Center matriz) | Hospedaje de servicios internos, aplicaciones web críticas y copias de seguridad en sede Terán S0-54 y Sucre | TIC | Modelado | 2 | 3 | 3 | 8 | **Crítico** |
| **ACT-08** | Redes LAN e inalámbricas | Red LAN cableada y enlaces inter-sede (matriz ↔ Rocafuerte y Bolívar) | Switches, router/firewall perimetral y enlace entre las 2 sedes físicas (347 + 86 funcionarios) | TIC | Mixto (2 sedes observadas; topología modelada) | 2 | 3 | 3 | 8 | **Crítico** |
| **ACT-09** | Servicios en la nube | Correo institucional y servicios web/respaldo externo (`@gadipmc.gob.ec`) | Plataforma de correo corporativo, hosting/DNS de dominios `.gob.ec` y respaldos externos (si aplica) | TIC | Mixto (correo observado; alojamiento modelado) | 3 | 2 | 3 | 8 | **Crítico** |
| **ACT-10** | Aplicaciones web | Portal web institucional (`municipiocayambe.gob.ec`) | Sitio informativo y punto de entrada ciudadano en WordPress + Divi 4.27.0 y plugins visibles | TIC / Comunicación Social | Observado | 1 | 3 | 3 | 7 | **Alto** |
| **ACT-11** | Aplicaciones web | Portal de transparencia LOTAIP (`lotaip.municipiocayambe.gob.ec`) | Publicación mensual de documentos de transparencia activa y rendición de cuentas (replicados en DPE) | TIC / Planificación Estratégica / Comité de Transparencia | Observado | 1 | 3 | 2 | 6 | **Alto** |
| **ACT-12** | Equipos informáticos | Estaciones de trabajo, portátiles e impresoras de red | Equipos asignados a las 20 unidades/direcciones municipales en ambas sedes (433 servidores totales; no todos con PC dedicada) | Administrativa / TIC | Modelado | 2 | 2 | 2 | 6 | **Alto** |
| **ACT-13** | Redes LAN e inalámbricas | Red inalámbrica (Wi-Fi) institucional y de invitados/ciudadana | Puntos de acceso para funcionarios en oficina y eventual conectividad para visitantes/público | TIC | Mixto (`#seccionInternet` visible; diseño Wi-Fi modelado) | 2 | 2 | 2 | 6 | **Alto** |
| **ACT-14** | Bases de datos | Copias de seguridad (backups) locales y externas | Respaldos periódicos de BD tributaria/catastral, SISDOC y configuraciones de red/servidores | TIC | Modelado | 3 | 3 | 2 | 8 | **Crítico** |
| **ACT-15** | Dispositivos móviles | Teléfonos institucionales, WhatsApp de atención (`+593 99 632 9084`) y equipos de campo | Atención ciudadana (Joinchat), trabajo territorial (Obras Públicas, Avalúos, Seguridad Ciudadana, Ambiente) | Comunicación / Áreas operativas | Mixto (WhatsApp observado; flota móvil modelada) | 2 | 2 | 2 | 6 | **Alto** |
| **ACT-16** | Servicios en la nube / externos | Integraciones y enlaces a sistemas externos | Contraloría (`servicios.contraloria.gob.ec:4443`), Geoportal Sigtierras (`http://geoportal.agricultura.gob.ec`), Registro de la Propiedad y Turismo | TIC / Planificación / Administrativa | Observado | 1 | 2 | 2 | 5 | **Medio** |

---

## Resumen cuantitativo de criticidad

| Nivel de criticidad | Cantidad de activos | IDs incluidos |
| :---: | :---: | :--- |
| **Crítico (8–9)** | 10 | `ACT-01` a `ACT-09`, `ACT-14` |
| **Alto (6–7)** | 5 | `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-15` |
| **Medio (4–5)** | 1 | `ACT-16` |
| **Bajo (3)** | 0 | — |
| **Total** | **16** | — |

## Lectura para las siguientes entregas

- **Entrega 02 (Web y BD):** Se recomienda modelar en entorno controlado un módulo equivalente a `ACT-03` (teletrámites/consulta predial) junto con `ACT-02` (BD catastral/trámites/usuarios) y `ACT-05` (autenticación y sesiones).
- **Entrega 03 (Redes y monitoreo):** La topología simulará `ACT-08` (LAN segmentada en VLAN entre las 2 sedes), `ACT-13` (Wi-Fi corporativo WPA2/WPA3 separado de invitados) y el monitoreo de tráfico hacia `ACT-02`, `ACT-03` y `ACT-04`.

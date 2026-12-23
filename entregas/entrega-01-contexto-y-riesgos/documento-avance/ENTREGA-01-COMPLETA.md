# Documento de Avance #01 (Consolidado) — Seguridad Informática (UEA)

| Campo | Detalle |
| :--- | :--- |
| **Institución académica** | Universidad Estatal Amazónica (UEA) |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 — Entrega parcial 01 (Actividades 1, 2 y 3) |
| **Periodo académico** | *[Completar según matrícula]* |
| **Modalidad / Integrantes** | *[Individual / Grupal (máx. 3) — Completar nombres]* |
| **Organización analizada** | Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (**GADIPMC**) |
| **Ubicación** | Cantón Cayambe, Provincia de Pichincha, Ecuador |
| **Fuentes públicas base** | `https://municipiocayambe.gob.ec/` y `https://transparencia.dpe.gob.ec/entidades/973` (corte **noviembre 2026**) |
| **Fecha de elaboración** | 23 de diciembre de 2026 |

> **Declaración ética y de alcance:** No se realizó ni realizará ningún escaneo, prueba activa o acceso no autorizado sobre servidores reales del GADIPMC. Los datos organizacionales provienen de fuentes públicas LOTAIP (noviembre 2026) y navegación pasiva; la arquitectura interna y los controles de TI se modelan académicamente reflejando la realidad estándar de un municipio pequeño con bajo presupuesto e inversión limitada en ciberseguridad. No se publican nombres ni remuneraciones individuales de funcionarios.

---

## 1. Introducción

Las instituciones públicas locales gestionan datos personales, catastrales, tributarios y documentales críticos. En Ecuador, muchos Gobiernos Autónomos Descentralizados (GAD) avanzan de forma gradual: ofrecen portales informativos y consultas básicas en línea, pero mantienen procesos presenciales —como el cobro de impuestos en ventanilla— mientras operan con presupuestos ajustados y equipos técnicos reducidos.

Fortalecer la seguridad de la información responde tanto a la continuidad del servicio ciudadano como al cumplimiento de la **LOPDP** (Presidencia de la República del Ecuador, 2023), la **LOTAIP** (Presidencia de la República del Ecuador, 2024) y el **EGSI v3.0** (MINTEL, 2024). Para analizar este contexto se aplican referencias internacionales actuales: **ISO/IEC 27001:2022** para la gestión del SGSI (ISO & IEC, 2022a), **ISO/IEC 27002:2022** para controles estándar (ISO & IEC, 2022b), **NIST CSF 2.0** para estructurar funciones de ciberseguridad (Pascoe et al., 2024), **ISO/IEC 27005:2022** para evaluación de riesgos (ISO & IEC, 2022c) y **OWASP Top 10:2025** para riesgos en aplicaciones web (The OWASP Foundation, 2025).

---

## 2. Desarrollo — Actividad 1: Caracterización del entorno y activos

### 2.1. Contexto del GADIP Municipio de Cayambe (1.1 y 1.2)
- **Identificación:** GADIPMC, RUC `1760003680001`, cantón Cayambe (Pichincha).
- **Sedes y usuarios internos (LOTAIP nov. 2026):** **433 servidores y trabajadores** en 2 sedes: Matriz `Terán S0-54 y Sucre` (347) y `Rocafuerte y Bolívar` (86). Distribución laboral: 215 Código del Trabajo, 215 LOSEP y 3 LOCS (**101 puestos —23,3%—** son temporales/provisionales).
- **Áreas y capacidad TIC:** 20 unidades/direcciones entre Concejo, Alcaldía, procesos sustantivos, asesoría y apoyo. La **Dirección de TIC** cuenta con **8 funcionarios** (~1 técnico por cada 54 usuarios) y **0 contrataciones de TI** registradas en el Numeral 8 de noviembre 2026.
- **Sistemas públicos observados y brecha digital:** Portal institucional (`municipiocayambe.gob.ec`, WordPress + Divi 4.27.0), módulo tributario/teletrámites (`impuestos.gadipmc.gob.ec`), sistema documental interno (`sisdoc.gadipmc.gob.ec`), portal LOTAIP (`lotaip.municipiocayambe.gob.ec`), correo `@gadipmc.gob.ec` y WhatsApp (`+593 99 632 9084`). El portal permite **consultar** impuestos y avalúos, pero **no habilita cobro de impuestos en línea**, obligando al ciudadano a desplazarse presencialmente a pagar.
- **Escenario interno modelado (bajo presupuesto / controles escasos):** Router/firewall básico con NAT mínimo, red LAN plana sin VLANs ni 802.1X, Wi-Fi WPA2-PSK con clave compartida, servidores locales con respaldos manuales en la misma red, antivirus estándar sin EDR, sin WAF ni SIEM.

### 2.2. Clasificación de activos (1.3 y 1.4)
Se inventariaron **16 activos** valorados en C/I/D (ver detalle completo en [`../evidencias/01-inventario-activos.md`](../evidencias/01-inventario-activos.md)): **10 críticos** (`ACT-01` a `ACT-09`, `ACT-14`), **5 altos** (`ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-15`) y **1 medio** (`ACT-16`, enlaces externos).

### 2.3. Diagrama general del entorno tecnológico (1.5)

```mermaid
flowchart TB
    subgraph EXT["Usuarios y Servicios Externos (Internet)"]
        CIUD["Ciudadanos / Contribuyentes<br/>(Consultas web HTTPS y pago presencial)"]
        DPE["Portal DPE Transparencia<br/>transparencia.dpe.gob.ec/entidades/973"]
        CGE["Contraloría General del Estado<br/>servicios.contraloria.gob.ec:4443"]
        GEO["Geoportal Sigtierras (HTTP)<br/>geoportal.agricultura.gob.ec"]
        VINC["Entidades Vinculadas<br/>rpcayambe.gob.ec / cayambeturismo.gob.ec"]
        MAIL["Correo Institucional<br/>(@gadipmc.gob.ec)"]
    end

    ISP["Enlace a Internet Institucional<br/>(ISP comercial - modelado)"]
    RTR["Router de Borde / Firewall Básico<br/>(Reglas NAT mínimas, sin WAF ni IPS - modelado)"]

    subgraph PUB["Servicios Web Expuestos (Sin DMZ estricta - modelado)"]
        WEB["Portal Institucional<br/>municipiocayambe.gob.ec"]
        IMP["Impuestos y Teletrámites<br/>impuestos.gadipmc.gob.ec"]
        LOT["Portal LOTAIP<br/>lotaip.municipiocayambe.gob.ec"]
    end

    subgraph SEDE1["Sede Matriz — Terán S0-54 y Sucre (347 funcionarios)"]
        SW1["Red LAN Plana / Switches Básicos<br/>(Sin VLANs estrictas - modelado)"]
        subgraph SRV["Servidores Internos (Llave estándar - modelado)"]
            SIS["SISDOC Documental<br/>sisdoc.gadipmc.gob.ec"]
            DB["Base de Datos Central<br/>(Catastro, Tributaria, Trámites)"]
            BKP["Respaldos Locales / Disco Externo<br/>(Copia manual en misma red)"]
        end
        subgraph AREAS1["Estaciones de Trabajo (347 registros, antivirus estándar)"]
            TIC["Dirección de TIC (8 pers.)"]
            GOB["Alcaldía, Concejo y Asesoría"]
            APO["Apoyo: Financiera, Admin., TH, Secretaría"]
            OPE1["Sustantivas: Catastro, Obras, OT, Ambiente, etc."]
        end
        WIFI1["AP Wi-Fi Estándar (WPA2-PSK)<br/>(Clave compartida - modelado)"]
    end

    subgraph SEDE2["Sede 2 — Rocafuerte y Bolívar (86 funcionarios)"]
        SW2["Router / Switch Básico Sede 2"]
        OPE2["Equipos Áreas Operativas"]
        WIFI2["AP Wi-Fi Básico Sede 2"]
    end

    CIUD -->|"HTTPS (consulta)"| ISP
    ISP --- RTR
    RTR <-->|"HTTPS"| DPE
    RTR <-->|"HTTPS :4443"| CGE
    RTR -.->|"HTTP (sin cifrar)"| GEO
    RTR <-->|"HTTPS"| VINC
    RTR <-->|"SMTP/HTTPS"| MAIL
    RTR --> PUB
    PUB -->|"Conexión directa"| DB
    RTR --- SW1
    SW1 --- SRV
    SW1 --- AREAS1
    SW1 --- WIFI1
    SIS --> DB
    DB --> BKP
    RTR <-->|"Enlace WAN / VPN básica"| SW2
    SW2 --- OPE2
    SW2 --- WIFI2
```

---

## 3. Desarrollo — Actividad 2: Fundamentos, modelos y estándares

- **Principios aplicados (2.1):** Confidencialidad (LOPDP), Integridad (avalúos/impuestos/LOTAIP), Disponibilidad (continuidad de ventanillas presenciales y consultas), Autenticación, Autorización (mínimo privilegio por área), Trazabilidad, No repudio (SISDOC) y Continuidad de servicios.
- **Estándares y normativa (2.2):** **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0**, **ISO/IEC 27005:2022**, políticas internas municipales, **EGSI v3.0**, **LOPDP** y **LOTAIP**.
- **Medidas físicas y lógicas estándar (2.3) y Tabla de controles (2.4):** Priorizan medidas de alto impacto y bajo costo (MFA gratuito, backups automáticos en disco externo desconectado, parches mensuales en WordPress/servidores, consultas preparadas en apps web, VLANs en switches existentes, llaves restringidas y bitácora física en cuarto de servidores). Ver tabla completa `C-01` a `C-12` en [`../evidencias/03-tabla-activo-amenaza-control.md`](../evidencias/03-tabla-activo-amenaza-control.md).

---

## 4. Desarrollo — Actividad 3: Gestión del riesgo, amenazas y vulnerabilidades

- **Amenazas internas/externas (3.1) y perfiles de atacantes (3.2):** Se analizaron las 11 categorías de amenazas y los 7 perfiles de atacantes (destacando usuario interno negligente, exfuncionario por rotación del 23,3%, ciberdelincuente/ransomware y bots automatizados). Detalle en [`04-actividad-3-gestion-de-riesgos.md`](04-actividad-3-gestion-de-riesgos.md).
- **Matriz de riesgos (3.3) y priorización (3.4):** Se evaluaron **14 riesgos (`R-01` a `R-14`)** en escala 5 × 5 (ver [`../evidencias/04-matriz-de-riesgos.md`](../evidencias/04-matriz-de-riesgos.md)):
  - **Críticos (20 — Atención inmediata):** `R-01` Phishing/robo de credenciales, `R-02` Ransomware/pérdida de datos, `R-03` Ataques web y BD (`impuestos.gadipmc.gob.ec`).
  - **Altos (12–16 — Corto plazo):** `R-04` SISDOC, `R-05` Fuga de datos personales, `R-06` Red LAN plana/Wi-Fi, `R-07` WordPress/CMS, `R-08` Capacidad TIC/falta de logs, `R-09` Bots/fuerza bruta, `R-10` Acceso físico/UPS.
  - **Medios y Bajos (4–9 — Planificados):** `R-11` Bajas de personal temporal (23,3%), `R-12` Móviles/WhatsApp, `R-13` Calidad LOTAIP/metadatos, `R-14` Enlace externo HTTP.

---

## 5. Resultados, conclusiones y bibliografía

- **Resultados y conclusiones:** La realidad de un municipio pequeño muestra que los riesgos más graves surgen de la ausencia de controles estándar básicos y una relación ajustada de **8 técnicos TIC para 433 usuarios**. Con medidas viables de bajo costo se reduce significativamente la exposición antes de proyectar cobros en línea.
- **Puente a Entrega 02:** En la siguiente etapa se modelará y evaluará en entorno controlado un módulo web de consultas/teletrámites y su base de datos catastral/tributaria.
- **Bibliografía APA 7:** Ver lista completa (publicaciones 2022–2025) en [`05-resultados-conclusiones-y-bibliografia.md`](05-resultados-conclusiones-y-bibliografia.md) y URLs públicas en [`../evidencias/05-registro-fuentes-publicas.md`](../evidencias/05-registro-fuentes-publicas.md).

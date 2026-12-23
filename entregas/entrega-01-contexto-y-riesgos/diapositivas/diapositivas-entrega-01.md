---
marp: true
theme: default
paginate: true
---

# Guía de Prácticas #01 — Entrega 01
## Contexto organizacional, fundamentos y gestión de riesgos

- **Organización:** GADIP Municipio de Cayambe (Pichincha, Ecuador)
- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — UEA
- **Cobertura:** Actividades 1, 2 y 3 (Avance parcial 1 de 4)
- **Integrante(s):** *[Completar]*

> *Nota del presentador:* Saludo breve, mencionar institución, asignatura y que es la primera de 4 entregas incrementales.

---

# Alcance ético y enfoque realista

- **Cero escaneo ni intrusión:** análisis 100% pasivo sobre fuentes públicas oficiales.
- **Fuentes reales:** LOTAIP **noviembre 2026** (`transparencia.dpe.gob.ec/entidades/973`) y `municipiocayambe.gob.ec`.
- **Privacidad (LOPDP):** solo cargos, áreas y conteos agregados (sin nombres ni salarios individuales).
- **Escenario interno modelado:** municipio pequeño con **bajo presupuesto**, **0 compras TI** en nov. 2026 y **controles estándar mínimos**.

> *Nota del presentador:* Recalcar que la arquitectura interna se modela académicamente sin tocar sistemas reales.

---

# El GADIP Municipio de Cayambe (Nov. 2026)

| Dato oficial verificado | Valor |
| :--- | :--- |
| **RUC / ID DPE** | `1760003680001` / `973` |
| **Sedes físicas** | Matriz Terán y Sucre (**347**) + Rocafuerte y Bolívar (**86**) |
| **Total servidores/trabajadores** | **433** (215 Código Trabajo, 215 LOSEP, 3 LOCS) |
| **Personal temporal / provisional** | **101** de 433 (**23,3%**) |
| **Dirección de TIC** | **8 personas** (~1 técnico cada 54 usuarios) |
| **Unidades / Direcciones** | 20 áreas (Concejo, Alcaldía, sustantivas, asesoría, apoyo) |

> *Nota del presentador:* Destacar la relación 8 técnicos TIC para 433 usuarios y el 23,3% de rotación temporal.

---

# Servicios digitales y brecha observada

- **Portales públicos observados:**
  - Portal institucional: `municipiocayambe.gob.ec` (WordPress + Divi 4.27.0)
  - Impuestos / Avalúos / IRM / Teletrámites: `impuestos.gadipmc.gob.ec`
  - Sistema documental interno: `sisdoc.gadipmc.gob.ec`
  - Transparencia LOTAIP: `lotaip.municipiocayambe.gob.ec`
  - Correo `@gadipmc.gob.ec` y WhatsApp ciudadano
- **Brecha clave:** permite **consultar** impuestos y avalúos, pero **no cobra impuestos en línea** → ciudadanos deben **ir presencialmente a pagar**.

> *Nota del presentador:* Explicar por qué la disponibilidad en ventanillas y la seguridad previa a futuros pagos online son críticas.

---

# Inventario y clasificación CIA (Actividad 1)

**16 activos inventariados** (valoración Confidencialidad, Integridad y Disponibilidad):

| Criticidad | Cantidad | Ejemplos principales |
| :---: | :---: | :--- |
| **Crítico (8–9)** | **10** | Datos personales/tributarios, BD catastral, `impuestos.gadipmc.gob.ec`, `sisdoc`, autenticación, nómina/expedientes, servidores, LAN, correo y backups |
| **Alto (6–7)** | **5** | Portal WordPress, portal LOTAIP, PCs, Wi-Fi, móviles/WhatsApp |
| **Medio (4–5)** | **1** | Enlaces externos (Contraloría, Geoportal Sigtierras) |

> *Nota del presentador:* No leer los 16; resaltar que 10 activos son críticos porque combinan datos ciudadanos y continuidad municipal.

---

# Entorno tecnológico modelado (controles escasos)

```text
[Ciudadanos / Internet] ──HTTPS──▶ [Router Básico (NAT mínimo, sin WAF)]
                                           │
              ┌────────────────────────────┼────────────────────────────┐
              ▼                            ▼                            ▼
    [Web / Impuestos / LOTAIP]     [Sede Matriz: 347 pers.]     [Sede 2: 86 pers.]
    (WordPress + PHP,              (LAN plana sin VLANs,        (Enlace WAN/VPN
     mantenimiento reactivo)        Wi-Fi WPA2 compartido,       básico + PCs)
                                    BD + SISDOC + Backup local)
```

- **Indicios pasivos observados:** enlace externo en `HTTP` (`geoportal.agricultura.gob.ec`), shortcode roto en portada, `PAC 2025` en `/transparencia-3/` y placeholder `email@example.com` en DPE.

> *Nota del presentador:* Mostrar en pantalla el diagrama Mermaid completo de `evidencias/02-diagrama-entorno-tecnologico.md`.

---

# Fundamentos y estándares aplicados (Actividad 2)

- **8 principios:** Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio y Continuidad.
- **Marcos internacionales:**
  - **ISO/IEC 27001 & 27002:2022** (SGSI y catálogo de controles estándar)
  - **NIST CSF 2.0** (Gobernar, Identificar, Proteger, Detectar, Responder, Recuperar)
  - **ISO/IEC 27005:2022** (Gestión de riesgos)
- **Marco ecuatoriano:** **EGSI v3.0**, **LOPDP** y **LOTAIP**.

> *Nota del presentador:* Enfatizar que no se buscan certificaciones caras, sino aplicar controles estándar proporcionales.

---

# Controles estándar viables (bajo presupuesto)

- **Identidad:** MFA gratuito (app autenticadora) en correo/admins y contraseñas ≥ 12 caracteres.
- **Respaldos:** copias automáticas nocturnas con disco externo **desconectado** (offline).
- **Web y BD:** consultas preparadas, mínimo privilegio en BD, parches mensuales de WordPress y revisión preventiva con OWASP ZAP.
- **Red y físico:** VLANs en switches existentes, apagar WPS, VPN/IP para SISDOC, llave restringida + bitácora en cuarto de servidores.
- **Operación:** aviso inmediato de Talento Humano a TIC ante salidas (23,3% temporal) y logs centralizados gratuitos (syslog/Wazuh).

> *Nota del presentador:* Destacar que casi todos estos controles usan herramientas gratuitas o ya disponibles.

---

# Amenazas y perfiles de atacantes (Actividad 3)

- **Amenazas prioritarias:** phishing a cuentas `@gadipmc.gob.ec`, malware/ransomware, ataques web/BD, acceso no autorizado a SISDOC, interceptación Wi-Fi y errores humanos.
- **Perfiles clave:**
  - Usuario interno negligente *(carga operativa)*
  - Usuario interno malintencionado / excolaborador *(rotación 23,3%)*
  - Ciberdelincuente *(ransomware / datos)* y bots automatizados *(fuerza bruta web)*
  - Atacante externo, competidor desleal y actor oportunista

> *Nota del presentador:* Conectar los perfiles directamente con la realidad de 433 usuarios y ventanillas públicas.

---

# Matriz de riesgos (5×5) y priorización

| Prioridad | Riesgos | P×I | Acción estándar inmediata |
| :--- | :--- | :---: | :--- |
| **1. Críticos** | **R-01** Phishing/credenciales · **R-02** Ransomware/backups · **R-03** Ataques web/BD | **20** | MFA gratuito, backup offline, consultas preparadas y mínimo privilegio |
| **2. Altos** | **R-04** SISDOC · **R-05** Datos personales · **R-06** LAN/Wi-Fi · **R-07** WordPress · **R-08** Capacidad TIC · **R-09** Bots · **R-10** Físico | **12–16** | VPN/ACL, permisos por área, VLANs, parches CMS, logs gratuitos y bitácora |
| **3. Medios/Bajos** | **R-11** Bajas (23,3%) · **R-12** Móviles · **R-13** LOTAIP · **R-14** Enlace HTTP | **4–9** | Checklist de offboarding, PIN/2FA WhatsApp y revisión mensual |

> *Nota del presentador:* Resaltar que los 3 críticos (`R-01`, `R-02`, `R-03`) se mitigan primero.

---

# Conclusiones de la Entrega 01

1. Es viable analizar una entidad pública real de forma **ética y pasiva** usando LOTAIP + modelado académico realista.
2. En municipios con bajo presupuesto, los mayores riesgos nacen de **controles básicos ausentes** (sin MFA, backups conectados, red plana, mantenimiento reactivo).
3. La relación **8 técnicos TIC / 433 usuarios** y el **23,3% de personal temporal** exigen priorizar controles estándar de alto impacto y bajo esfuerzo operativo.

> *Nota del presentador:* Cierre firme resumiendo el aprendizaje de la etapa 1.

---

# Próximo paso — Entrega 02

- **Seguridad en sistemas web (Actividad 4):** modelar en entorno controlado un módulo de consultas/teletrámites inspirado en `impuestos.gadipmc.gob.ec` y analizarlo bajo **OWASP**.
- **Seguridad en bases de datos (Actividad 5):** diseñar la base de datos catastral/tributaria segura con **roles, mínimo privilegio, prevención de inyección SQL y respaldos**.

**¡Gracias!**

> *Nota del presentador:* Agradecer y cerrar la grabación.

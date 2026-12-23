# Evidencia 04 — Matriz básica de riesgos y priorización (Actividades 3.3 y 3.4)

## Metodología y escalas de evaluación

Matriz **5 × 5** alineada a **ISO/IEC 27005:2022**, evaluando el escenario realista de un municipio pequeño con **bajo presupuesto y controles de seguridad escasos**.

### Escala de Probabilidad (P) y de Impacto (I)
- **Probabilidad:** `1` Muy baja · `2` Baja · `3` Media · `4` Alta · `5` Muy alta.
- **Impacto:** `1` Insignificante · `2` Menor · `3` Moderado · `4` Mayor · `5` Catastrófico.
- **Nivel de Riesgo (P × I):** **20–25 Crítico** (atención inmediata) · **12–19 Alto** (prioritario) · **6–11 Medio** (planificado) · **1–5 Bajo** (monitoreo).

---

## Matriz básica de riesgos (Actividad 3.3)

| ID | Activo afectado | Amenaza | Vulnerabilidad realista *(controles escasos / observación pasiva)* | P | I | P×I | Nivel | Medida de tratamiento estándar recomendada | Tipo de control |
| :---: | :--- | :--- | :--- | :-: | :-: | :-: | :---: | :--- | :---: |
| **R-01** | `ACT-05`, `ACT-09` (Cuentas `@gadipmc.gob.ec` e identidad) | Phishing / ingeniería social y robo de credenciales | Sin MFA obligatorio, contraseñas débiles y falta de capacitación continua a 433 funcionarios | 5 | 4 | **20** | **Crítico** | **Mitigar:** activar MFA gratuito, política de contraseñas (12+ chars) y charlas breves anti-phishing | Preventivo |
| **R-02** | `ACT-07`, `ACT-12`, `ACT-14` (Servidores, PCs y backups) | Malware / ransomware y pérdida de información | Sin EDR, parches irregulares y respaldos manuales en la misma red LAN | 4 | 5 | **20** | **Crítico** | **Mitigar:** antivirus actualizado con políticas locales, parches mensuales y **backup automático en disco externo desconectado** | Preventivo / Correctivo |
| **R-03** | `ACT-03`, `ACT-02` (`impuestos.gadipmc.gob.ec` y BD catastral) | Ataques a servicios web y BD (SQLi, XSS, acceso roto) | Sin WAF, posible validación básica en formularios y privilegios amplios en BD *(modelado)* | 4 | 5 | **20** | **Crítico** | **Mitigar:** consultas preparadas, mínimo privilegio en BD, HTTPS y revisión preventiva con OWASP ZAP | Preventivo / Detectivo |
| **R-04** | `ACT-04` (`sisdoc.gadipmc.gob.ec`) | Acceso no autorizado y fuga de documentos internos | Acceso web sin VPN obligatoria ni registro detallado de descargas *(modelado)* | 4 | 4 | **16** | **Alto** | **Mitigar:** acceso por VPN/IP interna, cierre de sesión por inactividad y registro básico de accesos | Preventivo / Detectivo |
| **R-05** | `ACT-01`, `ACT-06` (Datos personales, nómina y expedientes) | Errores humanos y divulgación accidental de datos | Carpetas compartidas sin permisos estrictos por área y sin revisión previa de privacidad | 4 | 4 | **16** | **Alto** | **Mitigar:** permisos por área (mínimo privilegio), archivos sensibles con contraseña y revisión LOPDP | Preventivo |
| **R-06** | `ACT-08`, `ACT-13` (Red LAN inter-sede y Wi-Fi) | Interceptación Wi-Fi, acceso no autorizado y propagación lateral | Red LAN plana sin VLANs, Wi-Fi con clave compartida y WPS activo *(modelado)* | 4 | 4 | **16** | **Alto** | **Mitigar:** crear VLANs básicas en switches existentes, ACLs en router, apagar WPS y separar red de invitados | Preventivo |
| **R-07** | `ACT-10` (Portal `municipiocayambe.gob.ec`) | Compromiso de CMS / plugins, defacement | WordPress + Divi 4.27.0 con mantenimiento reactivo (shortcode sin interpretar y errores JS visibles) | 4 | 3 | **12** | **Alto** | **Mitigar:** actualizar WordPress/plugins mensualmente, quitar plugins sobrantes y proteger `/wp-admin` | Preventivo / Correctivo |
| **R-08** | `ACT-02`, `ACT-03`, `ACT-07` (Operación TI) | Fallas de configuración y detección tardía | Solo **8 técnicos TIC para 433 usuarios (~1:54)**, 0 adquisiciones TI en nov. 2026 y sin logs centralizados | 4 | 3 | **12** | **Alto** | **Mitigar:** listas de chequeo de configuración estándar y recolección de logs gratuita (syslog/Wazuh) | Detectivo / Correctivo |
| **R-09** | `ACT-03`, `ACT-10` (Portales públicos) | Bots, fuerza bruta en logins y saturación | Formularios públicos sin límite de intentos ni CAPTCHA *(modelado)* | 4 | 3 | **12** | **Alto** | **Mitigar:** límite de intentos (Fail2ban), CAPTCHA gratuito y reglas básicas en firewall de borde | Preventivo / Detectivo |
| **R-10** | `ACT-07`, `ACT-12` (Cuarto de servidores y ventanillas) | Acceso físico no autorizado o fallas eléctricas | Cuarto de servidores con llave común sin bitácora y UPS básicos en las 2 sedes *(modelado)* | 3 | 4 | **12** | **Alto** | **Mitigar:** restringir llave solo a TIC, bitácora en papel, UPS dedicado y bloqueo automático de PCs | Preventivo / Correctivo |
| **R-11** | `ACT-05`, `ACT-06` (Cuentas de exservidores) | Uso indebido por usuario interno o exfuncionario | **23,3% de personal temporal/provisional (101/433)** sin proceso automatizado de bajas de cuentas | 3 | 3 | **9** | **Medio** | **Mitigar:** acta/correo obligatorio de Talento Humano a TIC el mismo día de salida para revocar accesos | Preventivo / Detectivo |
| **R-12** | `ACT-15` (Móviles y WhatsApp `+593 99 632 9084`) | Pérdida/robo de equipo o suplantación en canal ciudadano | Teléfonos sin PIN fuerte o sin 2FA en WhatsApp | 3 | 3 | **9** | **Medio** | **Mitigar:** PIN obligatorio, verificación en dos pasos en WhatsApp y no guardar bases en móviles | Preventivo |
| **R-13** | `ACT-11` (Portal LOTAIP y metadatos DPE) | Inconsistencia/desactualización de información pública | `email@example.com` en DPE, 3 correos con typo y `PAC 2025` en `/transparencia-3/` *(observado)* | 4 | 2 | **8** | **Medio** | **Mitigar:** lista de verificación mensual antes de subir archivos y corrección de metadatos | Correctivo / Monitoreo |
| **R-14** | `ACT-16` (Enlace externo Geoportal) | Enlace en `HTTP` sin cifrar | Enlace a `http://geoportal.agricultura.gob.ec/index.php` sin TLS *(observado)* | 2 | 2 | **4** | **Bajo** | **Monitorear / Mitigar:** revisar si el tercero soporta HTTPS o avisar al usuario que sale a sitio externo | Preventivo / Monitoreo |

---

## Mapa visual de calor (resumen P × I)

| Probabilidad \ Impacto | 1 Insignificante | 2 Menor | 3 Moderado | 4 Mayor | 5 Catastrófico |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 Muy alta** | — | — | — | **R-01** (20) | — |
| **4 Alta** | — | **R-13** (8) | **R-07** (12), **R-08** (12), **R-09** (12) | **R-04** (16), **R-05** (16), **R-06** (16) | **R-02** (20), **R-03** (20) |
| **3 Media** | — | — | **R-11** (9), **R-12** (9) | **R-10** (12) | — |
| **2 Baja** | — | **R-14** (4) | — | — | — |
| **1 Muy baja** | — | — | — | — | — |

---

## Priorización y justificación (Actividad 3.4)

Con presupuesto limitado y un equipo de 8 personas en TIC, la priorización se enfoca en **medidas estándar de alto impacto y bajo costo**:

1. **Atención inmediata (Críticos = 20):**
   - `R-01` (Phishing/credenciales): activar MFA gratuito y reglas de contraseñas corta la vía de ataque más frecuente.
   - `R-02` (Ransomware/pérdida de datos): sin presupuesto para respaldos en la nube, mantener copias automáticas en disco desconectado evita la pérdida total de catastro y recaudación.
   - `R-03` (Ataques web/BD): corregir validaciones y mínimo privilegio en el desarrollo protege datos ciudadanos sin comprar licencias costosas.
2. **Controles preventivos y correctivos prioritarios (Altos = 12–16):** `R-04` (SISDOC vía VPN/IP), `R-05` (permisos por carpeta), `R-06` (VLANs básicas en switches existentes y Wi-Fi separado), `R-07` (parches WordPress), `R-08` (logs gratuitos + checklists), `R-09` (límite de intentos/CAPTCHA) y `R-10` (llave/bitácora física y UPS).
3. **Gestión planificada y monitoreo (Medios/Bajos = 4–9):** `R-11` (bajas de personal temporal — 23,3%), `R-12` (móviles/WhatsApp), `R-13` (calidad LOTAIP) y `R-14` (enlace HTTP).

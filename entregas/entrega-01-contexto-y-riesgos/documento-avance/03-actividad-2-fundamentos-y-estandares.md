# 3. Actividad 2 — Análisis de fundamentos, modelos y estándares de seguridad informática

## 3.1. Conceptos básicos aplicados al escenario del GADIPMC (2.1)

| Principio | Aplicación concreta al Municipio de Cayambe |
| :--- | :--- |
| **Confidencialidad** | Evitar que cédulas, direcciones, avalúos, expedientes jurídicos, memorandos de `sisdoc.gadipmc.gob.ec` y correos `@gadipmc.gob.ec` sean accedidos por personal no autorizado o filtrados (LOPDP). |
| **Integridad** | Garantizar que los valores de impuestos, avalúos catastrales, resoluciones municipales y archivos LOTAIP no sean alterados indebidamente. |
| **Disponibilidad** | Mantener operativos los portales de consulta y, sobre todo, los sistemas internos de ventanilla, ya que los ciudadanos deben acudir presencialmente para pagar impuestos. |
| **Autenticación** | Verificar la identidad de los 433 funcionarios y de los usuarios de `Teletrámites` (`Login.php`), superando la debilidad de contraseñas simples sin segundo factor. |
| **Autorización** | Aplicar mínimo privilegio por rol y dirección: evitar que áreas operativas accedan a bases financieras o de talento humano. |
| **Trazabilidad** | Registrar quién consulta, modifica o aprueba un avalúo, exoneración o documento en SISDOC mediante bitácoras básicas de auditoría. |
| **No repudio** | Conservar evidencia verificable de aprobaciones de trámites, despachos en SISDOC y resoluciones emitidas. |
| **Continuidad de servicios** | Asegurar respaldos offline probados y energía de respaldo (UPS) para no paralizar la recaudación presencial ni la atención ciudadana ante fallos o incidentes. |

## 3.2. Relación con modelos, estándares y normativa aplicable (2.2)

- **ISO/IEC 27001:2022:** Sirve como referencia para estructurar gradualmente un SGSI proporcional a la realidad municipal, empezando por el alcance más crítico (recaudación, catastro y SISDOC) sin requerir certificaciones costosas inmediatas (ISO & IEC, 2022a).
- **ISO/IEC 27002:2022:** Aporta un catálogo estándar de controles organizacionales, de personas, físicos y tecnológicos que pueden implementarse de forma progresiva con los 8 funcionarios de TIC (ISO & IEC, 2022b).
- **Marco de Ciberseguridad NIST (CSF 2.0):** Permite ordenar acciones básicas en sus 6 funciones (*Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar*) priorizando lo urgente dentro de un presupuesto limitado (Pascoe et al., 2024).
- **Buenas prácticas de gestión de riesgos (ISO/IEC 27005:2022):** Guía la valoración de probabilidad e impacto para justificar ante autoridades municipales dónde invertir primero (ISO & IEC, 2022c).
- **Políticas internas y marco ecuatoriano:** Para un GAD ecuatoriano, estos estándares se articulan con el **EGSI v3.0** (MINTEL, 2024), la **LOPDP** (Presidencia de la República del Ecuador, 2023) y la **LOTAIP** (Presidencia de la República del Ecuador, 2024), exigiendo políticas internas mínimas de contraseñas, respaldos, bajas de personal y protección de datos.

## 3.3. Medidas de seguridad física y lógica aplicables al caso (2.3)

En coherencia con un municipio pequeño de presupuesto ajustado, se contrastan los **controles escasos actuales (modelados)** frente a **medidas estándar de bajo costo**:

| Medida | Situación inicial modelada (escasa) | Medida estándar aplicable (bajo costo / viable) |
| :--- | :--- | :--- |
| **Control de acceso físico** | Cuarto de servidores con llave común sin bitácora; ventanillas abiertas | Restringir llaves solo a TIC, llevar bitácora física de ingreso y ubicar cámaras existentes hacia accesos críticos |
| **Protección de equipos** | UPS básicos y sesiones abiertas al ausentarse del puesto | UPS dedicados en servidor/router/cajas, bloqueo automático de pantalla (`Win+L`) y anclaje básico en atención al público |
| **Copias de seguridad** | Respaldos manuales en disco conectado a la misma red | Automatizar respaldos nocturnos (`mysqldump`/`pg_dump`) con rotación en disco externo **desconectado** (offline) y prueba semestral |
| **Antivirus o EDR** | Antivirus estándar sin gestión centralizada ni EDR | Mantener antivirus integrado (Windows Defender) actualizado y gestionado por políticas locales/GPO |
| **Actualización de sistemas** | Parches irregulares y mantenimiento reactivo del CMS WordPress | Calendario mensual de actualizaciones en servidores, PCs y WordPress/Divi + eliminación de plugins sin uso |
| **Gestión de contraseñas** | Contraseñas cortas, compartidas y sin MFA | Mínimo 12 caracteres, prohibir claves por defecto y activar **MFA gratuito** (app autenticadora) en correo y paneles admin |
| **Políticas de usuarios** | Sin capacitación periódica ni proceso ágil de bajas | Norma escrita de uso aceptable, charlas breves semestrales anti-phishing y aviso inmediato de Talento Humano a TIC al salir personal temporal (23,3%) |
| **Registro de eventos** | Logs locales aislados que se sobrescriben sin revisión | Activar bitácoras de acceso en BD/web/router y centralizarlas en una solución gratuita (p. ej. syslog o Wazuh en servidor reciclado) |
| **Segmentación de red** | Red LAN plana y Wi-Fi WPA2 compartido con visitantes | Configurar VLANs básicas en switches existentes (Servidores, Admin, Operativo, Invitados), ACLs en router y desactivar WPS |
| **Cifrado de información** | HTTPS en portales web, pero enlaces externos en HTTP y archivos compartidos sin cifrar | Mantener TLS en todos los portales, exigir VPN para SISDOC remoto y corregir enlaces HTTP externos cuando el tercero soporte HTTPS |

## 3.4. Tabla activo, amenaza, vulnerabilidad, impacto y control (2.4)

La tabla completa (`C-01` a `C-12`) enfocada en controles estándar y viables se encuentra en [`../evidencias/03-tabla-activo-amenaza-control.md`](../evidencias/03-tabla-activo-amenaza-control.md).

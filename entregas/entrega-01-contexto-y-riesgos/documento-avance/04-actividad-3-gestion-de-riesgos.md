# 4. Actividad 3 — Gestión del riesgo, amenazas y vulnerabilidades

## 4.1. Identificación de amenazas internas y externas (3.1)

| Amenaza (guía 3.1) | Escenario aplicado al GADIP Municipio de Cayambe |
| :--- | :--- |
| **Malware** | Infección de estaciones o servidores por archivos adjuntos, descargas no autorizadas o dispositivos USB en oficinas de atención ciudadana, incluyendo riesgo de *ransomware* sobre expedientes y BD. |
| **Phishing** | Correos fraudulentos dirigidos a funcionarios con dominio `@gadipmc.gob.ec` o ciudadanos simulando avisos de impuestos/trámites municipales. |
| **Accesos no autorizados** | Ingreso indebido a `sisdoc.gadipmc.gob.ec`, paneles de WordPress o módulos administrativos por credenciales comprometidas o falta de aislamiento de red. |
| **Pérdida de información** | Borrado accidental, fallo de almacenamiento sin respaldo probado o cifrado por ransomware sin copia offline. |
| **Robo de credenciales** | Captura de contraseñas institucionales por reutilización entre servicios, ausencia de MFA o interceptación en redes no confiables. |
| **Ingeniería social** | Suplantación telefónica, por correo o mensajería (incluyendo suplantación del canal de WhatsApp municipal) para obtener datos de contribuyentes o cambios de permisos. |
| **Errores humanos** | Envío equivocado de información sensible por correo, publicación accidental de datos personales en transparencia o errores tipográficos en metadatos (como el placeholder `email@example.com` y typos observados). |
| **Fallas de configuración** | Servicios expuestos innecesariamente, permisos excesivos en carpetas/BD o mantenimiento atrasado en CMS/plugins, agravado por la relación de **8 técnicos TIC para 433 funcionarios** (~1:54). |
| **Ataques a servicios web** | Intentos de explotación sobre formularios públicos (`impuestos.gadipmc.gob.ec/Virtual/Login.php`), WordPress (`municipiocayambe.gob.ec`) o consultas masivas automatizadas *(escenario modelado; no probado)*. |
| **Ataques a bases de datos** | Inyección SQL o escalamiento de privilegios contra la base de datos catastral y tributaria si existieran consultas no parametrizadas *(escenario modelado)*. |
| **Interceptación en redes inalámbricas** | Escucha de tráfico o acceso no autorizado si existiera Wi-Fi institucional compartido con visitantes o cifrado débil en alguna de las 2 sedes *(escenario modelado)*. |

## 4.2. Caracterización del perfil de posibles atacantes (3.2)

| Perfil (guía 3.2) | Motivación y capacidad en el contexto municipal | Riesgo principal asociado |
| :--- | :--- | :--- |
| **Usuario interno negligente** | Funcionario sin intención maliciosa que abre adjuntos sospechosos, usa contraseñas débiles, comparte cuentas o envía archivos erróneos por carga operativa. | Phishing exitoso, malware, fuga accidental (`R-01`, `R-02`, `R-05`). |
| **Usuario interno malintencionado** | Funcionario o excolaborador (relevante por el 23,3% de contratación temporal) con acceso legítimo previo que busca alterar registros, filtrar documentos o sabotear. | Alteración de datos, fuga en SISDOC, uso de cuentas no revocadas (`R-04`, `R-11`). |
| **Atacante externo** | Individuo con conocimientos técnicos que busca explotar servicios públicos expuestos en internet (portales web, VPN o correo) para ganar acceso inicial. | Compromiso de WordPress o servicios web (`R-03`, `R-07`). |
| **Ciberdelincuente** | Grupo organizado motivado por beneficio económico (rescate por *ransomware* o venta de bases de datos personales/tributarias). | Paralización municipal, exfiltración masiva (`R-02`, `R-03`). |
| **Bot automatizado** | Scripts masivos en internet que escanean puertos, prueban contraseñas por fuerza bruta en `/wp-admin` o `Login.php` y buscan plugins vulnerables conocidos. | Fuerza bruta, sobrecarga de consultas, explotación automatizada (`R-07`, `R-09`). |
| **Competidor desleal** | En el sector público equivale a actores interesados en obtener ventaja ilícita en procesos de contratación pública, información territorial/catastral privilegiada o afectar la imagen de la gestión. | Acceso a expedientes de contratación o sabotaje reputacional (`R-04`, `R-07`). |
| **Actor oportunista** | Persona con habilidades básicas o visitante en oficinas/Wi-Fi público que aprovecha una sesión desbloqueada, puerto abierto o enlace sin cifrar. | Uso indebido de terminal en ventanilla o red Wi-Fi (`R-06`, `R-10`). |

## 4.3. Matriz básica de riesgos y priorización (3.3 y 3.4)

La matriz completa de **14 riesgos (`R-01` a `R-14`)**, su mapa de calor **5 × 5** y la justificación detallada de priorización se encuentran en [`../evidencias/04-matriz-de-riesgos.md`](../evidencias/04-matriz-de-riesgos.md).

En síntesis, la priorización arroja:
- **Atención inmediata (Críticos, 20 puntos):** `R-01` (Phishing/credenciales), `R-02` (Malware/ransomware y backups) y `R-03` (Ataques web y a BD tributaria/catastral).
- **Prioritarios a corto plazo (Altos, 12–16 puntos):** `R-04` (SISDOC), `R-05` (Divulgación de datos personales), `R-06` (LAN/Wi-Fi entre sedes), `R-07` (Portal WordPress), `R-08` (Capacidad TIC y logs) y `R-09` (Bots/DDoS básico).
- **Gestión planificada y monitoreo (Medios y Bajos, 4–10 puntos):** `R-10` (Seguridad física), `R-11` (Bajas de personal temporal — 23,3%), `R-12` (Móviles/WhatsApp), `R-13` (Calidad LOTAIP/metadatos) y `R-14` (Enlace externo HTTP).

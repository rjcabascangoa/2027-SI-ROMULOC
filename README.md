# Guía de Prácticas #01 — Seguridad Informática (UEA)

> **Estado del proyecto:** Organización definida: **GADIP Municipio de Cayambe** (Pichincha, Ecuador — fuentes públicas LOTAIP noviembre 2026). **Entrega 01 completada en Markdown** en [`entregas/entrega-01-contexto-y-riesgos/`](entregas/entrega-01-contexto-y-riesgos/README.md). Entregas 02 a 04 pendientes.

La guía oficial en PDF debe colocarse en la carpeta [`guia/`](guia/).

---

## 1. Ficha general de la práctica

| Campo | Detalle según la guía |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Asignatura** | Seguridad Informática |
| **Código de asignatura** | `UEA-L-UFPTI-015` |
| **Unidad de organización curricular** | Profesional |
| **Campo de estudio** | Profesional |
| **Periodo académico** | *(En blanco en la guía — completar al entregar)* |
| **N.° de práctica** | 1 |
| **Nombre de la unidad** | Unidad N.° 4 — Seguridad en Redes LAN e Inalámbricas *(integra contenidos de todas las unidades, semanas 1 a 15)* |
| **Título** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Ambiente** | *(En blanco en la guía — completar según corresponda)* |
| **Duración** | 32 horas |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Escenarios de aprendizaje** | Fuente primaria (entorno local/cercano donde vive el estudiante) y fuente secundaria (escritorio/virtual) |
| **Cronograma de desarrollo** | Semanas 1 a la 15 |
| **Entrega final** | Al finalizar la **semana 16**, por el **Aula Virtual (Moodle)**: Informe en formato UEA + Video |

---

## 2. Objetivo de la práctica

Desarrollar un esquema integral de seguridad informática en un entorno organizacional controlado que permita:

- Describir conceptos, objetivos, modelos, estándares y componentes de la seguridad informática.
- Aplicar principios relevantes de seguridad en el diseño de sistemas web seguros.
- Evaluar amenazas y riesgos en sistemas informáticos y bases de datos.
- Diseñar soluciones de seguridad para redes de computadores, LAN e inalámbricas.
- Apoyarse en herramientas digitales, simuladores, laboratorios virtuales y análisis técnico controlado.

> **Restricción ética y legal obligatoria:** Todo el trabajo debe realizarse bajo principios éticos, académicos y legales. Está prohibido realizar pruebas, escaneos, accesos o intervenciones sobre sistemas reales sin autorización expresa.

---

## 3. Estructura obligatoria del informe final (formato UEA)

Según las orientaciones generales de la guía, el documento debe contener:

1. **Introducción:** fundamentación teórica (conceptualizaciones), antecedentes y justificación. Debe incluir **citas bibliográficas de no más de 5 años de publicación**.
2. **Desarrollo:** descripción de las actividades realizadas, escenarios (escritorio, espacios abiertos, instalaciones), ubicación, características relevantes y procedimientos aplicados.
3. **Resultados:** explicación de los resultados obtenidos en función de las actividades establecidas en la guía.
4. **Conclusiones:** hallazgos más relevantes redactados de forma precisa, concisa y clara respecto al objetivo.
5. **Bibliografía:** referencias en **Norma APA 7.ª edición**. Solo en casos excepcionales pueden superar los 5 años de antigüedad.
6. **Anexos:** fotografías, capturas de pantalla, diagramas, matrices, tablas, evidencias técnicas y enlaces necesarios (incluido el enlace del video con permisos habilitados).

*(Nota: la tabla **«Herramientas a utilizar»** en la página 7 del PDF viene en blanco para que el equipo la complete según los recursos usados.)*

---

## 4. Desglose de actividades a desarrollar (1 a 9)

### 1. Caracterización del entorno organizacional y activos de información
- **1.1** Seleccionar un entorno organizacional ficticio o realista (ej.: institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica).
- **1.2** Describir el contexto general: nombre ficticio, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información principales, conectividad interna y externa, y necesidades de protección.
- **1.3** Identificar activos de información: equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4** Clasificar los activos según su importancia considerando **confidencialidad, integridad y disponibilidad**.
- **1.5** Elaborar un **diagrama general del entorno tecnológico** (Draw.io, Lucidchart, Visio, PowerPoint, Canva o similares) incluyendo usuarios, áreas, red LAN, red inalámbrica, servidores, base de datos, aplicación web, conexión a internet y elementos de seguridad existentes o propuestos.

### 2. Análisis de fundamentos, modelos y estándares de seguridad informática
- **2.1** Describir conceptos aplicados al escenario: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2** Relacionar el escenario con modelos/estándares: ISO/IEC 27001, ISO/IEC 27002, Marco de Ciberseguridad NIST, buenas prácticas de gestión de riesgos y políticas internas de seguridad.
- **2.3** Identificar medidas de seguridad física y lógica aplicables: control de acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, actualización de sistemas, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado de información.
- **2.4** Elaborar una **tabla** que relacione: *activo, amenaza, vulnerabilidad, impacto y control de seguridad recomendado*.

### 3. Gestión del riesgo, amenazas y vulnerabilidades
- **3.1** Identificar amenazas internas y externas: malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas.
- **3.2** Caracterizar perfiles de posibles atacantes: usuario interno negligente, usuario interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **3.3** Elaborar una **matriz básica de riesgos** con: *activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento recomendada*.
- **3.4** Priorizar los riesgos identificados justificando cuáles requieren atención inmediata y cuáles se gestionan con controles preventivos, correctivos o de monitoreo.

### 4. Seguridad para sistemas web
- **4.1** Definir un escenario de aplicación web vinculado a la organización (portal institucional, matrículas, tienda en línea, citas, intranet, panel administrativo, API o sistema de consulta).
- **4.2** Describir la arquitectura web propuesta: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), conexión HTTPS y roles de usuarios.
- **4.3** Identificar la superficie de ataque: formularios de login y registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos.
- **4.4** Analizar vulnerabilidades críticas tomando como referencia OWASP: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5** Utilizar, si está disponible, un entorno controlado (OWASP Juice Shop, DVWA, WebGoat u otro equivalente académico).
- **4.6** Aplicar una revisión básica de seguridad con OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales, presentando capturas y explicación general (solo en entornos propios o autorizados).
- **4.7** Proponer controles de desarrollo seguro: validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, HTTPS, manejo seguro de errores, registro/monitoreo de eventos y protección de API.

### 5. Seguridad en bases de datos
- **5.1** Definir una base de datos vinculada al escenario (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2** Identificar activos, amenazas y riesgos asociados: información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- **5.3** Diseñar un esquema básico de control de acceso: usuarios administradores, operativos y de consulta; roles y privilegios; principio de mínimo privilegio; restricción de permisos innecesarios.
- **5.4** Implementar o describir controles básicos en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente: creación de usuarios, asignación de privilegios, revocación de permisos, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- **5.5** Analizar conceptualmente la **inyección SQL** desde un enfoque preventivo y proponer mitigaciones: validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas.
- **5.6** Proponer controles avanzados: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes de desarrollo y producción.

### 6. Seguridad en redes LAN e inalámbricas
- **6.1** Diseñar o simular una red LAN básica relacionada con el escenario (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
- **6.2** Incluir en la topología (según alcance): router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3** Identificar amenazas/problemáticas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualización, configuraciones por defecto y propagación de malware.
- **6.4** Proponer o aplicar controles LAN: segmentación VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y buenas prácticas de hardening.
- **6.5** Diseñar o analizar una red inalámbrica segura considerando: SSID, autenticación, cifrado WPA2 o WPA3, contraseña robusta, separación de red de invitados, ubicación de puntos de acceso, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6** Comparar configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### 7. Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1** Usar Wireshark, herramientas internas del simulador, registros del sistema o equivalentes en un entorno propio, simulado o autorizado.
- **7.2** Capturar o analizar tráfico básico: ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y pruebas internas del simulador.
- **7.3** Interpretar los resultados: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4** Complementar, cuando sea posible, con herramientas de monitoreo o revisión de logs (Wazuh, logs de SO, eventos del servidor web, logs de BD o equivalentes).
- **7.5** Presentar capturas claras y explicación técnica de las evidencias.

### 8. Propuesta integral de seguridad informática
- **8.1** Integrar los resultados de las actividades 1 a 7 en una propuesta unificada para la organización.
- **8.2** La propuesta debe incluir: descripción del escenario, inventario básico de activos, matriz de riesgos, controles físicos, controles lógicos, controles para aplicación web, controles para base de datos, controles para red LAN, controles para red inalámbrica, políticas básicas de seguridad, recomendaciones de monitoreo, recomendaciones de respaldo y recuperación, y plan básico de respuesta ante incidentes.
- **8.3** Elaborar un **diagrama final de la solución de seguridad propuesta** indicando los principales controles incorporados.
- **8.4** Justificar cómo la propuesta contribuye a confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos.

### 9. Presentación final del proyecto
- **9.1** Redactar el informe final en el formato correspondiente de la UEA.
- **9.2** Preparar un **video o exposición virtual de 10 a 15 minutos** que cubra: escenario organizacional, activos identificados, matriz de riesgos, análisis de seguridad web, análisis de seguridad en BD, diseño/simulación LAN e inalámbrica, evidencias de herramientas, propuesta integral y conclusiones generales.
- **9.3** Incluir en anexos: diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y **enlace del video con permisos de acceso habilitados**.

---

## 5. Herramientas sugeridas por la guía

| Categoría | Herramientas mencionadas en el PDF |
| :--- | :--- |
| **Diagramación y presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva (o similares) |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Análisis de tráfico** | Wireshark, herramientas internas del simulador |
| **Laboratorios y auditoría web** | OWASP Juice Shop, DVWA, WebGoat, OWASP ZAP, Burp Suite Community, herramientas del navegador |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Monitoreo y entorno** | Wazuh, Kali Linux, registros del SO, servidor web y BD |

---

## 6. Entregables esperados al finalizar (semana 16)

- [ ] **Informe final de Prácticas #01** en formato UEA (con Introducción, Desarrollo, Resultados, Conclusiones, Bibliografía APA 7 y Anexos).
- [ ] **Video / exposición virtual (10–15 min)** con enlace accesible y permisos habilitados.
- [ ] **Evidencias integradas en anexos:** diagramas (inicial y final), inventario de activos, tabla activo–amenaza–vulnerabilidad–impacto–control, matriz de riesgos, capturas web/BD/red/tráfico y tablas de controles.

---

## 7. Decisiones pendientes antes de iniciar

- [ ] Guardar el archivo PDF original de la guía dentro de [`guia/`](guia/).
- [ ] Definir la **organización (real o ficticia)** con la que se trabajará (nombre, sector, tamaño, usuarios, áreas, sistemas y conectividad).
- [ ] Confirmar si la práctica se realizará de forma **individual o en grupo** (máx. 3 integrantes) y completar los datos de cabecera (periodo académico, ambiente).
- [ ] Seleccionar el **conjunto concreto de herramientas** que se usarán y se tengan disponibles en el equipo (ej.: Draw.io, Packet Tracer, MySQL/PostgreSQL, DVWA/Juice Shop, OWASP ZAP, Wireshark, Wazuh).
- [ ] Conseguir/confirmar la **plantilla oficial de informe de la UEA** y el medio donde se alojará el video final.
- [ ] Reunir referencias bibliográficas actualizadas (máximo 5 años de antigüedad, formato APA 7.ª edición).

---

## 8. Plan de entregas incrementales y estructura del repositorio

El proyecto se dividirá en **4 entregas parciales e incrementales** (cada una con subcarpetas para `documento-avance/`, `guion-video/`, `diapositivas/` y `evidencias/`). Consulta el detalle completo en [`entregas/README.md`](entregas/README.md).

```text
2027-SI-ROMULOC/
├── guia/                                         # PDF de la Guía de Prácticas #01
├── entregas/
│   ├── README.md                                 # Mapa general de las 4 entregas incrementales
│   ├── entrega-01-contexto-y-riesgos/            # Actividades 1, 2 y 3 (documento, guion, diapositivas, evidencias)
│   ├── entrega-02-seguridad-web-y-bd/            # Actividades 4 y 5 (documento, guion, diapositivas, evidencias)
│   ├── entrega-03-redes-y-monitoreo/             # Actividades 6 y 7 (documento, guion, diapositivas, evidencias)
│   └── entrega-04-propuesta-y-entrega-final/     # Actividades 8 y 9 (informe UEA, guion 10-15 min, diapositivas, anexos)
└── README.md                                     # Análisis de la guía y hoja de ruta (este archivo)
```

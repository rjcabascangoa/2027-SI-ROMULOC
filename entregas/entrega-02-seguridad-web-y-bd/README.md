# Entrega 02 — Seguridad en sistemas web y bases de datos

> **Estado:** Pendiente de iniciar (depende de los resultados de la Entrega 01).  
> **Cobertura de la guía:** Actividades **4 y 5**.  
> **Referencia temporal:** Semanas 5–8 *(ajustable al calendario real del curso)*.

## Objetivo de esta etapa

Continuar de forma incremental sobre la organización y los riesgos definidos en la Entrega 01, diseñando y evaluando la seguridad de un **sistema web** y una **base de datos** propios del escenario, siempre dentro de entornos controlados, académicos o autorizados.

---

## Actividades de la guía a cubrir

### Actividad 4 — Seguridad para sistemas web
- [ ] **4.1** Definir el escenario de aplicación web vinculado a la organización (portal, matrículas, tienda, citas, intranet, panel administrativo, API o sistema de consulta).
- [ ] **4.2** Describir la arquitectura web propuesta: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), HTTPS y roles de usuarios.
- [ ] **4.3** Identificar la superficie de ataque: formularios de inicio de sesión/registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con BD.
- [ ] **4.4** Analizar vulnerabilidades críticas según OWASP: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables y fallas de registro/monitoreo.
- [ ] **4.5** Utilizar, si está disponible, un entorno controlado de práctica (OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico).
- [ ] **4.6** Realizar una revisión básica de seguridad con OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales, guardando capturas y explicación general.
- [ ] **4.7** Proponer controles de desarrollo seguro: validación de entradas, consultas preparadas, autenticación, sesiones, roles/permisos, cookies seguras, HTTPS, manejo de errores, registro/monitoreo y protección de API.

### Actividad 5 — Seguridad en bases de datos
- [ ] **5.1** Definir la base de datos relacionada con el escenario organizacional.
- [ ] **5.2** Identificar activos, amenazas y riesgos de la BD: información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- [ ] **5.3** Diseñar esquema básico de control de acceso (administradores, operativos, consulta; roles y privilegios; mínimo privilegio; restricción de permisos innecesarios).
- [ ] **5.4** Implementar o describir controles básicos en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente: creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, respaldos, restauración básica y registro de accesos/auditoría.
- [ ] **5.5** Analizar conceptualmente la **inyección SQL** desde un enfoque preventivo y proponer mitigaciones (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- [ ] **5.6** Proponer controles avanzados: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes de desarrollo/producción.

---

## Entregables previstos en esta carpeta

- **`documento-avance/`**: Documento de avance #02 (actualización incremental que incorpora las actividades 4 y 5, resultados parciales y nuevas referencias APA 7).
- **`guion-video/`**: Guion de exposición para el video de avance #02 (arquitectura web, revisión OWASP controlada, diseño seguro de BD y prevención de SQLi).
- **`diapositivas/`**: Presentación visual de apoyo para exponer la Entrega 02.
- **`evidencias/`**: Capturas de la revisión web controlada, listas de verificación, diagrama de arquitectura web, scripts SQL/configuraciones de privilegios, pruebas de respaldo/restauración y evidencias de BD.

## Lo que deja listo para la Entrega 03

- Servicios web y de base de datos definidos (puertos, protocolos y flujo de comunicación) para ubicarlos dentro de la topología de red LAN/inalámbrica.
- Escenarios de tráfico y eventos/logs clave que se capturarán y monitorearán en la siguiente etapa.

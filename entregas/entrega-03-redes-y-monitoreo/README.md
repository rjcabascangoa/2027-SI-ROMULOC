# Entrega 03 — Redes LAN/inalámbricas, análisis de tráfico y monitoreo

> **Estado:** Pendiente de iniciar (depende de las Entregas 01 y 02).  
> **Cobertura de la guía:** Actividades **6 y 7**.  
> **Referencia temporal:** Semanas 9–12 *(ajustable al calendario real del curso)*.

## Objetivo de esta etapa

Integrar la infraestructura definida en las entregas anteriores dentro de un diseño/simulación de **red LAN e inalámbrica segura**, y respaldarlo con **análisis de tráfico y monitoreo de eventos/logs** en un entorno propio, simulado o autorizado.

---

## Actividades de la guía a cubrir

### Actividad 6 — Seguridad en redes LAN e inalámbricas
- [ ] **6.1** Diseñar o simular una red LAN básica acorde al escenario (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
- [ ] **6.2** Incluir en la topología (según alcance): router, switch, equipos finales, servidor (integrando web/BD), punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall/reglas de filtrado y conexión a internet simulada.
- [ ] **6.3** Identificar amenazas y problemáticas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos desactualizados, configuraciones por defecto y propagación de malware.
- [ ] **6.4** Proponer o aplicar controles LAN: segmentación VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y hardening.
- [ ] **6.5** Diseñar o analizar una red inalámbrica segura: SSID, autenticación, cifrado WPA2 o WPA3, contraseña robusta, separación de red de invitados, ubicación de puntos de acceso, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- [ ] **6.6** Comparar configuraciones inalámbricas **inseguras vs. seguras** (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### Actividad 7 — Análisis de tráfico, monitoreo y evidencias técnicas
- [ ] **7.1** Utilizar Wireshark, herramientas internas del simulador, registros de sistema o equivalentes en un entorno propio, simulado o autorizado.
- [ ] **7.2** Capturar o analizar tráfico básico: ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y pruebas internas del simulador.
- [ ] **7.3** Interpretar los resultados observados: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- [ ] **7.4** Complementar, cuando sea posible, con herramientas de monitoreo o revisión de logs (Wazuh, logs de SO, eventos del servidor web, logs de BD o equivalentes).
- [ ] **7.5** Documentar capturas claras y explicación técnica de las evidencias obtenidas.

---

## Entregables previstos en esta carpeta

- **`documento-avance/`**: Documento de avance #03 (actualización incremental con las actividades 6 y 7, tablas comparativas, interpretación de paquetes y evidencias).
- **`guion-video/`**: Guion de exposición para el video de avance #03 (recorrido por la topología LAN/Wi-Fi, medidas de segmentación y demostración de capturas de tráfico/logs).
- **`diapositivas/`**: Presentación visual de apoyo para exponer la Entrega 03.
- **`evidencias/`**: Archivos fuente de simulación (ej.: `.pkt` o diagramas), capturas de red/Wireshark, tabla de análisis de paquetes, capturas de monitoreo/logs y comparativa Wi-Fi.

## Lo que deja listo para la Entrega 04

- Todos los componentes técnicos (organización, riesgos, web, BD, LAN, Wi-Fi, tráfico y monitoreo) terminados y evidenciados para unificarlos en la propuesta integral y el cierre de la semana 16.

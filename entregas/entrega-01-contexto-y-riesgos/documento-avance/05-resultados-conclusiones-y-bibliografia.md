# 5. Resultados parciales, conclusiones y bibliografía (Entrega 01)

## 5.1. Resultados obtenidos en la Entrega 01

1. **Caracterización realista del GADIPMC:** Se documentó la estructura real del municipio a partir de LOTAIP noviembre 2026 (2 sedes físicas, **433 servidores/trabajadores**, 20 unidades/direcciones, 0 adquisiciones de TI registradas en el Numeral 8 del mes y un equipo de **8 personas en la Dirección de TIC**), modelando de forma ética —sin escaneos— una infraestructura interna acorde a un municipio pequeño con presupuesto ajustado y controles escasos.
2. **Brecha de servicios digitales:** Se constató que la ciudadanía puede consultar impuestos y avalúos (`impuestos.gadipmc.gob.ec`), pero **no cuenta con pago en línea funcional**, lo que obliga a desplazarse presencialmente a ventanillas y eleva la importancia de la disponibilidad interna.
3. **Inventario, diagrama y riesgos:** Se clasificaron **16 activos** (10 críticos, 5 altos, 1 medio), se elaboró el diagrama realista en Mermaid, se definieron **12 controles estándar de bajo costo** alineados a ISO/IEC 27001/27002:2022, NIST CSF 2.0, ISO/IEC 27005:2022, EGSI v3.0, LOPDP y LOTAIP, y se construyó una matriz de **14 riesgos** con **3 riesgos críticos inmediatos** (`R-01` phishing/credenciales, `R-02` ransomware/backups y `R-03` ataques web/BD).

## 5.2. Conclusiones de la primera etapa

- En municipios pequeños con escasa inversión en seguridad informática, el mayor riesgo no proviene solo de ataques sofisticados, sino de brechas básicas estándar: ausencia de MFA, respaldos en la misma red, red plana, mantenimiento reactivo de CMS y alta rotación temporal (23,3%).
- No se requieren inversiones millonarias para reducir drásticamente el riesgo inicial: medidas estándar y gratuitas (MFA, backups automáticos desconectados, consultas preparadas, mínimo privilegio en BD, VLANs en equipos existentes y offboarding coordinado) atacan directamente los riesgos críticos.
- Esta línea base realista deja preparado el escenario para la **Entrega 02**, donde se simulará de forma controlada un módulo web tipo consulta/teletrámites y su base de datos aplicando controles estándar de desarrollo seguro.

---

## 5.3. Bibliografía (Norma APA 7.ª edición — publicaciones ≤ 5 años)

International Organization for Standardization, & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization, & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). https://www.iso.org/standard/75652.html

International Organization for Standardization, & International Electrotechnical Commission. (2022c). *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* (ISO/IEC 27005:2022). https://www.iso.org/standard/80585.html

Ministerio de Telecomunicaciones y de la Sociedad de la Información. (2024). *Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003: Esquema Gubernamental de Seguridad de la Información (EGSI) v3.0* (Registro Oficial Tercer Suplemento Nro. 509, 1 de marzo de 2024). https://www.gobiernoelectronico.gob.ec/

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper NIST CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

Presidencia de la República del Ecuador. (2023). *Decreto Ejecutivo Nro. 904: Reglamento General a la Ley Orgánica de Protección de Datos Personales* (Registro Oficial Tercer Suplemento Nro. 435, 13 de noviembre de 2023).

Presidencia de la República del Ecuador. (2024). *Decreto Ejecutivo Nro. 124: Reglamento General a la Ley Orgánica de Transparencia y Acceso a la Información Pública* (Registro Oficial Suplemento Nro. 484, 24 de enero de 2024).

The OWASP Foundation. (2025). *OWASP Top 10:2025 — The Ten Most Critical Web Application Security Risks*. https://top10.owasp.org/2025/

*(Registro de fuentes primarias: [`../evidencias/05-registro-fuentes-publicas.md`](../evidencias/05-registro-fuentes-publicas.md).)*

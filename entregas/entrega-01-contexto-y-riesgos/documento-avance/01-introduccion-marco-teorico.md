# 1. Introducción y fundamentación teórica

## 1.1. Antecedentes y justificación

Las instituciones públicas locales gestionan información crítica para la ciudadanía, incluyendo datos personales, registros catastrales, obligaciones tributarias, trámites administrativos y documentación oficial. En el caso de los Gobiernos Autónomos Descentralizados (GAD) del Ecuador, la transformación digital avanza de manera progresiva: muchas entidades ya ofrecen portales informativos y módulos de consulta ciudadana, pero aún mantienen procesos presenciales críticos —como el pago en ventanilla de impuestos municipales— que demandan mayor madurez tecnológica y garantías sólidas de ciberseguridad para habilitarse de forma segura en línea.

Fortalecer la seguridad de la información en el sector público no solo protege la continuidad operativa frente a amenazas como el *phishing*, el *ransomware* o los ataques a aplicaciones web, sino que también responde al marco normativo ecuatoriano vigente, particularmente a la **Ley Orgánica de Protección de Datos Personales (LOPDP)** y su Reglamento (Presidencia de la República del Ecuador, 2023), a la **Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)** reformada en 2023 (Presidencia de la República del Ecuador, 2024) y al **Esquema Gubernamental de Seguridad de la Información (EGSI v3.0)** emitido por el Ministerio de Telecomunicaciones y de la Sociedad de la Información (MINTEL, 2024).

En esta primera entrega de la Guía de Prácticas #01 se caracteriza el entorno real del **Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (GADIPMC)** a partir de fuentes públicas oficiales (corte LOTAIP noviembre de 2026) y se modela académicamente su arquitectura interna de TI para analizar fundamentos, estándares y riesgos iniciales.

## 1.2. Fundamentación teórica

La **seguridad de la información** busca preservar la confidencialidad, integridad y disponibilidad de los activos de información mediante un enfoque sistemático basado en la gestión de riesgos (International Organization for Standardization [ISO] & International Electrotechnical Commission [IEC], 2022a). Para materializar estos objetivos, la norma **ISO/IEC 27002:2022** organiza los controles en cuatro grandes categorías —organizacionales, de personas, físicos y tecnológicos— adaptables al tamaño y contexto de cada entidad (ISO & IEC, 2022b).

De forma complementaria, el **Marco de Ciberseguridad del NIST (CSF 2.0)** propone seis funciones continuas —*Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar*— que permiten a las organizaciones alinear las decisiones técnicas con la gestión institucional del riesgo (Pascoe et al., 2024). En el ámbito específico de la evaluación de amenazas y vulnerabilidades, **ISO/IEC 27005:2022** orienta la identificación de activos, amenazas, vulnerabilidades, consecuencias y criterios de priorización para seleccionar medidas de tratamiento proporcionales al riesgo (ISO & IEC, 2022c).

Finalmente, dado que los municipios exponen servicios web ciudadanos para consultas y trámites, resulta indispensable incorporar referencias de seguridad aplicativa como el **OWASP Top 10:2025**, que sintetiza los riesgos más críticos en aplicaciones web —entre ellos el control de acceso roto, las fallas criptográficas, la inyección y la configuración insegura— como insumo preventivo para el desarrollo y operación segura (The OWASP Foundation, 2025).

---

*Referencias completas de esta sección en [`05-resultados-conclusiones-y-bibliografia.md`](05-resultados-conclusiones-y-bibliografia.md).*

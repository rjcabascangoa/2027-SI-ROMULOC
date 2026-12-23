# 2. Actividad 1 — Caracterización del entorno organizacional y activos de información

## 2.1. Selección del entorno organizacional (1.1)

Se seleccionó una **organización pública real** complementada con un **escenario técnico interno realista modelado académicamente**: el **Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (GADIPMC)**, ubicado en el cantón Cayambe, provincia de Pichincha, Ecuador.

## 2.2. Contexto general de la organización (1.2)

De acuerdo con la información pública oficial verificada en el Portal Nacional de Transparencia (corte **noviembre de 2026**, entidad ID `973`) y en el sitio institucional `https://municipiocayambe.gob.ec/`, el contexto del GADIPMC es el siguiente:

- **Nombre oficial:** Gobierno Autónomo Descentralizado Intercultural y Plurinacional del Municipio de Cayambe (`GADIPMC`) — RUC `1760003680001`.
- **Actividad principal:** Gobierno local y administración municipal del cantón Cayambe (planificación territorial, avalúos y catastros, recaudación tributaria local, obras públicas, gestión ambiental, turismo, seguridad ciudadana y trámites administrativos).
- **Sedes físicas y usuarios internos:** **433 servidores y trabajadores** registrados en noviembre de 2026 (Numerales 2 y 3 LOTAIP), distribuidos en dos sedes:
  - **Sede Matriz (`Terán S0-54 y Sucre`):** 347 registros (80,1%).
  - **Segunda Sede (`Rocafuerte y Bolívar`):** 86 registros (19,9%).
  - *Desglose por régimen laboral:* 215 en Código del Trabajo (indefinido), 215 en LOSEP (85 permanentes, 69 ocasionales, 29 provisionales, 18 de libre nombramiento y 14 de período fijo) y 3 en LOCS (ocasionales). Destaca que **101 puestos (23,3%)** son temporales/provisionales, lo cual exige controles formales de altas y bajas.
- **Usuarios externos:** Ciudadanos, contribuyentes, propietarios de predios, comerciantes y actores locales que consultan información o acuden a realizar pagos y trámites presenciales.
- **Áreas o departamentos (Numeral 1.1 — Estructura orgánica funcional):**
  - *Gobierno y dirección:* Concejo Municipal y Alcaldía.
  - *Procesos sustantivos (operativos):* Planificación y Ordenamiento Territorial, Obras Públicas, Avalúos y Catastros, Ambiente, Desarrollo Productivo y Emprendimientos, Turismo y Patrimonio, Participación Ciudadana, Seguridad Ciudadana y Unidad de Fiscalización (más la Junta Cantonal de Protección de Derechos).
  - *Procesos adjetivos de asesoría:* Auditoría Interna, Procuraduría Síndica, Planificación y Gestión Estratégica, Comunicación Social y **Dirección de Tecnologías de la Información y Comunicación (TIC)** (8 funcionarios distribuidos en *Administración de Servicios y Componentes de TI* y *Diseño e Implementación de TI y Soporte Técnico*).
  - *Procesos adjetivos de apoyo:* Administrativa, Financiera, Administración del Talento Humano y Secretaría General y de Concejo.
- **Servicios tecnológicos y sistemas de información principales:**
  - *Observados públicamente:* Portal institucional (`https://municipiocayambe.gob.ec/` en WordPress + Divi 4.27.0), módulo tributario/catastral y teletrámites (`https://impuestos.gadipmc.gob.ec/`), sistema documental interno (`https://sisdoc.gadipmc.gob.ec`), portal LOTAIP (`https://lotaip.municipiocayambe.gob.ec/`), correo corporativo (`@gadipmc.gob.ec`) y canal de WhatsApp (`+593 99 632 9084`).
  - *Limitación de servicios digitales:* Aunque el portal permite **consultar** impuestos, avalúos e IRM/ICUS, **no ofrece cobro de impuestos en línea** (el botón de recaudación bancaria en portada carece de enlace asignado), obligando a los usuarios a **desplazarse en sitio** a las sedes municipales o puntos autorizados para cancelar sus obligaciones.
  - *Escenario interno modelado (realidad de municipio pequeño):* Con **8 especialistas de TIC para 433 usuarios** (~1:54) y **0 contrataciones de TI registradas en el Numeral 8 de noviembre de 2026**, se modela una infraestructura estándar de presupuesto ajustado: servidores locales con respaldos manuales en la misma red, base de datos relacional central sin WAF, autenticación básica sin MFA obligatorio, antivirus estándar sin EDR y mantenimiento reactivo.
- **Conectividad interna y externa (modelada):** Enlace a internet comercial detrás de un router/firewall básico con reglas NAT mínimas, red LAN plana en sede matriz (sin segmentación VLAN estricta ni 802.1X), Wi-Fi WPA2-PSK con clave compartida y enlace WAN/VPN básico hacia la sede `Rocafuerte y Bolívar`.
- **Necesidades de protección de la información:** Proteger datos personales y tributarios de contribuyentes (LOPDP), resguardar la integridad de avalúos, recaudación en ventanilla y documentos en SISDOC, asegurar la disponibilidad de la atención presencial y sentar bases estándar de seguridad antes de habilitar cobros en línea.

## 2.3. Identificación y clasificación de activos de información (1.3 y 1.4)

Se inventariaron **16 activos de información** cubriendo las categorías de la guía, valorados en **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)** (escala 1–3). Detalle completo en [`../evidencias/01-inventario-activos.md`](../evidencias/01-inventario-activos.md):

| Nivel de criticidad | Cantidad | Activos representativos |
| :---: | :---: | :--- |
| **Crítico (8–9)** | 10 | Datos personales/tributarios (`ACT-01`), BD catastral/tributaria (`ACT-02`), `impuestos.gadipmc.gob.ec` (`ACT-03`), `sisdoc.gadipmc.gob.ec` (`ACT-04`), Autenticación/identidad (`ACT-05`), Expedientes y nómina (`ACT-06`), Servidores matriz (`ACT-07`), Red LAN inter-sede (`ACT-08`), Correo/nube (`ACT-09`) y Backups (`ACT-14`) |
| **Alto (6–7)** | 5 | Portal WordPress (`ACT-10`), Portal LOTAIP (`ACT-11`), Estaciones de trabajo (`ACT-12`), Red Wi-Fi (`ACT-13`) y Móviles/WhatsApp (`ACT-15`) |
| **Medio (4–5)** | 1 | Enlaces a sistemas externos como Contraloría y Geoportal Sigtierras (`ACT-16`) |

## 2.4. Diagrama general del entorno tecnológico (1.5)

El diagrama general en Mermaid —reflejando la infraestructura realista con controles escasos y las brechas detectadas— se encuentra en [`../evidencias/02-diagrama-entorno-tecnologico.md`](../evidencias/02-diagrama-entorno-tecnologico.md).

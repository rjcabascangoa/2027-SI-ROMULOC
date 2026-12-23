# Evidencia 02 — Diagrama general del entorno tecnológico (Actividad 1.5)

El diagrama integra los componentes **observados públicamente** (corte LOTAIP noviembre 2026 y portal municipal) junto con un **escenario interno realista y modelado** propio de un municipio pequeño con **bajo presupuesto, escasa inversión en ciberseguridad y controles estándar mínimos** *(sin asumir herramientas empresariales costosas como NGFW, EDR, SIEM o respaldos inmutables en la nube)*.

> **Nota ética:** La infraestructura interna no se escaneó ni probó. Los elementos internos se modelan académicamente reflejando una operación municipal estándar con recursos limitados (8 técnicos de TIC para 433 funcionarios y 2 sedes, y 0 adquisiciones de TI registradas en el Numeral 8 de noviembre 2026).

```mermaid
flowchart TB
    subgraph EXT["Usuarios y Servicios Externos (Internet)"]
        CIUD["Ciudadanos / Contribuyentes<br/>(Consultas web HTTPS y pago presencial)"]
        DPE["Portal DPE Transparencia<br/>transparencia.dpe.gob.ec/entidades/973"]
        CGE["Contraloría General del Estado<br/>servicios.contraloria.gob.ec:4443"]
        GEO["Geoportal Sigtierras (HTTP)<br/>geoportal.agricultura.gob.ec"]
        VINC["Entidades Vinculadas<br/>rpcayambe.gob.ec / cayambeturismo.gob.ec"]
        MAIL["Correo Institucional Externo/Webmail<br/>(@gadipmc.gob.ec)"]
    end

    ISP["Enlace a Internet Institucional<br/>(ISP comercial - modelado)"]
    RTR["Router de Borde / Firewall Básico<br/>(Reglas NAT mínimas, sin WAF ni IPS - modelado)"]

    subgraph PUB["Servicios Web Expuestos (Sin DMZ estricta / Hosting básico - modelado)"]
        WEB["Portal Institucional<br/>municipiocayambe.gob.ec<br/>(WordPress + Divi 4.27.0)"]
        IMP["Impuestos y Teletrámites<br/>impuestos.gadipmc.gob.ec<br/>(Solo consultas; sin cobro online)"]
        LOT["Portal LOTAIP<br/>lotaip.municipiocayambe.gob.ec"]
    end

    subgraph SEDE1["Sede Matriz — Terán S0-54 y Sucre (347 funcionarios)"]
        SW1["Red LAN Plana / Switches Básicos<br/>(Sin VLANs estrictas ni 802.1X - modelado)"]
        subgraph SRV["Servidores Internos (Cuarto con llave estándar - modelado)"]
            SIS["SISDOC Documental<br/>sisdoc.gadipmc.gob.ec"]
            DB["Base de Datos Central<br/>(Catastro, Tributaria, Trámites)"]
            BKP["Respaldos Locales / Disco Externo<br/>(Copia manual en misma red - modelado)"]
        end
        subgraph AREAS1["Estaciones de Trabajo (347 registros, antivirus estándar)"]
            TIC["Dirección de TIC (8 pers.)<br/>(Soporte, redes y sistemas)"]
            GOB["Alcaldía, Concejo y Asesoría"]
            APO["Apoyo: Financiera (ventanillas),<br/>Admin., Talento Humano y Secretaría"]
            OPE1["Sustantivas: Catastro, Obras Púb.,<br/>Planif. OT, Ambiente, Turismo, etc."]
        end
        WIFI1["AP Wi-Fi Estándar (WPA2-PSK)<br/>(Contraseña compartida / sin aislamiento - modelado)"]
    end

    subgraph SEDE2["Sede 2 — Rocafuerte y Bolívar (86 funcionarios)"]
        SW2["Router / Switch Básico Sede 2<br/>(Modelado)"]
        OPE2["Equipos de Áreas Operativas<br/>y Atención al Público"]
        WIFI2["AP Wi-Fi Básico Sede 2<br/>(Modelado)"]
    end

    CIUD -->|"HTTPS (consulta)"| ISP
    ISP --- RTR
    RTR <-->|"HTTPS"| DPE
    RTR <-->|"HTTPS :4443"| CGE
    RTR -.->|"HTTP (enlace sin cifrar)"| GEO
    RTR <-->|"HTTPS"| VINC
    RTR <-->|"SMTP/HTTPS"| MAIL

    RTR --> PUB
    PUB -->|"Conexión directa / básica"| DB
    RTR --- SW1

    SW1 --- SRV
    SW1 --- AREAS1
    SW1 --- WIFI1

    SIS --> DB
    DB --> BKP

    RTR <-->|"Enlace WAN / VPN básica (Modelado)"| SW2
    SW2 --- OPE2
    SW2 --- WIFI2
```

## Elementos cubiertos y brechas realistas identificadas (Actividad 1.5)

| Elemento de la guía | Situación modelada (bajo presupuesto / controles escasos) | Controles estándar propuestos (para entregas siguientes) |
| :--- | :--- | :--- |
| **Usuarios** | 433 funcionarios internos (23,3% temporales) + ciudadanos que acuden a pagar presencialmente | MFA en cuentas críticas, política básica de contraseñas y bajas oportunas |
| **Áreas** | 20 unidades/direcciones atendidas por solo 8 técnicos TIC | Asignación de roles mínimos (RBAC) por dirección |
| **Red LAN** | Red plana en matriz y enlace básico hacia sede 2, sin VLANs ni bloqueo de puertos | Segmentación VLAN básica (Servidores, Admin/Financiero, Operativo, Invitados) y ACLs en router/switch |
| **Red inalámbrica** | Wi-Fi WPA2-PSK con clave compartida y sin red de invitados separada | Separar SSID institucional vs. invitados y desactivar WPS |
| **Servidores y BD** | Acceso directo desde apps web, respaldos locales en la misma red y cuarto con llave común | Respaldo automatizado con copia desconectada, bitácora física de acceso y mínimo privilegio en BD |
| **Aplicación web** | Portales WordPress/PHP expuestos con mantenimiento reactivo y sin WAF | Actualización periódica, consultas preparadas, validación de entradas y cabeceras HTTPS |
| **Conexión a internet** | Router/firewall básico con reglas mínimas | Reglas de filtrado entrada/salida (deny-all por defecto) y monitoreo básico de logs |

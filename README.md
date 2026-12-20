<p align="center">
  <img src="assets/banner.png" alt="Kerwil Gil — Ing. Telecomunicaciones, Lic. Gerencia de Comercio Electrónico, Master AI, Software & Systems, Automation, Networking, SaaS, OSINT" width="100%" />
</p>

---

# 👋🏻 Hola, soy Kerwil Gil

**Ing. Telecomunicaciones · Lic. Gerencia de Comercio Electrónico · Master AI**

Construyo software, agentes de IA, infraestructura y automatización. Me especializo en sistemas locales-first, herramientas de diagnóstico de red, plataformas SaaS multi-tenant y soluciones de inteligencia asistida para conocimiento y contenido.

---

## 🎯 Áreas principales

| Área | Enfoque |
|------|---------|
| 🤖 **AI Engineering** | Agentes autónomos, RAG, voice AI, computer vision, LLM orchestration |
| ⚙️ **Software & Systems** | Arquitectura limpia, domain-driven design, testing riguroso, CI/CD |
| 🔄 **Automation** | n8n, workflows, bots, pipelines, task orchestration |
| 📡 **Networking & Infrastructure** | BGP/RPKI, packet analysis, diagnostics, monitoring, MikroTik, Cloudflare |
| ☁️ **SaaS / Cloud** | Multi-tenant, PostgreSQL, Redis, Stripe, Docker, self-hosted |
| 🕵️ **OSINT / Network Intelligence** | BGP looking glass, threat feeds, ASN/GeoIP, certificate transparency |

---

## 🚀 Proyectos públicos

### 🎬 [Snipra Video](https://github.com/kerwilgil/snipra-video)
**Editor y procesador de video local-first.** Convierte material en clips, subtítulos y composiciones, con análisis asistido por IA opcional y extensión para navegadores Chromium.

- **Stack:** Python, FastAPI, React, TypeScript, FFmpeg y SQLite.
- **Funciones:** ingesta de medios, procesamiento y exportación de clips, catálogo dinámico NVIDIA NIM y flujos de trabajo locales.
- **Última versión estable publicada:** **v1.0.0 para macOS Apple Silicon (ARM64) y Ubuntu 24.04 amd64** · [Release oficial](https://github.com/kerwilgil/snipra-video/releases/tag/v1.0.0) · [Descargar Snipra.app (ZIP)](https://github.com/kerwilgil/snipra-video/releases/download/v1.0.0/snipra-macos-1.0.0-arm64.zip) · [Verificar SHA-256](https://github.com/kerwilgil/snipra-video/releases/download/v1.0.0/SHA256SUMS).
- **Instalación:** macOS 27.0 o superior, solo Apple Silicon; firma ad-hoc **sin notarización de Apple**, requiere autorización manual de Gatekeeper. Windows se utiliza desde el código fuente; sin build macOS Intel.
- **Ubuntu 24.04 amd64:** [Descargar DEB](https://github.com/kerwilgil/snipra-video/releases/download/v1.0.0/snipra_1.0.0_amd64.deb) · [Verificar SHA-256](https://github.com/kerwilgil/snipra-video/releases/download/v1.0.0/snipra_1.0.0_amd64.deb.sha256).
- **Proyecto y documentación:** [Repositorio y capturas](https://github.com/kerwilgil/snipra-video) · [Caso de estudio de IA](https://github.com/kerwilgil/snipra-video/blob/main/docs/AI_CASE_STUDY.md).

### 📡 [TRAZIP](https://github.com/kerwilgil/trazip-network)
**Herramienta de escritorio para diagnóstico y análisis defensivo de redes y VoIP.** Integra análisis de tráfico, capturas PCAP, inteligencia de red y herramientas para investigación técnica.

- **Stack:** Go, Wails, React y TypeScript.
- **Funciones:** conectividad, PCAP/PCAPNG, DNS, BGP, OSINT y análisis SIP/RTP, según capacidades de la plataforma.
- **Última versión estable:** **v1.1.0** · [Release oficial](https://github.com/kerwilgil/trazip-network/releases/tag/v1.1.0).
- **Windows x64:** [Instalador Setup](https://github.com/kerwilgil/trazip-network/releases/download/v1.1.0/TRAZIP-1.1.0-Setup.exe) · [Portable ZIP](https://github.com/kerwilgil/trazip-network/releases/download/v1.1.0/TRAZIP-1.1.0-portable.zip) (contiene `TRAZIP.exe`; no se distribuye por separado).
- **macOS Apple Silicon (ARM64):** [Descargar ZIP](https://github.com/kerwilgil/trazip-network/releases/download/v1.1.0/TRAZIP-macos-1.1.0-arm64.zip) · distribución sin notarización de Apple; requiere autorización manual de Gatekeeper. No hay versión Intel validada.
- **Ubuntu 24.04 amd64:** [Descargar DEB](https://github.com/kerwilgil/trazip-network/releases/download/v1.1.0/trazip_1.1.0_amd64.deb) · sin captura en vivo, escaneo Wi-Fi ni actualización automática.

### 🎵 [PlaylistAI](https://github.com/kerwilgil/PlaylistAI)
**Generador y analizador de playlists para Spotify mediante IA.** Convierte ideas, estados de ánimo o conceptos en listas de reproducción con canciones verificadas contra el catálogo real.

- **Stack:** Python, Flask, Spotipy / Spotify Web API, OpenAI y NVIDIA NIM, entre otros proveedores.
- **Funciones:** creación y análisis de playlists, validación de canciones, catálogos dinámicos de modelos OpenAI/NVIDIA, selector accesible y ejecución local. Los tokens de Spotify se mantienen en memoria del servidor.
- **Última versión estable:** **v1.2.0** · [Código fuente](https://github.com/kerwilgil/PlaylistAI) · [Release oficial](https://github.com/kerwilgil/PlaylistAI/releases/tag/v1.2.0).
- **Windows x64:** [Descargar ZIP](https://github.com/kerwilgil/PlaylistAI/releases/download/v1.2.0/PlaylistAI-1.2.0-Windows-x64.zip).
- **macOS Apple Silicon (ARM64):** [Descargar ZIP](https://github.com/kerwilgil/PlaylistAI/releases/download/v1.2.0/PlaylistAI-1.2.0-macOS-arm64.zip) · firma ad-hoc, sin notarización; requiere autorización manual de Gatekeeper. Intel no validado.

### 🧵 [Threads MCP Community](https://github.com/kerwilgil/threads-mcp-community)
**Servidor MCP open source para Meta Threads.** Permite conectar agentes de IA a la cuenta de Threads de cada usuario mediante la API oficial, con autorización humana para publicar.

- **Stack:** Python, Model Context Protocol (MCP), OAuth, Threads API, SQLite y cifrado Fernet.
- **Funciones:** lectura de perfil y publicaciones; creación de posts de texto e imágenes; aprobación previa, idempotencia, prevención de duplicados y supervisor de procesos stdio.
- **Primera release pública:** **v0.1.0** · [Release oficial](https://github.com/kerwilgil/threads-mcp-community/releases/tag/v0.1.0) · [Instalación y documentación](https://github.com/kerwilgil/threads-mcp-community#readme).
- **Uso independiente:** cada usuario configura su propia aplicación Meta y su cuenta; los tokens y registros permanecen locales.

### 💰 [Moneta Lite](https://github.com/kerwilgil/moneta-lite)
**Gestor de finanzas personales self-hosted y de código abierto.** Administra cuentas, movimientos, facturas, tarjetas y suscripciones sin depender de una plataforma SaaS.

- **Stack:** Python, Django 6, SQLite / PostgreSQL.
- **Funciones:** panel financiero, reportes, cola de importaciones con deduplicación y **15 herramientas MCP** de lectura y borradores, sin aprobación automática.
- **Seguridad:** aislamiento financiero por usuario, operaciones contables atómicas y separación física de los módulos Lite/Pro.
- **Última release estable:** **v0.3.1** · [Release oficial](https://github.com/kerwilgil/moneta-lite/releases/tag/v0.3.1) · [Código y documentación](https://github.com/kerwilgil/moneta-lite).

### 🎬 [DaVinci Resolve MCP](https://github.com/kerwilgil/davinci-resolve-mcp)
**Servidor MCP para automatizar DaVinci Resolve** mediante herramientas estructuradas, sin depender de clics o automatización visual de la interfaz.

- **Stack:** Python, Model Context Protocol (MCP), API de DaVinci Resolve.
- **Funciones:** inspección de proyectos, edición de timelines, gestión de medios, operaciones de color y renders.
- **Enfoque:** ejecución local, autenticación del bridge y pruebas automatizadas.
- **Alcance actual:** 36 herramientas MCP disponibles por defecto, 119 experimentales opcionales y 7 ML no disponibles.
- **Estado:** correcciones de seguridad integradas en `main` ([PR #1](https://github.com/kerwilgil/davinci-resolve-mcp/pull/1)), CI multiplataforma 7/7. **v1.0.0 no publicada**; falta validar la versión actual con DaVinci Resolve real ([checklist](https://github.com/kerwilgil/davinci-resolve-mcp/issues/2)).

---

## ☕ Apoya el desarrollo open source

Si alguna de estas herramientas te resulta útil, puedes apoyar voluntariamente su mantenimiento y nuevas mejoras mediante **[GitHub Sponsors](https://github.com/sponsors/kerwilgil)**. El código público seguirá disponible independientemente de las aportaciones.

---

## 🤝 Contribuciones a proyectos open source

Algunos **pull requests que propuse y que fueron integrados** en proyectos de terceros:

| Proyecto | Contribución | Resultado |
|---|---|---|
| **OpenMausBot** | [#2405 — Portapapeles fiable en escritorio local y remoto](https://github.com/milind-soni/OpenMausBot/pull/2405) | ✅ Merged |
| **Argos-Auditor** | [#1 — Correcciones a Codex, referencias de skills y seguridad](https://github.com/joseabrer/Argos-Auditor/pull/1) | ✅ Merged |
| **Argos-Auditor** | [#2 — Detección de Claude Code y límite de tamaño del prompt](https://github.com/joseabrer/Argos-Auditor/pull/2) | ✅ Merged |

[Ver todos mis pull requests](https://github.com/search?q=is%3Apr+author%3Akerwilgil&type=pullrequests) · [Ver PR en los que he participado](https://github.com/search?q=is%3Apr+involves%3Akerwilgil&type=pullrequests)

---

## 🧪 Proyectos en desarrollo

- **🔴 MARTE:** agente y framework de IA en desarrollo. No se presenta como producto terminado ni como release pública estable.
- **📞 KryoSIP (En Desarrollo):** aplicación de escritorio tipo **softphone SIP/VoIP empresarial**, desarrollada con **Flutter y PJSIP**. Orientada a gestionar cuentas SIP, llamadas, contactos, historial y mensajería. Su desarrollo se centra en **Windows**; macOS e iOS son objetivos pendientes de validación. **Sin release pública**.

---

## 🛠️ Stack tecnológico

> Tecnologías con las que trabajo. No todas forman parte de los proyectos públicos destacados.

### Lenguajes & Runtimes
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=flat)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=flat)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white&style=flat)

### Frameworks & Librerías
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white&style=flat)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black&style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=flat)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white&style=flat)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white&style=flat)

### Datos & Infraestructura
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=flat)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=flat)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white&style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white&style=flat)

### Networking & Sistemas
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=flat)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white&style=flat)
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white&style=flat)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white&style=flat)
![MikroTik](https://img.shields.io/badge/MikroTik-0096D6?logo=mikrotik&logoColor=white&style=flat)
![Fortinet](https://img.shields.io/badge/Fortinet-EE3124?logo=fortinet&logoColor=white&style=flat)

### CI/CD & Automatización
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white&style=flat)
![n8n](https://img.shields.io/badge/n8n-EA4D5C?logo=n8n&logoColor=white&style=flat)

---

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kerwilgil&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="GitHub Stats" height="160" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kerwilgil&layout=compact&theme=tokyonight&hide_border=true&langs_count=10" alt="Top Languages" height="160" />
</p>

> *Nota: Las tarjetas dependen de un servicio externo (vercel.app) que puede estar temporalmente no disponible. Si no se visualizan, el servicio está caído y se restaurará automáticamente.*

---

<p align="center">
  <sub>Software práctico · IA, automatización, redes e infraestructura · Local-first cuando aporta privacidad y control</sub>
</p>
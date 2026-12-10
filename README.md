<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="header-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="header-light.png">
    <img alt="Omar Yesid Fonseca Quiroga. Backend & Full Stack Development, Software Engineering, Software Architecture, AI Integration. Tecnólogo en Análisis y Desarrollo de Software (SENA) y estudiante de Ingeniería de Software en etapa final. Bogotá, Colombia." src="header-light.png" width="100%">
  </picture>
</div>

<p align="center">
  <b>Backend &amp; Full Stack Development | Software Engineering | Software Architecture | AI Integration</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omaryesidfonseca/"><b>LinkedIn</b></a> ·
  <a href="#portfolio">Portfolio</a> ·
  <a href="#ai-assisted-development">AI-assisted development</a> ·
  <a href="#stack">Stack</a> ·
  <a href="#education--certifications">Education</a>
</p>

## About

> **Transformo problemas empresariales y necesidades reales en soluciones digitales mediante ingeniería de software, arquitectura, automatización e inteligencia artificial.**

Soy **Tecnólogo en Análisis y Desarrollo de Software (SENA)** y estudiante de **Ingeniería de Software** en etapa final. Mi perfil es el de un desarrollador backend y full stack de nivel junior, con criterio de ingeniería.

Vengo del mundo operativo: caja, facturación, conciliaciones, inventarios, análisis de datos y excelencia operacional. Por eso empiezo por entender el proceso antes de elegir la tecnología.

**Proceso → problema → requisitos verificables → diseño → código y pruebas → mejora.**

Una regla de negocio explícita se puede probar; una regla escondida en el código es mucho más difícil de verificar. Ese es el centro de mi enfoque.

## Portfolio

### KORE Station — *Enterprise Software · Active Development*

Plataforma para estaciones de servicio, pensada para centralizar registros operativos, conciliaciones y autorizaciones. Nació de necesidades reales que identifiqué como auxiliar administrativo y contable (2021–2024). Es mi proyecto propio de software empresarial. **Proyecto privado en desarrollo:** no publico código ni documentación; hay demostración técnica bajo solicitud.

```mermaid
flowchart LR
    P["<b>Prototipo previo</b><br/>implementado"] --> R["<b>Etapa actual</b><br/>recuperación y<br/>estabilización"]
    R -.-> T["<b>Arquitectura objetivo</b><br/>en construcción"]
    classDef done fill:#BFEDE8,stroke:#0B7A71,stroke-width:2px,color:#14232F;
    classDef now fill:#FFFFFF,stroke:#0E4D64,stroke-width:2px,color:#14232F;
    classDef plan fill:#F3F6F8,stroke:#51606E,stroke-width:2px,stroke-dasharray:6 4,color:#14232F;
    class P done;
    class R now;
    class T plan;
```

| Estado | Contenido |
|---|---|
| **Prototipo previo** | Arquitectura por capas, JWT, RBAC, middleware, validaciones y pruebas de backend con Jest y Supertest. |
| **Etapa actual** | Recuperación, reestructuración y estabilización: reglas de negocio explícitas, separación de responsabilidades, modelado de datos, seguridad y pruebas. |
| **Arquitectura objetivo (en construcción)** | Monolito modular, Clean Architecture, DDD, TypeScript, PostgreSQL y aislamiento multiempresa. |
| **Funcionalidades previstas** | Turnos, ventas, caja, cierres, conciliaciones, usuarios y permisos, gestión documental. |

### URB Street — *Full Stack Web Application*

Catálogo comercial para un negocio de ropa urbana, **entregado a un cliente y desplegado**. Incluye ocho categorías, gestión de productos e imágenes por parte del cliente y contacto por WhatsApp. Proyecto freelance, agosto–septiembre de 2026.

**Stack:** React · TypeScript · Vite · Tailwind CSS · Supabase (PostgreSQL) · Cloudflare  
**Enlaces:** [Demo](https://urb-street.urb-street1142.workers.dev) · [Repository](https://github.com/omar-fonseca/urb-street)

### OPEX LÍDER — *Interactive Digital Book*

Libro digital sobre liderazgo y excelencia operacional, con visualizaciones interactivas 3D. Desplegado y en evolución (2026). Tiene integración continua con auditoría de dependencias y pruebas de regresión en navegador.

**Stack:** Astro · TypeScript · CSS · GitHub Actions · Playwright  
**Enlaces:** [Demo](https://opex-lider.devbox1000.workers.dev) · [Repository](https://github.com/omar-fonseca/opex-lider)

### Autolavado Ops — *Backend Engineering & CI/CD Practice Project*

Proyecto personal de práctica para aprender a construir y operar un backend de forma reproducible. **No es un sistema en producción ni un producto para un cliente.**

- API REST con Node.js y Express sobre MySQL.
- Migraciones de base de datos versionadas.
- Usuarios de base de datos con privilegios mínimos.
- Docker Compose con *healthchecks* y contenedor que no se ejecuta como root.
- GitHub Actions que levanta el entorno y verifica un endpoint de la API.
- Pruebas de integración de la API incluidas en el repositorio; el pipeline no las ejecuta.
- Jenkinsfile incluido en el repositorio.

**Stack:** Node.js · Express · MySQL · Docker Compose · GitHub Actions · Jenkins  
**Enlace:** [Repository](https://github.com/omar-fonseca/autolavado-ci)

## AI-Assisted Development

Uso la inteligencia artificial como herramienta de ingeniería, no como sustituto del criterio. Mi enfoque es la **integración aplicada** de IA al desarrollo de software, no la investigación de modelos.

- **Agentes:** trabajo con Cursor, Claude Code, Google Antigravity y Grok para implementación, documentación y revisión.
- **Skills y reglas de proyecto:** defino instrucciones y límites por proyecto para que el agente trabaje con contexto y criterios claros.
- **Revisión humana:** cada cambio se revisa y se verifica antes de integrarlo.
- **Documentación:** registro decisiones, alcance y estado real del proyecto.

## Stack

Tres grupos, para distinguir lo que **he usado en proyectos o experiencias verificables**, lo que **estoy consolidando como conocimiento de ingeniería** y lo que **estoy aprendiendo**.

### Applied Technologies

- **Backend:** Node.js · Express · JavaScript · TypeScript · APIs REST · middleware
- **Frontend:** React · Astro · HTML5 · CSS3 · Tailwind CSS · Vite
- **Persistence & Data:** SQL · PostgreSQL (Supabase) · MySQL · MongoDB · modelado relacional y no relacional · Python · Pandas · Excel avanzado · Power BI · ETL · indicadores KPI
- **Architecture:** arquitectura por capas · SOLID
- **DevOps:** Git · GitHub · GitHub Actions (CI) · Docker · Docker Compose
- **Security:** JWT · RBAC · validación de datos · usuarios de base de datos con privilegios mínimos
- **Testing:** Jest · Supertest · Playwright · pruebas de integración
- **AI:** Cursor · Claude Code · Google Antigravity · Grok · agentes, skills y reglas de proyecto · revisión de código asistida por IA
- **Infrastructure:** despliegue en Cloudflare

### Engineering Knowledge

- **Architecture:** Clean Architecture · DDD · TDD · monolito modular
- **Practices:** requisitos verificables · reglas de negocio explícitas
- **DevOps:** CD (entrega continua)
- **Security:** fundamentos de ciberseguridad (Google Cybersecurity Professional Certificate)
- **AI:** formación en inteligencia artificial (Bootcamp de IA, 159 h)

### Currently Learning

- **Architecture & Backend:** microservicios · sistemas distribuidos
- **DevOps:** Jenkins
- **Infrastructure:** AWS · Kubernetes · orquestación avanzada
- **AI:** MCP · RAG · integración de LLM mediante APIs · orquestación de agentes · evaluación de respuestas

## Education & Certifications

- **Ingeniería de Software** — Politécnico Grancolombiano. Etapa final; último semestre previsto de enero a junio de 2027; grado estimado: septiembre de 2027.
- **Tecnólogo en Análisis y Desarrollo de Software (ADSO)** — SENA. Graduado en octubre de 2025.

| Certificación | Entidad | Año |
|---|---|---|
| Google Cybersecurity Professional Certificate (8 cursos) | Google / Coursera | 2025 |
| Bootcamp de Inteligencia Artificial (159 h) | Talento Tech / MinTIC | 2025 |
| Desarrollo Web Front-End (60 h) | Universidad de los Andes / TecAlianza | 2025 |
| Excel intermedio a avanzado (8 h) | Santander Open Academy | 2026 |
| Análisis Exploratorio de Datos en Python (48 h) | SENA | 2023 |

---

<p align="center">
  Disponibilidad inmediata en Bogotá: presencial, híbrido o remoto.<br>
  <a href="https://www.linkedin.com/in/omaryesidfonseca/"><b>Conectemos en LinkedIn</b></a>
</p>

# 🛠️ Herramientas

## Obligatorias

Estas herramientas deben estar instaladas en tu equipo de trabajo:

| Herramienta | Versión mínima | Propósito | Instalación |
|-------------|---------------|-----------|-------------|
| **Git** | 2.40+ | Control de versiones | [git-scm.com](https://git-scm.com) |
| **GitHub CLI** | 2.40+ | Interacción con GitHub | `brew install gh` / `winget install GitHub.cli` |
| **Docker Desktop** | 4.25+ | Contenedores locales | [docker.com](https://docker.com) |
| **VS Code** | Latest | IDE principal | [code.visualstudio.com](https://code.visualstudio.com) |
| **Python** | 3.12+ | Backend services | Via `pyenv` |
| **pyenv** | 2.3+ | Gestión de versiones Python | `brew install pyenv` |
| **Poetry** | 1.7+ | Gestión de dependencias Python | [python-poetry.org](https://python-poetry.org) |
| **Node.js** | 20 LTS | Frontend y servicios Node | Via `nvm` |
| **nvm** | 0.39+ | Gestión de versiones Node | [nvm-sh/nvm](https://github.com/nvm-sh/nvm) |
| **pnpm** | 8.0+ | Package manager (Node) | `npm install -g pnpm` |
| **1Password** | Latest | Gestor de contraseñas | IT lo instala |

## Recomendadas

| Herramienta | Propósito | Instalación |
|-------------|-----------|-------------|
| **Postman** | Testing de APIs | [postman.com](https://postman.com) |
| **DBeaver** | Cliente de base de datos | `brew install --cask dbeaver-community` |
| **Lens** | UI para Kubernetes | [k8slens.dev](https://k8slens.dev) |
| **HTTPie** | HTTP client (terminal) | `brew install httpie` |
| **jq** | Procesamiento de JSON | `brew install jq` |
| **Terraform** | IaC (solo equipo platform) | `brew install terraform` |

## Acceso a herramientas SaaS

| Herramienta | URL | Propósito | Acceso |
|-------------|-----|-----------|--------|
| **GitHub** | github.com/w2m-travel | Código y CI/CD | SSO con Entra ID |
| **Jira** | w2m.atlassian.net | Gestión de proyectos | SSO con Entra ID |
| **Slack** | w2m-travel.slack.com | Comunicación | Invitación por email |
| **Confluence** | w2m.atlassian.net/wiki | Documentación extendida | SSO con Entra ID |
| **Datadog** | app.datadoghq.eu | Monitorización | Solicitar a SRE |
| **LaunchDarkly** | app.launchdarkly.com | Feature flags | Solicitar a Engineering Lead |
| **1Password** | w2m.1password.com | Credenciales compartidas | IT |
| **Azure Portal** | portal.azure.com | Cloud resources | Solicitar a Platform team |
| **Figma** | figma.com/w2m | Diseño UI/UX | Solicitar a Design Lead |

## Canales de Slack importantes

| Canal | Propósito |
|-------|-----------|
| `#general` | Anuncios generales |
| `#dev-help` | Preguntas técnicas |
| `#onboarding` | Ayuda para nuevos miembros |
| `#deploys` | Notificaciones de deploys |
| `#incidencias` | Gestión de incidentes |
| `#ci-failures` | Notificaciones de CI fallido |
| `#dev-cleanup` | Limpieza de ramas y feature flags |
| `#monitoring` | Alertas de monitorización |
| `#random` | Off-topic y diversión |

---

> **Última actualización:** Enero 2026  
> **Responsable:** Engineering Leads + IT

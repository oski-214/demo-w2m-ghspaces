# 📘 Base de Conocimiento Empresarial — W2M Travel Group

Repositorio centralizado con toda la documentación interna de la empresa: normas, procesos, guías de desarrollo, despliegue y onboarding.

> **Propósito:** Servir como fuente única de verdad para todos los equipos técnicos y de producto.

---

## 📂 Estructura del repositorio

| Carpeta | Contenido |
|---------|-----------|
| [`normas/`](normas/README.md) | Código de conducta, políticas de seguridad, datos y nomenclatura |
| [`desarrollo/`](desarrollo/README.md) | Flujo de trabajo, code review, testing, arquitectura |
| [`despliegue/`](despliegue/README.md) | CI/CD, entornos, rollback, monitorización |
| [`onboarding/`](onboarding/README.md) | Guía de bienvenida, setup local, herramientas, accesos |
| [`procesos/`](procesos/README.md) | Sprints, estimación, gestión de dependencias, postmortems |
| [`recursos/`](recursos/README.md) | Glosario, FAQ, contactos |

---

## 🔄 GitHub Actions

| Workflow | Descripción |
|----------|-------------|
| [Validate Docs](.github/workflows/validate-docs.yml) | Valida links rotos y lint de Markdown en cada push |
| [Auto Label Issues](.github/workflows/auto-label-issues.yml) | Etiqueta automáticamente los issues según su contenido |

---

## 🚀 Cómo contribuir

1. Crea una rama desde `main` con el formato `docs/nombre-del-cambio`
2. Realiza tus cambios siguiendo las [convenciones de nomenclatura](normas/convenio-nombres.md)
3. Abre un Pull Request y solicita review de al menos 1 persona
4. Una vez aprobado, haz merge a `main`

Para más detalles, consulta la [guía de flujo de trabajo](desarrollo/flujo-trabajo.md).

---

## 📋 Issues

Usamos issues para rastrear mejoras, bugs en la documentación y solicitudes de onboarding. Consulta las [plantillas de issues](.github/ISSUE_TEMPLATE/) disponibles.

---

## 📞 Contacto

¿Dudas? Consulta la lista de [contactos y roles](recursos/contactos.md) o abre un issue con la etiqueta `question`.

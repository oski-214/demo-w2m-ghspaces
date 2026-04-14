# ❓ FAQ — Preguntas Frecuentes

## General

### ¿Cuál es el horario de trabajo?

Horario flexible con **core hours de 10:00 a 14:00 UTC**. El resto del horario es flexible siempre que se cubran 8 horas diarias y se asista a las ceremonias del equipo.

### ¿Se puede trabajar en remoto?

Sí, modelo **híbrido**: mínimo 2 días en oficina a la semana (martes y jueves recomendados). El resto es remoto. Trabajo 100% remoto disponible previa aprobación del manager.

### ¿Dónde encuentro las políticas de la empresa?

En el directorio [`normas/`](../normas/README.md) de este repositorio.

---

## Desarrollo

### ¿Cómo empiezo a trabajar en un ticket?

1. Asígnate el ticket en Jira
2. Muévelo a "In Progress"
3. Crea una rama siguiendo las [convenciones](../normas/convenio-nombres.md)
4. Sigue el [flujo de trabajo](../desarrollo/flujo-trabajo.md)

### ¿Cuántos approvals necesita mi PR?

- Cambio estándar: **1 approval**
- Infraestructura, seguridad, pagos: **2 approvals**
- Documentación simple: **1 approval**

Más detalles en la [guía de code review](../desarrollo/code-review.md).

### ¿Puedo pushear directamente a `main`?

**No.** Todos los cambios pasan por PR. Sin excepciones. Ver [estrategia de ramas](../desarrollo/branching-strategy.md).

### ¿Qué hago si mi PR es muy grande?

Divídelo en PRs más pequeños. Si no es posible, usa [feature flags](../despliegue/feature-flags.md) para mergear incrementalmente. PRs de > 400 líneas son difíciles de revisar.

### ¿Cuándo escribo tests?

Siempre. Consulta la [estrategia de testing](../desarrollo/testing.md). Como mínimo, unit tests para toda lógica nueva. Integration tests si hay cambios en APIs.

---

## Despliegue

### ¿Cómo se deploya a producción?

El merge a `main` deploya automáticamente a staging. El deploy a producción requiere **aprobación manual** en GitHub Actions. Ver [CI/CD](../despliegue/ci-cd.md).

### ¿Qué hago si mi deploy rompió algo?

1. No entres en pánico
2. Notifica en `#incidencias`
3. Sigue el [procedimiento de rollback](../despliegue/rollback.md)
4. Lo más rápido: desactivar el feature flag si existe

### ¿Cómo puedo ver los logs de producción?

A través de **Datadog** o **Azure Log Analytics**. Necesitas acceso (solicítalo si no lo tienes). Ver [monitorización](../despliegue/monitorizacion.md).

### ¿Quién puede hacer deploy a producción?

Cualquier developer puede aprobar el deploy, pero la aprobación la dan miembros del equipo SRE o Engineering Leads. Para rollbacks de emergencia, cualquier dev con acceso puede actuar.

---

## Accesos

### ¿Cómo pido acceso a un servicio?

Sigue la guía de [accesos](../onboarding/accesos.md). La mayoría se solicitan via issue en este repo o mensaje en Slack.

### ¿Cómo accedo a producción?

Solo SRE y Leads tienen acceso directo a producción. Si necesitas acceso temporal para debugging, solicítalo con justificación. Ver [accesos](../onboarding/accesos.md#según-necesidad).

### Olvidé mi contraseña de 1Password

Contacta a IT (`it@w2m.com`) para resetear tu cuenta. Mientras tanto, puedes usar el SSO de Entra ID para la mayoría de servicios.

---

## Procesos

### ¿Cómo funciona la estimación?

Usamos story points con Planning Poker. Ver [guía de estimación](../procesos/estimacion.md).

### ¿Cada cuánto son los sprints?

Sprints de 2 semanas. Ver [detalle de ceremonias](../procesos/sprints.md).

### ¿Qué es un postmortem?

Un documento blameless que analiza un incidente para prevenir su recurrencia. Ver [guía de postmortem](../procesos/postmortem.md).

### ¿Cómo se actualizan las dependencias?

Dependabot crea PRs automáticos semanalmente. Además, el primer lunes de cada mes se dedica tiempo a actualizar dependencias manualmente. Ver [gestión de dependencias](../procesos/gestion-dependencias.md).

---

## ¿No encuentras tu pregunta?

Pregunta en `#dev-help` en Slack o abre un issue en este repositorio con la etiqueta `question`.

---

> **Última actualización:** Marzo 2026

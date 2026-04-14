# 🔑 Accesos

## Cómo solicitar accesos

### Día 1: Accesos automáticos

Tu manager y IT habrán preparado lo siguiente antes de tu primer día:

- ✅ Cuenta de Microsoft Entra ID (email corporativo)
- ✅ Acceso a Slack (invitación por email)
- ✅ Acceso a Jira y Confluence (via SSO)
- ✅ 1Password (vault personal + vault del equipo)
- ✅ Portátil corporativo configurado

### Semana 1: Accesos adicionales

Solicita estos accesos a través de un issue en este repo con la plantilla **Onboarding Request**:

| Sistema | Cómo solicitar | Aprobador | Tiempo estimado |
|---------|---------------|-----------|----------------|
| **GitHub** (org w2m-travel) | Issue en este repo | Engineering Lead | 1 día |
| **Azure Portal** (lectura dev) | Issue en este repo | Platform Lead | 1-2 días |
| **VPN** | Ticket a IT (`it@w2m.com`) | IT Manager | 1 día |
| **Datadog** (lectura) | Slack a `#sre-requests` | SRE Lead | 1 día |
| **LaunchDarkly** (lectura) | Slack a tu Engineering Lead | Engineering Lead | 1 día |

### Según necesidad

| Sistema | Cómo solicitar | Aprobador | Requisito |
|---------|---------------|-----------|-----------|
| **Azure Portal** (escritura) | Issue en este repo | Platform Lead + CTO | Justificación |
| **Producción** (acceso directo) | Issue en este repo | CTO | Solo SRE/Leads |
| **Datadog** (escritura) | Slack a SRE | SRE Lead | Justificación |
| **Admin GitHub** | Issue en este repo | VP Engineering | Solo Leads |

## Grupos de Azure AD

| Grupo | Acceso | Miembros típicos |
|-------|--------|------------------|
| `SG-W2M-Developers` | GitHub org, Jira, Confluence, Azure dev | Todos los devs |
| `SG-W2M-SRE` | Azure prod, PagerDuty admin, Datadog write | Equipo SRE |
| `SG-W2M-Leads` | GitHub org admin, Azure staging | Tech Leads |
| `SG-W2M-QA` | Staging access, LaunchDarkly | Equipo QA |

## Revocación de accesos

Los accesos se revocan automáticamente cuando:

- Un empleado deja la empresa (en menos de 24 horas)
- Un empleado cambia de equipo (accesos del equipo anterior se revocan en 7 días)
- Un acceso no se ha utilizado en 90 días (revocación automática)

## Acceso de emergencia (Break Glass)

En caso de emergencia donde ningún SRE esté disponible:

1. Contactar al CTO directamente (teléfono de emergencia en 1Password vault `Emergency`)
2. El CTO puede autorizar acceso temporal de emergencia
3. Todo acceso de emergencia se audita y requiere postmortem

## FAQ

**¿No puedo clonar un repo?**  
Asegúrate de estar en el grupo `SG-W2M-Developers`. Solicita acceso via issue.

**¿No puedo hacer push?**  
Verifica que tu Git está configurado con tu email `@w2m.com` y que tienes acceso de escritura al repo.

**¿No puedo acceder a Azure Portal?**  
Verifica tu grupo de AD. Si necesitas acceso a un entorno específico, solicítalo.

---

> **Última actualización:** Febrero 2026  
> **Responsable:** IT + Engineering Leads

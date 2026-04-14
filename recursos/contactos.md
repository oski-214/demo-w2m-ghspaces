# 👥 Contactos y Roles

## Liderazgo técnico

| Rol | Nombre | Email | Slack | Responsabilidad |
|-----|--------|-------|-------|----------------|
| **CTO** | María García | maria.garcia@w2m.com | @maria.garcia | Estrategia tecnológica |
| **VP Engineering** | Carlos López | carlos.lopez@w2m.com | @carlos.lopez | Gestión de equipos de ingeniería |
| **CISO** | Ana Martínez | ana.martinez@w2m.com | @ana.martinez | Seguridad de la información |
| **DPO** | Pedro Sánchez | pedro.sanchez@w2m.com | @pedro.sanchez | Protección de datos |

## Engineering Managers

| Equipo | Manager | Email | Slack |
|--------|---------|-------|-------|
| Booking | Laura Fernández | laura.fernandez@w2m.com | @laura.fernandez |
| Flights | Javier Ruiz | javier.ruiz@w2m.com | @javier.ruiz |
| Hotels | Sofía Moreno | sofia.moreno@w2m.com | @sofia.moreno |
| Platform/SRE | Diego Torres | diego.torres@w2m.com | @diego.torres |
| Frontend | Patricia Díaz | patricia.diaz@w2m.com | @patricia.diaz |

## Tech Leads

| Equipo | Tech Lead | Email | Slack |
|--------|-----------|-------|-------|
| Booking | Roberto Navarro | roberto.navarro@w2m.com | @roberto.navarro |
| Flights | Elena Jiménez | elena.jimenez@w2m.com | @elena.jimenez |
| Hotels | Miguel Álvarez | miguel.alvarez@w2m.com | @miguel.alvarez |
| Platform/SRE | Lucía Romero | lucia.romero@w2m.com | @lucia.romero |
| Frontend | Andrés Castro | andres.castro@w2m.com | @andres.castro |

## Otros roles clave

| Rol | Nombre | Email | Slack |
|-----|--------|-------|-------|
| **Scrum Master** (Booking + Flights) | Isabel Herrera | isabel.herrera@w2m.com | @isabel.herrera |
| **Scrum Master** (Hotels + Frontend) | Tomás Molina | tomas.molina@w2m.com | @tomas.molina |
| **QA Lead** | Carmen Ortega | carmen.ortega@w2m.com | @carmen.ortega |
| **Design Lead** | Pablo Serrano | pablo.serrano@w2m.com | @pablo.serrano |
| **IT Manager** | Raquel Vega | raquel.vega@w2m.com | @raquel.vega |

## Escalado

### Para issues técnicos

```
Developer → Tech Lead → Engineering Manager → VP Engineering → CTO
```

### Para incidentes de producción

```
On-call → Tech Lead → Engineering Manager → VP Engineering → CTO
(ver detalle en gestión de incidencias)
```

### Para temas de seguridad

```
Cualquiera → CISO (ana.martinez@w2m.com) o canal #seguridad-incidentes
```

### Para temas de datos/privacidad

```
Cualquiera → DPO (pedro.sanchez@w2m.com) o dpo@w2m.com
```

### Para temas de RRHH

```
Empleado → Manager → RRHH (rrhh@w2m.com) o canal #reportes-anonimos
```

## Emails de equipo

| Email | Destinatarios |
|-------|--------------|
| `engineering@w2m.com` | Todos los ingenieros |
| `sre@w2m.com` | Equipo SRE/Platform |
| `seguridad@w2m.com` | Equipo de seguridad |
| `dpo@w2m.com` | Data Protection Officer |
| `rrhh@w2m.com` | Recursos Humanos |
| `it@w2m.com` | Equipo de IT |

## On-call

El calendario de on-call está en **PagerDuty**. Cada equipo rota semanalmente:

- **Booking:** PagerDuty escalation policy "Booking"
- **Flights:** PagerDuty escalation policy "Flights"
- **Platform:** PagerDuty escalation policy "Platform"

Para ver quién está de on-call ahora: `/pagerduty oncall` en Slack.

---

> **Última actualización:** Marzo 2026  
> **Responsable:** VP Engineering

# 🚨 Gestión de Incidencias

## Propósito

Definir el proceso para reportar, clasificar, escalar y resolver incidencias técnicas en W2M Travel Group.

## Clasificación de severidad

| Nivel | Nombre | Descripción | Ejemplo | Tiempo de respuesta | Tiempo de resolución |
|-------|--------|-------------|---------|--------------------|--------------------|
| **P1** | Crítica | Servicio caído en producción, pérdida de datos | API de reservas no responde | 15 minutos | 1 hora |
| **P2** | Alta | Funcionalidad principal degradada | Búsqueda de vuelos lenta (>10s) | 30 minutos | 4 horas |
| **P3** | Media | Funcionalidad secundaria afectada | Filtro de precio no funciona | 2 horas | 24 horas |
| **P4** | Baja | Problema cosmético o menor | Typo en UI, log excesivo | 1 día laborable | 5 días laborables |

## Proceso de gestión

### 1. Detección

Las incidencias pueden detectarse por:

- **Monitorización automática:** Alertas de Azure Monitor, Datadog o PagerDuty
- **Reporte manual:** Cualquier empleado puede reportar via `#incidencias` en Slack
- **Reporte de cliente:** A través del equipo de soporte (Zendesk)

### 2. Reporte

Al reportar una incidencia, incluir:

```markdown
**Servicio afectado:** [nombre del servicio]
**Entorno:** [dev/staging/producción]
**Severidad estimada:** [P1/P2/P3/P4]
**Descripción:** [qué está pasando]
**Impacto:** [usuarios afectados, funcionalidad impactada]
**Pasos para reproducir:** [si aplica]
**Hora de detección:** [timestamp UTC]
```

### 3. Triage

El **ingeniero on-call** realiza el triage:

1. Confirma la severidad
2. Asigna el equipo responsable
3. Crea el incidente en Jira (proyecto `INC`)
4. Para P1/P2: Abre un canal de Slack temporal `#inc-{fecha}-{descripcion}`

### 4. Resolución

| Fase | Acción |
|------|--------|
| **Contención** | Mitigar el impacto inmediato (rollback, failover, feature flag off) |
| **Diagnóstico** | Identificar la causa raíz |
| **Corrección** | Implementar y desplegar la solución |
| **Verificación** | Confirmar que el servicio funciona correctamente |
| **Comunicación** | Actualizar stakeholders y cerrar el canal de incidente |

### 5. Post-incidente

- **P1/P2:** Postmortem obligatorio en las siguientes **48 horas** ([template](../procesos/postmortem.md))
- **P3:** Postmortem opcional, a criterio del equipo
- **P4:** No requiere postmortem

## Rotación de on-call

- Cada equipo mantiene un calendario de on-call semanal en PagerDuty
- El ingeniero on-call debe responder a alertas P1 en menos de **15 minutos**
- Compensación: día libre por cada semana de on-call
- Handoff: Lunes a las 10:00 UTC, documentando incidentes pendientes

## Escalado

```
P1 detectado
    → Ingeniero on-call (inmediato)
    → Tech Lead del equipo (si no resuelto en 30 min)
    → Engineering Manager (si no resuelto en 1 hora)  
    → VP of Engineering + CTO (si no resuelto en 2 horas)
```

## Comunicación durante incidentes P1

| Tiempo | Acción |
|--------|--------|
| 0 min | Notificación automática en `#incidencias` |
| 15 min | Primer update del on-call con diagnóstico inicial |
| Cada 30 min | Updates regulares en el canal del incidente |
| Resolución | Notificación de cierre con resumen |
| +48h | Postmortem publicado |

## Herramientas

| Herramienta | Uso |
|-------------|-----|
| PagerDuty | Alertas y rotación on-call |
| Slack | Comunicación en tiempo real |
| Jira (proyecto INC) | Tracking de incidencias |
| Azure Monitor | Monitorización de infraestructura |
| Datadog | APM y logs |
| Statuspage | Comunicación a clientes |

---

> **Última actualización:** Marzo 2026  
> **Responsable:** Equipo de Plataforma / SRE  
> **Contacto:** sre@w2m.com

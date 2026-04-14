# 🔍 Postmortem

## Cuándo es obligatorio

- Incidentes **P1** (servicio caído) → Postmortem en 48 horas
- Incidentes **P2** (funcionalidad degradada) → Postmortem en 48 horas
- Incidentes **P3** → A criterio del equipo
- **Casi-incidentes** significativos → Recomendado

## Principio fundamental

> Los postmortems son **blameless** (sin culpa). El objetivo es mejorar los sistemas, no señalar personas.

## Template

```markdown
# Postmortem: [Título del incidente]

**Fecha del incidente:** YYYY-MM-DD
**Duración:** X horas Y minutos
**Severidad:** P1 / P2
**Autor del postmortem:** [Nombre]
**Fecha del postmortem:** YYYY-MM-DD

## Resumen ejecutivo

[1-2 párrafos describiendo qué pasó, el impacto y la resolución]

## Impacto

- **Usuarios afectados:** [número o porcentaje]
- **Funcionalidad impactada:** [qué dejó de funcionar]
- **Duración del impacto:** [desde–hasta]
- **Revenue lost (estimado):** [si aplica]
- **SLA impactado:** [Sí/No, detalles]

## Timeline (UTC)

| Hora | Evento |
|------|--------|
| HH:MM | [Primer síntoma detectado] |
| HH:MM | [Alerta disparada] |
| HH:MM | [Ingeniero on-call notificado] |
| HH:MM | [Diagnóstico inicial] |
| HH:MM | [Primera acción de mitigación] |
| HH:MM | [Resolución / servicio restaurado] |
| HH:MM | [Verificación completa] |

## Causa raíz

[Descripción técnica detallada de la causa raíz. Usar la técnica de los "5 porqués" para llegar a la causa fundamental]

### 5 Porqués

1. ¿Por qué [síntoma]? → Porque [causa inmediata]
2. ¿Por qué [causa inmediata]? → Porque [causa más profunda]
3. ¿Por qué [causa más profunda]? → Porque [causa aún más profunda]
4. ¿Por qué? → ...
5. ¿Por qué? → [Causa raíz fundamental]

## Qué fue bien

- [Aspecto positivo de la respuesta]
- [Herramienta o proceso que funcionó correctamente]
- [Detección rápida, comunicación efectiva, etc.]

## Qué fue mal

- [Aspecto que falló o se podría mejorar]
- [Gap en monitorización, alertas, procesos, etc.]
- [Tiempo de respuesta, comunicación, etc.]

## Qué tuvimos suerte

- [Cosas que podrían haber sido peor pero no lo fueron por casualidad]

## Action Items

| ID | Acción | Prioridad | Responsable | Fecha límite | Ticket |
|----|--------|-----------|-------------|-------------|--------|
| 1 | [Acción correctiva] | Alta | [Persona] | YYYY-MM-DD | JIRA-XXX |
| 2 | [Mejora preventiva] | Media | [Persona] | YYYY-MM-DD | JIRA-XXX |
| 3 | [Mejora de detección] | Media | [Persona] | YYYY-MM-DD | JIRA-XXX |

## Lecciones aprendidas

[Conclusiones clave que el equipo debe recordar]
```

## Proceso

### 1. Redacción (24h post-incidente)

- El **incident commander** (o ingeniero on-call) redacta el borrador
- Incluir el timeline lo más detallado posible
- Recopilar logs, metrics y screenshots relevantes

### 2. Revisión (48h post-incidente)

- Reunión de postmortem con todos los involucrados (30-60 min)
- Revisar el timeline y la causa raíz
- Identificar action items con responsables y fechas
- Asegurarse de que es **blameless**

### 3. Publicación

- El postmortem se publica en este repositorio: `postmortems/YYYY-MM-DD-titulo.md`
- Se comparte en Slack `#engineering` para que todos puedan aprender
- Action items se crean como tickets en Jira (proyecto `INC`)

### 4. Seguimiento

- Los action items se revisan en la retro del sprint
- No se cierra el postmortem hasta que todos los action items estén completados

## Archivo de postmortems

Los postmortems se archivan en `postmortems/` en este repositorio, ordenados por fecha. Son accesibles por todo el equipo para aprendizaje.

---

> **Última actualización:** Febrero 2026  
> **Responsable:** SRE Team + Engineering Leads

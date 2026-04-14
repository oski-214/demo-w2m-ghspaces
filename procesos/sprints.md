# 🏃 Sprints

## Metodología

Trabajamos con **Scrum** en sprints de **2 semanas**, de lunes a viernes.

## Calendario de ceremonias

| Ceremonia | Cuándo | Duración | Participantes | Propósito |
|-----------|--------|----------|--------------|-----------|
| **Daily Standup** | Cada día, 09:30 UTC | 15 min | Equipo de desarrollo | Sincronización diaria |
| **Sprint Planning** | Lunes (inicio de sprint), 10:00 | 2h | Equipo + PO | Planificar el sprint |
| **Refinement** | Miércoles (semana 1), 14:00 | 1h | Equipo + PO | Refinar backlog |
| **Sprint Review** | Viernes (fin de sprint), 11:00 | 1h | Equipo + PO + stakeholders | Demo de lo completado |
| **Retrospectiva** | Viernes (fin de sprint), 14:00 | 1h | Equipo | Mejora continua |

## Detalle de cada ceremonia

### Daily Standup

Cada persona responde (en < 2 minutos):

1. ¿Qué hice ayer?
2. ¿Qué voy a hacer hoy?
3. ¿Hay algún bloqueante?

**Reglas:**
- No es un status report para el manager
- Los temas que requieren discusión se llevan a un "parking lot" post-daily
- Si no puedes asistir, deja tu update por escrito en `#standup` (Slack)

### Sprint Planning

1. **PO presenta los tickets** priorizados del backlog (30 min)
2. **El equipo pregunta** y aclara dudas (15 min)
3. **Estimación** de los tickets (ver [guía de estimación](estimacion.md)) (30 min)
4. **Compromiso** del equipo: qué tickets entran en el sprint (15 min)
5. **Descomposición** en tareas técnicas (30 min)

**Resultado:** Sprint backlog acordado por el equipo.

### Refinement (Grooming)

- El PO presenta tickets futuros (2-3 sprints adelante)
- El equipo hace preguntas, identifica riesgos y dependencias
- Se estiman a alto nivel (t-shirt sizing)
- Se marcan tickets como "Ready" cuando tienen suficiente detalle

**Criterios de "Ready":**
- [ ] Descripción clara del problema/necesidad
- [ ] Acceptance criteria definidos
- [ ] Mockups/wireframes (si aplica)
- [ ] Dependencias identificadas
- [ ] Estimación inicial

### Sprint Review (Demo)

- Cada dev presenta lo que ha completado (con demo en vivo en staging)
- Los stakeholders dan feedback
- El PO acepta o rechaza los tickets
- Se revisan las métricas del sprint

### Retrospectiva

Formato rotativo (cada sprint uno diferente):

1. **Start/Stop/Continue** — ¿Qué empezamos a hacer? ¿Qué dejamos? ¿Qué seguimos?
2. **4L** — Liked, Learned, Lacked, Longed for
3. **Sailboat** — Viento (positivo), ancla (negativo), roca (riesgo), isla (objetivo)
4. **Mad/Sad/Glad** — Categorizar experiencias del sprint

**Reglas:**
- Lo que se habla en la retro, se queda en la retro
- Se definen máximo **3 action items** con responsable y fecha
- Los action items se revisan al inicio de la siguiente retro

## Métricas del sprint

| Métrica | Qué mide | Objetivo |
|---------|----------|----------|
| **Velocity** | Story points completados por sprint | Estable (±10%) |
| **Burndown** | Progreso durante el sprint | Línea descendente suave |
| **Cycle time** | Tiempo desde "In Progress" hasta "Done" | < 3 días |
| **Carryover** | Tickets no completados del sprint anterior | < 10% |

## Herramientas

- **Jira:** Sprint board, backlog, métricas
- **Slack:** Comunicación diaria, standups escritos
- **Miro/FigJam:** Retros y workshops colaborativos

---

> **Última actualización:** Enero 2026  
> **Responsable:** Scrum Masters

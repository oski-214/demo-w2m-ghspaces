# ✅ Definición de Hecho (Definition of Done)

## Propósito

Un work item (feature, bug, task) solo se considera **DONE** cuando cumple todos los criterios de esta lista. Esto asegura un nivel de calidad consistente en todo el equipo.

## Criterios obligatorios

### Código

- [ ] El código compila sin errores ni warnings
- [ ] El linter pasa sin errores (`eslint` / `ruff` / `flake8`)
- [ ] El formatter ha sido aplicado (`prettier` / `black`)
- [ ] No hay secretos ni credenciales en el código
- [ ] No hay `TODO` ni `FIXME` sin ticket de Jira asociado

### Tests

- [ ] Unit tests escritos para la nueva funcionalidad
- [ ] Tests existentes siguen pasando (no hay regresiones)
- [ ] Cobertura de tests cumple el umbral mínimo del proyecto (≥80%)
- [ ] Integration tests actualizados si hay cambios en APIs

### Code Review

- [ ] PR abierto con descripción clara y link al ticket
- [ ] Al menos 1 approval recibido (2 para cambios críticos)
- [ ] Todos los comentarios de review resueltos
- [ ] CI pipeline verde

### Documentación

- [ ] README actualizado si hay cambios en setup o configuración
- [ ] API docs actualizados si hay cambios en endpoints (OpenAPI/Swagger)
- [ ] Changelog actualizado para cambios visibles al usuario
- [ ] Runbook actualizado si hay cambios en operaciones

### Despliegue

- [ ] Cambio desplegado exitosamente en staging
- [ ] Testing manual completado en staging (si aplica)
- [ ] Feature flag configurado si el cambio es incremental
- [ ] Rollback plan documentado para cambios de alto riesgo

### Comunicación

- [ ] Ticket de Jira movido a "Done"
- [ ] Stakeholders notificados si el cambio afecta a otros equipos
- [ ] Demo preparada para la Sprint Review (si aplica)

## Criterios adicionales por tipo

### Para features nuevas

- [ ] Acceptance criteria del ticket cumplidos
- [ ] UX review completado (si hay cambios visuales)
- [ ] Accessibility check (WCAG 2.1 AA mínimo)
- [ ] Performance: no degradación medible (< 5% aumento en latencia)

### Para bugfixes

- [ ] Test de regresión añadido que reproduce el bug original
- [ ] Root cause documentada en el ticket de Jira
- [ ] Verificado que no introduce nuevos bugs

### Para cambios de infraestructura

- [ ] Terraform plan revisado por 2 personas
- [ ] Cambio probado en entorno de dev antes de staging
- [ ] Alarmas y dashboards actualizados
- [ ] Runbook de operaciones actualizado

## Qué NO es "Done"

- ❌ "Funciona en mi máquina" → Debe funcionar en CI y staging
- ❌ "Ya está mergeado" → Merge sin tests ni review no es done
- ❌ "El PR está aprobado" → Debe estar desplegado y verificado en staging
- ❌ "Los tests pasan" → Debe cumplir TODOS los criterios, no solo tests

---

> **Última actualización:** Enero 2026  
> **Responsable:** Scrum Masters + Engineering Leads

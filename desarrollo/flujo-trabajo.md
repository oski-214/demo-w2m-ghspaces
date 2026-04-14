# 🔄 Flujo de Trabajo

## Visión general

Seguimos un flujo **trunk-based development** con pull requests obligatorios y CI/CD automatizado.

```
Ticket en Jira → Rama feature → Desarrollo local → PR → Code Review → CI checks → Merge a main → Deploy automático a staging → Deploy manual a producción
```

## Paso a paso

### 1. Coger un ticket

- Los tickets se asignan desde el Sprint Board en Jira
- Mover el ticket a **"In Progress"**
- Si el ticket no tiene suficiente detalle, hablar con el Product Owner antes de empezar

### 2. Crear la rama

```bash
git checkout main
git pull origin main
git checkout -b feat/BOOK-123-add-payment-method
```

Consulta las [convenciones de nomenclatura](../normas/convenio-nombres.md) para formato de ramas.

### 3. Desarrollo local

- Hacer commits frecuentes y atómicos siguiendo [Conventional Commits](../normas/convenio-nombres.md#commits)
- Ejecutar tests localmente antes de hacer push
- Mantener la rama actualizada con `main`:

```bash
git fetch origin
git rebase origin/main
```

### 4. Abrir Pull Request

- Título siguiendo Conventional Commits: `feat(booking): add multi-currency payment`
- Descripción con:
  - Link al ticket de Jira
  - Resumen de los cambios
  - Screenshots si hay cambios visuales
  - Instrucciones de testing manual (si aplica)
- Asignar al menos **1 reviewer** (2 para cambios críticos)
- Añadir labels: `feature`, `bugfix`, `docs`, etc.

### 5. Code Review

- Los reviewers tienen **24 horas** para hacer la primera revisión
- El autor debe responder a los comentarios en **12 horas**
- Ver la guía completa de [Code Review](code-review.md)

### 6. CI Checks

Antes de hacer merge, deben pasar:

- ✅ Build exitoso
- ✅ Todos los tests (unit + integration)
- ✅ Linting sin errores
- ✅ Coverage >= umbral del proyecto
- ✅ No vulnerabilidades críticas (Snyk/Dependabot)

### 7. Merge

- Usar **Squash and Merge** para features
- Usar **Merge Commit** para releases
- Eliminar la rama tras el merge

### 8. Deploy

- El merge a `main` dispara deploy automático a **staging**
- Deploy a **producción** requiere aprobación manual en GitHub Actions
- Ver la guía de [CI/CD](../despliegue/ci-cd.md)

## Reglas de oro

1. **No pushear directamente a `main`** — siempre via PR
2. **No dejar PRs abiertos más de 3 días** — si es muy grande, dividirlo
3. **No mergear sin CI verde** — sin excepciones
4. **Rebasear, no mergear** — mantén el historial limpio
5. **Un PR, una responsabilidad** — no mezclar features con refactors

## Diagrama del flujo

```
┌─────────┐     ┌──────────┐     ┌───────────┐     ┌──────────┐
│  Ticket  │────▶│  Branch   │────▶│    PR      │────▶│  Review   │
│  (Jira)  │     │  (local)  │     │ (GitHub)   │     │ (GitHub)  │
└─────────┘     └──────────┘     └───────────┘     └──────────┘
                                                          │
                                                          ▼
┌─────────┐     ┌──────────┐     ┌───────────┐     ┌──────────┐
│  Prod    │◀───│ Staging   │◀───│  CI/CD     │◀───│  Merge    │
│ (manual) │     │  (auto)   │     │  (checks)  │     │ (squash) │
└─────────┘     └──────────┘     └───────────┘     └──────────┘
```

---

> **Última actualización:** Febrero 2026  
> **Responsable:** Engineering Leads

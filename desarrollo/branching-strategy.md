# 🌿 Estrategia de Ramas (Branching Strategy)

## Modelo: Trunk-Based Development

Usamos **trunk-based development** con ramas de corta duración. La rama `main` es siempre desplegable.

```
main ─────●────●────●────●────●────●────●─────▶
           \  /      \      /       \  /
            \/        \    /         \/
          feat/       feat/        fix/
          BOOK-1      FLY-2       BOOK-3
          (2 días)    (1 día)     (3 horas)
```

## Tipos de ramas

| Tipo | Prefijo | Parte de | Se mergea a | Vida máxima |
|------|---------|----------|-------------|-------------|
| Feature | `feat/` | `main` | `main` | 3 días |
| Bugfix | `fix/` | `main` | `main` | 1 día |
| Hotfix | `hotfix/` | `main` | `main` | 4 horas |
| Release | `release/` | `main` | `main` (tag) | Temporal |
| Docs | `docs/` | `main` | `main` | 2 días |
| Refactor | `refactor/` | `main` | `main` | 3 días |

## Reglas

### Protección de `main`

- **No se permiten pushes directos** a `main`
- Requiere **1 approval mínimo** (2 para rutas críticas: infra, auth, pagos)
- Requiere **CI checks verdes** (build, test, lint)
- Requiere que la rama esté **actualizada con main** antes de merge
- Los **admins no están exentos** de estas reglas

### Ramas de corta duración

- Las features no deben superar **3 días** de vida
- Si una feature es grande, usar **feature flags** para mergear incrementalmente
- Revisar semanalmente las ramas huérfanas y eliminarlas

### Conflictos

- El **autor del PR** es responsable de resolver conflictos
- Usar `rebase` en lugar de `merge` para actualizar la rama:

```bash
git fetch origin
git rebase origin/main
# Resolver conflictos si los hay
git push --force-with-lease
```

## Feature Flags

Para features de más de 3 días, usar [feature flags](../despliegue/feature-flags.md):

1. Crear el flag en LaunchDarkly
2. Envolver el código nuevo con el flag
3. Mergear a `main` con el flag **desactivado**
4. Activar el flag progresivamente (canary → 10% → 50% → 100%)
5. Eliminar el flag cuando la feature esté estable

## Releases

No usamos ramas de release permanentes. El proceso es:

1. Crear tag en `main`: `git tag v2.3.0`
2. El tag dispara el workflow de release
3. Si se necesita un hotfix post-release, se hace directamente en `main`

## Limpieza

- GitHub Actions elimina automáticamente ramas mergeadas
- Revisión semanal de ramas stale (>7 días sin actividad)
- El bot de Slack notifica en `#dev-cleanup` las ramas a eliminar

---

> **Última actualización:** Enero 2026  
> **Responsable:** Equipo de Arquitectura

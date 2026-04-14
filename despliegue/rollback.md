# ⏪ Procedimiento de Rollback

## Cuándo hacer rollback

- Error rate en producción supera el **1%** tras un deploy
- Latencia P99 supera **3 segundos** de forma sostenida
- Funcionalidad crítica rota (reservas, pagos, búsquedas)
- Alerta P1 disparada y causada por el último deploy

## Tipos de rollback

### 1. Rollback rápido: Feature Flag (< 1 minuto)

Si el cambio está protegido por un feature flag:

1. Ir a LaunchDarkly → Feature Flags
2. Desactivar el flag en producción
3. Verificar que el error se resuelve
4. Comunicar en `#incidencias`

### 2. Rollback de imagen: Helm (< 5 minutos)

```bash
# Ver historial de releases
helm history booking-service -n booking-service

# Rollback a la versión anterior
helm rollback booking-service [REVISION] -n booking-service

# Verificar el estado
kubectl rollout status deployment/booking-service -n booking-service
```

### 3. Rollback de base de datos: Alembic (< 15 minutos)

```bash
# Ver estado actual de migraciones
alembic current

# Rollback una migración
alembic downgrade -1

# Rollback a una revisión específica
alembic downgrade abc123def456
```

**IMPORTANTE:** Los rollbacks de base de datos solo son seguros si la migración es reversible. Toda migración debe tener un método `downgrade()` funcional.

### 4. Rollback de infraestructura: Terraform (< 30 minutos)

```bash
# Identificar el cambio en el state
terraform show

# Restaurar el state anterior
# (opción A) Revertir el commit de Terraform y aplicar
git revert HEAD
terraform plan
terraform apply

# (opción B) Importar el recurso si fue eliminado accidentalmente
terraform import azurerm_kubernetes_cluster.main /subscriptions/.../clusters/aks-w2m-prod-weu
```

## Checklist de rollback

1. [ ] Confirmar que el problema es causado por el último deploy
2. [ ] Comunicar en `#incidencias` que se va a hacer rollback
3. [ ] Ejecutar el rollback apropiado (flag → helm → alembic → terraform)
4. [ ] Verificar que el servicio está operativo
5. [ ] Monitorizar durante 15 minutos post-rollback
6. [ ] Actualizar el status page si aplica
7. [ ] Crear ticket para investigar y corregir el problema
8. [ ] Comunicar la resolución en `#incidencias`
9. [ ] Programar postmortem si fue P1/P2

## Quién puede hacer rollback

| Tipo | Quién | Aprobación necesaria |
|------|-------|---------------------|
| Feature flag | Cualquier dev | No |
| Helm rollback (staging) | Cualquier dev | No |
| Helm rollback (producción) | SRE + Leads | No (situación de emergencia) |
| DB rollback (staging) | Backend devs | Backend Lead |
| DB rollback (producción) | SRE | CTO |
| Terraform rollback | SRE | 2 personas de SRE |

## Prevención

Para minimizar la necesidad de rollbacks:

- Usar **feature flags** para todo cambio significativo
- **Deploy frecuente** (cambios pequeños = rollbacks más fáciles)
- **Tests E2E** en staging antes de cada deploy a producción
- **Canary deployments** para cambios de alto riesgo
- **Database migrations** siempre reversibles

---

> **Última actualización:** Febrero 2026  
> **Responsable:** SRE Team

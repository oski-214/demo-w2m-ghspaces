# 🌍 Entornos

## Resumen

| Entorno | URL | Propósito | Deploy | Acceso |
|---------|-----|-----------|--------|--------|
| **Development** | `dev.internal.w2m.com` | Desarrollo diario, pruebas locales integradas | Automático (push a `main`) | Todos los devs |
| **Staging** | `staging.w2m.com` | Pre-producción, QA, demos | Automático (push a `main`) | Devs + QA + PO |
| **Production** | `www.w2m.com` | Entorno real de usuarios | Manual (aprobación requerida) | SRE + Leads |

## Development (Dev)

### Características

- Réplica reducida de producción (menos recursos, menos réplicas)
- Base de datos con datos sintéticos (nunca datos reales)
- Servicios externos mockados o en modo sandbox
- Logs en nivel `DEBUG`
- Sin SLA

### Configuración

- **AKS:** 2 nodos `B4ms`
- **PostgreSQL:** Burstable `B2s`
- **Redis:** Basic `C0`
- **Feature flags:** Todos activados

### Acceso

- VPN requerida
- Credenciales en Azure Key Vault: `kv-w2m-dev-weu-001`
- Acceso automático para todos los miembros del equipo de desarrollo

## Staging

### Características

- Réplica fiel de producción (misma configuración, menos capacidad)
- Base de datos con datos de prueba realistas (anonimizados)
- Servicios externos en modo sandbox con contratos reales
- Logs en nivel `INFO`
- Tests E2E se ejecutan aquí antes de cada deploy a prod

### Configuración

- **AKS:** 3 nodos `D4s_v3`
- **PostgreSQL:** General Purpose `D2s_v3`
- **Redis:** Standard `C2`
- **Feature flags:** Configurables por feature

### Acceso

- VPN requerida para acceso interno
- URL pública protegida por Azure AD (solo empleados)
- Credenciales en Azure Key Vault: `kv-w2m-stg-weu-001`

### Refresh de datos

- Los datos de staging se refrescan semanalmente desde un backup anonimizado de producción
- Proceso automático los domingos a las 02:00 UTC

## Production

### Características

- Entorno real de usuarios finales
- Alta disponibilidad (multi-AZ, auto-scaling)
- Logs en nivel `WARNING` (con sampling de `INFO`)
- Monitorización 24/7 con alertas

### Configuración

- **AKS:** 5-15 nodos `D8s_v3` (auto-scaling)
- **PostgreSQL:** General Purpose `D4s_v3` con HA (zone-redundant)
- **Redis:** Premium `P1` con réplica
- **Feature flags:** Controlados por Feature Flag Committee

### Acceso

- Solo el equipo de SRE y Engineering Leads tienen acceso directo
- Acceso via bastion host (Azure Bastion)
- Toda acción queda registrada en audit log
- Acceso de emergencia via break-glass procedure (requiere aprobación del CTO)

### SLAs

| Métrica | Objetivo |
|---------|----------|
| Disponibilidad | 99.9% (< 8.7h downtime/año) |
| Latencia P50 | < 200ms |
| Latencia P99 | < 1s |
| Error rate | < 0.1% |

## Variables de entorno

Cada entorno tiene sus propias variables configuradas en Azure Key Vault y cargadas automaticamente en los pods de AKS:

| Variable | Dev | Staging | Production |
|----------|-----|---------|------------|
| `LOG_LEVEL` | `DEBUG` | `INFO` | `WARNING` |
| `DB_POOL_SIZE` | `5` | `10` | `20` |
| `CACHE_TTL` | `60` | `300` | `600` |
| `RATE_LIMIT_RPM` | `1000` | `500` | `300` |
| `FEATURE_FLAGS_ENV` | `development` | `staging` | `production` |

## Promoción entre entornos

```
Code merge → Dev (auto) → Staging (auto) → Production (manual approval)
```

La misma imagen Docker se promueve entre entornos (build once, deploy anywhere). Solo cambian las variables de entorno y secretos.

---

> **Última actualización:** Marzo 2026  
> **Responsable:** SRE Team

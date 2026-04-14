# 🔄 Pipeline CI/CD

## Visión general

Usamos **GitHub Actions** como plataforma de CI/CD. Cada servicio tiene su propio workflow que se ejecuta de manera independiente.

## Pipeline completo

```
┌──────┐    ┌──────┐    ┌───────┐    ┌──────┐    ┌─────────┐    ┌──────┐
│ Lint │───▶│Build │───▶│ Test  │───▶│Docker│───▶│ Deploy  │───▶│Deploy│
│Check │    │      │    │       │    │Build │    │ Staging │    │ Prod │
└──────┘    └──────┘    └───────┘    └──────┘    └─────────┘    └──────┘
  30s         1min        5min         2min        3min         Manual
```

## Stages

### 1. Lint & Type Check (30s)

```yaml
- name: Lint
  run: |
    ruff check src/
    ruff format --check src/
    mypy src/ --strict
```

Se ejecuta en **cada push** y **cada PR**. Si falla, el pipeline se detiene.

### 2. Build (1 min)

```yaml
- name: Build
  run: |
    pip install -e ".[dev]"
    # Verificar que no hay errores de importación
    python -c "from src.main import app"
```

### 3. Test (5 min)

```yaml
- name: Unit Tests
  run: pytest tests/unit/ -v --cov=src/ --cov-report=xml

- name: Integration Tests
  run: pytest tests/integration/ -v
  services:
    postgres:
      image: postgres:16
    redis:
      image: redis:7
```

**Cobertura mínima:** 80%. Si no se alcanza, el pipeline falla.

### 4. Docker Build (2 min)

```yaml
- name: Build and Push
  uses: docker/build-push-action@v5
  with:
    push: true
    tags: |
      crbookingprodweu001.azurecr.io/${{ env.SERVICE_NAME }}:${{ github.sha }}
      crbookingprodweu001.azurecr.io/${{ env.SERVICE_NAME }}:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

Solo se ejecuta en merge a `main`.

### 5. Deploy a Staging (automático)

```yaml
- name: Deploy to Staging
  run: |
    az aks get-credentials --resource-group rg-w2m-stg-weu --name aks-w2m-stg-weu
    helm upgrade --install $SERVICE_NAME ./charts/$SERVICE_NAME \
      --namespace $SERVICE_NAME \
      --set image.tag=${{ github.sha }} \
      --values charts/$SERVICE_NAME/values-staging.yaml
```

Tras el deploy, se ejecutan tests de humo automáticos.

### 6. Deploy a Producción (manual)

```yaml
- name: Deploy to Production
  environment: production  # Requiere approval en GitHub
  run: |
    az aks get-credentials --resource-group rg-w2m-prod-weu --name aks-w2m-prod-weu
    helm upgrade --install $SERVICE_NAME ./charts/$SERVICE_NAME \
      --namespace $SERVICE_NAME \
      --set image.tag=${{ github.sha }} \
      --values charts/$SERVICE_NAME/values-production.yaml
```

**Requiere aprobación** de al menos 1 miembro del equipo de SRE.

## Estrategia de deploy

### Rolling Update (default)

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 0
```

- Pods nuevos se crean antes de eliminar los antiguos
- Zero downtime garantizado
- Readiness probes deben pasar antes de recibir tráfico

### Canary (para cambios de alto riesgo)

1. Deploy al 10% del tráfico
2. Monitorizar durante 15 minutos
3. Si todo OK, escalar al 50%, luego 100%
4. Si hay errores, rollback automático

## Secretos

- Secretos almacenados en **Azure Key Vault**
- Inyectados en los pods via **CSI Secret Store**
- Los workflows de GitHub usan **GitHub Secrets** (org-level)
- Rotación automática para secretos de producción

## Notificaciones

| Evento | Canal |
|--------|-------|
| Pipeline fallido | Slack `#ci-failures` + autor del commit |
| Deploy a staging exitoso | Slack `#deploys` |
| Deploy a producción | Slack `#deploys` + `#general` |
| Rollback | Slack `#incidencias` + PagerDuty |

---

> **Última actualización:** Marzo 2026  
> **Responsable:** SRE Team + Engineering Leads

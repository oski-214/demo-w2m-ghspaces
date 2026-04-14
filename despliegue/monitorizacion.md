# 📊 Monitorización

## Herramientas

| Herramienta | Uso | Dashboard |
|-------------|-----|-----------|
| **Azure Monitor** | Métricas de infra (CPU, memoria, red) | Azure Portal |
| **Application Insights** | APM, traces, excepciones | Azure Portal |
| **Datadog** | Métricas de aplicación, dashboards custom | app.datadoghq.eu |
| **PagerDuty** | Gestión de alertas y on-call | w2m.pagerduty.com |
| **Statuspage** | Comunicación a usuarios externos | status.w2m.com |

## Métricas clave (Golden Signals)

| Señal | Métrica | Objetivo | Alerta |
|-------|---------|----------|--------|
| **Latencia** | P50 response time | < 200ms | P99 > 2s durante 5min |
| **Tráfico** | Requests per second | Variable | Caída > 50% en 5min |
| **Errores** | Error rate (5xx) | < 0.1% | > 1% durante 3min |
| **Saturación** | CPU usage | < 70% | > 85% durante 10min |

## Dashboards

### Dashboard principal (Datadog)

Muestra la salud general de todos los servicios:

- Mapa de servicios con estado (verde/amarillo/rojo)
- Latencia P50/P95/P99 por servicio
- Error rate por servicio
- Throughput (req/s) por servicio
- Recursos (CPU, memoria, pods) por servicio

### Dashboards por servicio

Cada servicio tiene un dashboard dedicado con:

- Endpoints más lentos (top 10)
- Errores más frecuentes (top 10)
- Query time de base de datos
- Cache hit rate
- Queue depth (Service Bus)

### Dashboard de negocio

Métricas de negocio en tiempo real:

- Reservas completadas / hora
- Revenue / hora
- Búsquedas de vuelos / minuto
- Tasa de conversión (búsqueda → reserva)
- Errores en pagos

## Alertas

### Niveles de alerta

| Nivel | Significado | Notificación | Acción |
|-------|-------------|-------------|--------|
| **Critical** | Servicio caído o degradación severa | PagerDuty + Slack `#incidencias` | Respuesta inmediata |
| **Warning** | Degradación menor o tendencia negativa | Slack `#monitoring` | Investigar en horario laboral |
| **Info** | Informativo, sin acción requerida | Slack `#monitoring` | Revisión periódica |

### Alertas configuradas

| Alerta | Condición | Nivel | Servicio |
|--------|-----------|-------|----------|
| High error rate | 5xx > 1% durante 3 min | Critical | Todos |
| High latency | P99 > 3s durante 5 min | Critical | Todos |
| Pod crash loop | Pod restart > 3 en 10 min | Critical | Todos |
| DB connection pool exhausted | Connections > 90% | Critical | Todos |
| CPU saturation | CPU > 85% durante 10 min | Warning | Todos |
| Memory leak | Memory > 80% growing trend | Warning | Todos |
| Disk space low | Disk > 80% | Warning | PostgreSQL |
| Certificate expiring | < 14 días para expiración | Warning | Front Door |
| Queue depth high | Messages > 10,000 | Warning | Service Bus |
| Deployment failed | Pipeline status = failed | Info | CI/CD |

## Logs

### Formato

Todos los servicios usan **structured logging** en formato JSON:

```json
{
  "timestamp": "2026-03-15T10:30:45.123Z",
  "level": "ERROR",
  "service": "booking-service",
  "trace_id": "abc123def456",
  "span_id": "789ghi",
  "message": "Failed to process payment",
  "error": "PaymentGatewayTimeout",
  "booking_id": "BK-12345",
  "user_id": "USR-67890"
}
```

### Retención

| Entorno | Retención |
|---------|-----------|
| Dev | 7 días |
| Staging | 30 días |
| Producción | 90 días (archivado a Blob Storage por 2 años) |

### Búsqueda

- **Azure Log Analytics** para queries KQL
- **Datadog Logs** para búsqueda rápida con filtros

## SLAs y SLOs

| Servicio | SLO Disponibilidad | SLO Latencia P99 | Error Budget mensual |
|----------|-------------------|-------------------|---------------------|
| API de reservas | 99.9% | < 1s | 43.2 min downtime |
| Búsqueda de vuelos | 99.9% | < 2s | 43.2 min downtime |
| Pagos | 99.95% | < 3s | 21.6 min downtime |
| Web frontend | 99.9% | < 3s (LCP) | 43.2 min downtime |

Si se agota el error budget del mes, se congela el deploy de features nuevas hasta que se estabilice.

---

> **Última actualización:** Marzo 2026  
> **Responsable:** SRE Team  
> **Contacto:** sre@w2m.com

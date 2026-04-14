# 🏗️ Arquitectura General

## Visión general

W2M Travel Group opera una arquitectura de **microservicios** desplegada en **Azure**, con comunicación asíncrona via eventos y APIs REST síncronas.

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTES                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Web     │  │  Mobile  │  │  B2B API │  │  Backoff  │   │
│  │  (React)  │  │  (RN)    │  │ Partners │  │  (React)  │   │
│  └─────┬─────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘   │
└────────┼───────────────┼─────────────┼─────────────┼────────┘
         │               │             │             │
    ┌────▼───────────────▼─────────────▼─────────────▼────┐
    │              API Gateway (Azure APIM)                 │
    └────┬───────────┬──────────┬──────────┬──────────────┘
         │           │          │          │
    ┌────▼───┐  ┌───▼────┐ ┌──▼───┐ ┌───▼──────┐
    │Booking │  │Flights │ │Hotels│ │Activities│
    │Service │  │Service │ │Svc   │ │Service   │
    └────┬───┘  └───┬────┘ └──┬───┘ └───┬──────┘
         │          │         │         │
    ┌────▼──────────▼─────────▼─────────▼────┐
    │         Azure Service Bus (Events)       │
    └────┬──────────┬─────────┬──────────────┘
         │          │         │
    ┌────▼───┐  ┌──▼────┐  ┌▼────────┐
    │Payment │  │Notif. │  │Analytics│
    │Service │  │Service│  │Service  │
    └────────┘  └───────┘  └─────────┘
```

## Principios arquitectónicos

1. **Domain-Driven Design:** Cada microservicio encapsula un bounded context
2. **Event-Driven:** Comunicación asíncrona entre servicios via Azure Service Bus
3. **API-First:** Contratos definidos en OpenAPI antes de implementar
4. **12-Factor App:** Los servicios siguen los principios de twelve-factor
5. **Zero Trust:** Autenticación y autorización en cada servicio, no solo en el gateway

## Servicios principales

| Servicio | Responsabilidad | Stack | Base de datos |
|----------|----------------|-------|---------------|
| Booking Service | Gestión de reservas | Python/FastAPI | PostgreSQL |
| Flights Service | Búsqueda y gestión de vuelos | Python/FastAPI | PostgreSQL + Redis |
| Hotels Service | Búsqueda y reserva de hoteles | Node.js/NestJS | PostgreSQL |
| Activities Service | Catálogo de actividades | Python/FastAPI | PostgreSQL |
| Payment Service | Procesamiento de pagos | Node.js/NestJS | PostgreSQL |
| Notification Service | Emails, SMS, push | Python/Celery | Redis |
| Analytics Service | Métricas y reportes | Python/FastAPI | ClickHouse |

## Comunicación entre servicios

| Tipo | Protocolo | Uso | Herramienta |
|------|-----------|-----|-------------|
| Síncrona | REST (HTTP/JSON) | Queries, reads | Azure APIM |
| Asíncrona | Events (pub/sub) | Commands, state changes | Azure Service Bus |
| Streaming | WebSocket | Real-time updates | Azure SignalR |

## Documentos detallados

- [Frontend](frontend.md) — Stack, patrones y estructura
- [Backend](backend.md) — Stack, patrones y estructura
- [Infraestructura](infraestructura.md) — Componentes cloud y diagrama

---

> **Última actualización:** Marzo 2026  
> **Responsable:** Equipo de Arquitectura

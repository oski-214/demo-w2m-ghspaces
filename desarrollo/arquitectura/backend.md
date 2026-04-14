# ⚙️ Arquitectura Backend

## Stack tecnológico

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| Python | 3.12 | Lenguaje principal |
| FastAPI | 0.110+ | Framework HTTP |
| SQLAlchemy | 2.x | ORM |
| Alembic | 1.x | Migraciones de BD |
| Pydantic | 2.x | Validación y serialización |
| Celery | 5.x | Tareas asíncronas |
| Redis | 7.x | Cache y message broker |
| PostgreSQL | 16 | Base de datos principal |
| Node.js | 20 LTS | Servicios secundarios |
| NestJS | 10.x | Framework (Node services) |
| Prisma | 5.x | ORM (Node services) |

## Estructura de un microservicio (Python/FastAPI)

```
booking-service/
├── src/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── routes/
│   │   │   │   ├── bookings.py
│   │   │   │   └── health.py
│   │   │   └── router.py
│   │   └── dependencies.py
│   ├── core/
│   │   ├── config.py          # Settings via pydantic-settings
│   │   ├── security.py        # Auth, JWT, permissions
│   │   └── exceptions.py      # Custom exceptions
│   ├── domain/
│   │   ├── models/            # SQLAlchemy models
│   │   ├── schemas/           # Pydantic schemas
│   │   ├── services/          # Business logic
│   │   └── repositories/     # Data access layer
│   ├── infrastructure/
│   │   ├── database.py        # DB connection
│   │   ├── cache.py           # Redis client
│   │   └── events.py          # Service Bus publisher
│   └── main.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── alembic/                   # Database migrations
├── Dockerfile
├── pyproject.toml
└── docker-compose.yml
```

## Patrones

### Arquitectura Hexagonal (Ports & Adapters)

```
┌────────────────────────────────────────┐
│              API Layer                  │
│         (Routes, Middleware)            │
└───────────────┬────────────────────────┘
                │
┌───────────────▼────────────────────────┐
│           Service Layer                 │
│        (Business Logic)                 │
└───────┬───────────────┬────────────────┘
        │               │
┌───────▼──────┐ ┌─────▼──────────────┐
│ Repository   │ │ External Services   │
│ (DB Access)  │ │ (APIs, Events)      │
└──────────────┘ └────────────────────┘
```

### Dependency Injection

```python
# ✅ Usando FastAPI Depends
from fastapi import Depends

async def get_booking_service(
    repo: BookingRepository = Depends(get_booking_repository),
    events: EventPublisher = Depends(get_event_publisher),
) -> BookingService:
    return BookingService(repo=repo, events=events)

@router.post("/bookings")
async def create_booking(
    data: CreateBookingRequest,
    service: BookingService = Depends(get_booking_service),
):
    return await service.create(data)
```

### Error Handling

```python
# Excepciones de dominio → HTTP status codes
class BookingNotFoundError(DomainError):
    status_code = 404

class PaymentFailedError(DomainError):
    status_code = 402

# Middleware global que captura DomainError → HTTPException
```

## API Design

- **REST** para operaciones CRUD estándar
- **Versionado** en URL: `/api/v1/bookings`
- **Paginación** cursor-based para listados grandes
- **Rate limiting** por API key (configurable por tier)
- **OpenAPI** spec generada automáticamente por FastAPI

### Convenciones de endpoints

| Método | Ruta | Uso |
|--------|------|-----|
| `GET` | `/api/v1/bookings` | Listar (con filtros y paginación) |
| `GET` | `/api/v1/bookings/{id}` | Obtener por ID |
| `POST` | `/api/v1/bookings` | Crear |
| `PUT` | `/api/v1/bookings/{id}` | Actualizar completo |
| `PATCH` | `/api/v1/bookings/{id}` | Actualizar parcial |
| `DELETE` | `/api/v1/bookings/{id}` | Eliminar (soft delete) |

## Base de datos

- **PostgreSQL** como BD principal para todos los servicios
- **Una BD por servicio** (database-per-service pattern)
- Migraciones con **Alembic** (Python) o **Prisma Migrate** (Node)
- **Soft deletes** por defecto (campo `deleted_at`)
- Índices documentados en el modelo

## Autenticación y autorización

- **JWT tokens** emitidos por el Auth Service (Microsoft Entra ID)
- Token de acceso: duración **15 minutos**
- Refresh token: duración **7 días**
- **RBAC** (Role-Based Access Control) con roles: `admin`, `agent`, `customer`
- Cada servicio valida el JWT de forma independiente

## Observabilidad

| Componente | Herramienta |
|-----------|-------------|
| Logs | Azure Monitor + Structured logging (JSON) |
| Métricas | Datadog APM |
| Traces | OpenTelemetry → Datadog |
| Alertas | Datadog Monitors → PagerDuty |

---

> **Última actualización:** Marzo 2026  
> **Responsable:** Backend Lead

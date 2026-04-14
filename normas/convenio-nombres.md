# 📝 Convenciones de Nomenclatura

## Propósito

Establecer reglas claras y consistentes para nombrar repositorios, ramas, variables, recursos cloud y otros artefactos técnicos en W2M Travel Group.

## Repositorios

### Formato

```
{equipo}-{proyecto}-{tipo}
```

### Ejemplos

| Nombre | Equipo | Proyecto | Tipo |
|--------|--------|----------|------|
| `booking-api-service` | Booking | API principal | Servicio |
| `flights-search-worker` | Flights | Búsqueda | Worker |
| `platform-infra-terraform` | Platform | Infraestructura | IaC |
| `mobile-ios-app` | Mobile | iOS | Aplicación |
| `data-etl-pipeline` | Data | ETL | Pipeline |

### Reglas

- Solo minúsculas y guiones (`kebab-case`)
- No usar underscores ni camelCase
- Máximo **50 caracteres**
- Incluir un `README.md` descriptivo en todo repositorio

## Ramas

### Estrategia: Trunk-Based Development

| Tipo de rama | Formato | Ejemplo | Duración máxima |
|-------------|---------|---------|----------------|
| Principal | `main` | `main` | Permanente |
| Feature | `feat/{ticket}-{descripcion}` | `feat/BOOK-123-add-payment` | 3 días |
| Bugfix | `fix/{ticket}-{descripcion}` | `fix/FLY-456-null-pointer` | 1 día |
| Hotfix | `hotfix/{ticket}-{descripcion}` | `hotfix/PLAT-789-db-timeout` | 4 horas |
| Release | `release/{version}` | `release/2.3.0` | Temporal |
| Docs | `docs/{descripcion}` | `docs/update-onboarding` | 2 días |

### Reglas

- Todas las ramas parten de `main`
- Los feature branches no deben vivir más de **3 días**
- Usar el ID del ticket de Jira al inicio de la descripción
- Eliminar la rama tras el merge

## Commits

### Formato: Conventional Commits

```
{tipo}({alcance}): {descripción}

[cuerpo opcional]

[footer opcional]
```

### Tipos permitidos

| Tipo | Uso |
|------|-----|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Cambios en documentación |
| `style` | Formato, sin cambios de lógica |
| `refactor` | Refactorización sin cambio funcional |
| `test` | Añadir o modificar tests |
| `chore` | Tareas de mantenimiento |
| `ci` | Cambios en CI/CD |
| `perf` | Mejoras de rendimiento |

### Ejemplos

```
feat(booking): add multi-currency support for payments
fix(flights): resolve null pointer in search results
docs(onboarding): update local setup instructions
ci(platform): add staging deployment workflow
```

## Variables y código

### Python

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| Variables | `snake_case` | `booking_total` |
| Funciones | `snake_case` | `calculate_price()` |
| Clases | `PascalCase` | `PaymentGateway` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Archivos | `snake_case` | `booking_service.py` |

### TypeScript / JavaScript

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| Variables | `camelCase` | `bookingTotal` |
| Funciones | `camelCase` | `calculatePrice()` |
| Clases | `PascalCase` | `PaymentGateway` |
| Interfaces | `PascalCase` (sin prefijo I) | `BookingRequest` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Archivos componentes | `PascalCase` | `BookingCard.tsx` |
| Archivos utilidades | `camelCase` | `formatDate.ts` |

## Recursos cloud (Azure)

### Formato general

```
{abreviatura-recurso}-{proyecto}-{entorno}-{región}-{instancia}
```

### Ejemplos

| Recurso | Nombre |
|---------|--------|
| Resource Group | `rg-booking-prod-weu-001` |
| App Service | `app-booking-api-prod-weu-001` |
| SQL Database | `sql-booking-prod-weu-001` |
| Key Vault | `kv-booking-prod-weu-001` |
| Storage Account | `stbookingprodweu001` (sin guiones) |
| Container Registry | `crbookingprodweu001` |

### Abreviaturas de entornos

| Entorno | Abreviatura |
|---------|-------------|
| Desarrollo | `dev` |
| Staging | `stg` |
| Producción | `prod` |

### Abreviaturas de regiones

| Región | Abreviatura |
|--------|-------------|
| West Europe | `weu` |
| North Europe | `neu` |
| East US | `eus` |

## Tags en recursos cloud

Todo recurso en Azure debe tener los siguientes tags:

| Tag | Descripción | Ejemplo |
|-----|-------------|---------|
| `environment` | Entorno | `prod` |
| `project` | Proyecto | `booking` |
| `team` | Equipo responsable | `platform` |
| `cost-center` | Centro de coste | `CC-1234` |
| `managed-by` | Herramienta IaC | `terraform` |

---

> **Última actualización:** Enero 2026  
> **Responsable:** Equipo de Arquitectura

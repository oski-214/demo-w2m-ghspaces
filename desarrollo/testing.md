# 🧪 Estrategia de Testing

## Pirámide de tests

```
        ╱  E2E  ╲          ← Pocos, lentos, alto valor
       ╱─────────╲
      ╱Integration ╲       ← Moderados, verifican contratos
     ╱───────────────╲
    ╱   Unit Tests    ╲    ← Muchos, rápidos, aislados
   ╱───────────────────╲
```

## Cobertura mínima por tipo

| Tipo | Cobertura mínima | Tiempo máximo de ejecución |
|------|-----------------|---------------------------|
| Unit | 80% de líneas | < 2 minutos |
| Integration | Todos los endpoints críticos | < 5 minutos |
| E2E | Flujos principales (happy path) | < 15 minutos |

## Unit Tests

### Qué testear

- Lógica de negocio (cálculos, validaciones, transformaciones)
- Funciones puras
- Edge cases y condiciones de error

### Qué NO testear

- Getters/setters triviales
- Código generado
- Librerías de terceros

### Herramientas

| Stack | Framework | Mocking |
|-------|-----------|---------|
| Python | `pytest` | `pytest-mock`, `unittest.mock` |
| TypeScript | `vitest` | Built-in mocks |
| React | `vitest` + `@testing-library/react` | MSW para API |

### Ejemplo (Python)

```python
# test_pricing.py
import pytest
from services.pricing import calculate_total

class TestCalculateTotal:
    def test_single_adult(self):
        assert calculate_total(adults=1, children=0, base_price=100) == 100.0
    
    def test_children_discount(self):
        # Children get 50% discount
        assert calculate_total(adults=1, children=1, base_price=100) == 150.0
    
    def test_group_discount(self):
        # Groups of 5+ get 10% off
        assert calculate_total(adults=5, children=0, base_price=100) == 450.0
    
    def test_zero_passengers_raises(self):
        with pytest.raises(ValueError, match="At least one passenger required"):
            calculate_total(adults=0, children=0, base_price=100)
```

## Integration Tests

### Qué testear

- Endpoints de la API (request → response)
- Interacciones con base de datos
- Integraciones con servicios externos (usando mocks/stubs)

### Herramientas

| Stack | Framework |
|-------|-----------|
| Python/FastAPI | `httpx` + `pytest` |
| Node/Express | `supertest` |
| Base de datos | Testcontainers |

### Ejemplo (FastAPI)

```python
# test_bookings_api.py
import pytest
from httpx import AsyncClient
from main import app

@pytest.mark.asyncio
async def test_create_booking():
    async with AsyncClient(app=app, base_url="http://test") as client:
        response = await client.post("/api/bookings", json={
            "flight_id": "FL-001",
            "passengers": 2,
            "contact_email": "test@example.com"
        })
    assert response.status_code == 201
    assert "booking_id" in response.json()

async def test_create_booking_invalid_email():
    async with AsyncClient(app=app, base_url="http://test") as client:
        response = await client.post("/api/bookings", json={
            "flight_id": "FL-001",
            "passengers": 2,
            "contact_email": "not-an-email"
        })
    assert response.status_code == 422
```

## E2E Tests

### Qué testear

- Flujo completo de reserva (buscar → seleccionar → pagar → confirmar)
- Flujo de login/registro
- Flujos de administración críticos

### Herramientas

- **Playwright** para web
- **Detox** para mobile

### Convenciones

- Los E2E se ejecutan en **staging** antes de cada deploy a producción
- Máximo **20 tests E2E** para mantener el tiempo < 15 minutos
- Usar **data factories** para crear datos de test, nunca datos de producción

## Ejecución en CI

```yaml
# Orden de ejecución en el pipeline
1. Lint + Type check        (30s)
2. Unit tests               (2 min)
3. Integration tests        (5 min)  
4. Build                    (3 min)
5. E2E tests (staging)      (15 min) ← solo en main/release
```

## Nomenclatura de tests

```
test_{qué_se_testea}_{condición}_{resultado_esperado}
```

Ejemplos:
- `test_calculate_total_with_group_discount_applies_10_percent`
- `test_create_booking_invalid_email_returns_422`
- `test_login_expired_token_redirects_to_login`

## Test Data

- **Nunca usar datos reales** de producción en tests
- Usar factories/fixtures para generar datos
- Los datos de test se limpian automáticamente después de cada test run
- Mantener un directorio `fixtures/` en cada proyecto de test

---

> **Última actualización:** Marzo 2026  
> **Responsable:** QA Lead + Engineering Leads

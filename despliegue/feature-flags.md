# 🚩 Feature Flags

## Herramienta

Usamos **LaunchDarkly** para la gestión de feature flags en todos los entornos.

- **Dashboard:** https://app.launchdarkly.com/w2m
- **SDKs:** Python SDK, JavaScript SDK (browser), React SDK

## Cuándo usar feature flags

| Situación | Usar flag? |
|-----------|-----------|
| Feature nueva que tarda > 3 días | ✅ Sí |
| Cambio de UI significativo | ✅ Sí |
| Migración de datos o servicio | ✅ Sí |
| Experimento A/B | ✅ Sí |
| Bugfix simple | ❌ No |
| Refactor interno sin cambio de comportamiento | ❌ No |
| Actualización de dependencias | ❌ No |

## Convenciones de naming

```
{equipo}.{feature}.{descripcion}
```

Ejemplos:
- `booking.payment.multi-currency`
- `flights.search.new-algorithm`
- `platform.auth.passkey-login`

## Ciclo de vida

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Crear    │───▶│ Dev: ON  │───▶│ Staging: │───▶│ Prod:    │
│ Flag     │    │ Stg: OFF │    │   ON     │    │ Canary   │
│          │    │ Prod:OFF │    │          │    │ → 100%   │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                                      │
                                              ┌───────▼──────┐
                                              │ Eliminar     │
                                              │ flag y código│
                                              │ (cleanup)    │
                                              └──────────────┘
```

### Rollout progresivo en producción

1. **Canary (5%)** — Solo tráfico interno + beta testers → 24h de observación
2. **Early adopters (25%)** — Usuarios seleccionados → 48h de observación
3. **General (50%)** — Mitad del tráfico → 24h de observación
4. **Full rollout (100%)** — Todo el tráfico → 1 semana estable
5. **Cleanup** — Eliminar el flag del código y de LaunchDarkly

## Implementación en código

### Python (Backend)

```python
from launchdarkly import LDClient

ld_client = LDClient(sdk_key=settings.LAUNCHDARKLY_SDK_KEY)

def search_flights(query: SearchQuery, user: User) -> list[Flight]:
    context = ld_client.context_from(user)
    
    if ld_client.variation("flights.search.new-algorithm", context, False):
        return new_search_algorithm(query)
    else:
        return legacy_search(query)
```

### React (Frontend)

```tsx
import { useFlags } from 'launchdarkly-react-client-sdk';

function PaymentForm() {
  const { bookingPaymentMultiCurrency } = useFlags();
  
  return (
    <form>
      {bookingPaymentMultiCurrency && <CurrencySelector />}
      <PaymentDetails />
      <SubmitButton />
    </form>
  );
}
```

## Limpieza de flags

**Regla:** Todo flag debe ser **eliminado del código** máximo **30 días** después de alcanzar el 100% en producción.

Proceso de limpieza:
1. Verificar que el flag está al 100% en todos los entornos
2. Crear un PR eliminando el condicional del flag (dejar solo la rama `true`)
3. Tras merge, archivar el flag en LaunchDarkly
4. Cerrar el ticket de Jira asociado

### Bot de recordatorio

Un bot de Slack notifica semanalmente en `#dev-cleanup` los flags que llevan más de 30 días al 100%.

## Reglas de seguridad

- **Kill switch:** Todo flag debe poder desactivarse en < 1 minuto
- **Fallback:** El comportamiento sin flag (valor `false`) siempre debe ser la versión estable
- **No anidar flags:** Un flag no debe depender del estado de otro flag
- **Documentar:** Cada flag debe tener una descripción clara en LaunchDarkly

---

> **Última actualización:** Enero 2026  
> **Responsable:** Engineering Leads

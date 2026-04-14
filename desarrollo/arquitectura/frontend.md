# 🎨 Arquitectura Frontend

## Stack tecnológico

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| React | 18.x | UI framework |
| TypeScript | 5.x | Lenguaje |
| Next.js | 14.x | Framework (SSR/SSG) |
| Tailwind CSS | 3.x | Estilos |
| Zustand | 4.x | Estado global |
| React Query | 5.x | Data fetching y cache |
| React Hook Form | 7.x | Formularios |
| Zod | 3.x | Validación de schemas |
| Vitest | 1.x | Unit testing |
| Playwright | 1.x | E2E testing |
| Storybook | 8.x | Documentación de componentes |

## Estructura del proyecto

```
src/
├── app/                    # Next.js App Router (pages)
│   ├── (marketing)/        # Páginas públicas
│   ├── (booking)/          # Flujo de reserva
│   ├── (dashboard)/        # Panel de usuario
│   └── layout.tsx
├── components/
│   ├── ui/                 # Componentes base (Button, Input, Modal)
│   ├── booking/            # Componentes de reserva
│   ├── flights/            # Componentes de vuelos
│   └── shared/             # Componentes compartidos
├── hooks/                  # Custom hooks
├── lib/                    # Utilidades y configuración
│   ├── api/                # Clientes API
│   ├── utils/              # Funciones helper
│   └── constants.ts        # Constantes
├── stores/                 # Zustand stores
├── types/                  # TypeScript types/interfaces
└── styles/                 # Estilos globales
```

## Patrones

### Componentes

- **Atomic Design:** Atoms → Molecules → Organisms → Templates → Pages
- **Server Components** por defecto; `'use client'` solo cuando sea necesario
- **Composición sobre herencia:** Usar props y children, no extensión de clases

### Estado

- **Server state:** React Query (datos del API)
- **Client state:** Zustand (UI state, formularios complejos)
- **URL state:** `useSearchParams` (filtros, paginación)
- **No usar** Redux ni Context API para estado global

### Data fetching

```typescript
// ✅ Patrón correcto: React Query + API client
const { data: flights, isLoading } = useQuery({
  queryKey: ['flights', { origin, destination, date }],
  queryFn: () => flightsApi.search({ origin, destination, date }),
  staleTime: 5 * 60 * 1000, // 5 minutos de cache
});
```

### Error Handling

- **Error boundaries** para errores de renderizado
- **React Query** gestiona errores de API automáticamente
- **Toast notifications** para feedback al usuario
- **Sentry** para tracking de errores en producción

## Performance

- **Core Web Vitals** como métricas principales (LCP < 2.5s, FID < 100ms, CLS < 0.1)
- **Image optimization** con `next/image`
- **Code splitting** automático con Next.js
- **Lazy loading** para componentes pesados debajo del fold
- **Service Worker** para caching de assets estáticos

## Accesibilidad

- **WCAG 2.1 nivel AA** como mínimo
- Usar elementos semánticos (`<nav>`, `<main>`, `<article>`)
- Todos los interactivos accesibles por teclado
- `aria-labels` en iconos y elementos no textuales
- Contrast ratio mínimo de 4.5:1

---

> **Última actualización:** Febrero 2026  
> **Responsable:** Frontend Lead

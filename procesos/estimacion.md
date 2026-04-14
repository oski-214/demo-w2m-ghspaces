# 📐 Estimación

## Método: Story Points con escala Fibonacci

Usamos **story points** con la escala Fibonacci modificada: **1, 2, 3, 5, 8, 13**.

> Story points miden **complejidad + incertidumbre + esfuerzo**, no tiempo.

## Escala de referencia

| SP | Complejidad | Incertidumbre | Ejemplo |
|----|-------------|---------------|---------|
| **1** | Trivial | Ninguna | Cambiar un texto, fix de typo |
| **2** | Baja | Mínima | Añadir un campo a un formulario |
| **3** | Media-baja | Baja | Nuevo endpoint CRUD sencillo |
| **5** | Media | Moderada | Feature con lógica de negocio moderada |
| **8** | Alta | Considerable | Feature cross-service o con integración externa |
| **13** | Muy alta | Alta | Debe dividirse en tareas más pequeñas |

### Regla: Si es > 13, hay que dividir

Un ticket de 13 puntos indica que probablemente necesita ser descompuesto en subtareas más pequeñas antes de comprometerse en un sprint.

## Proceso de estimación: Planning Poker

1. El PO presenta el ticket (descripción, acceptance criteria)
2. El equipo hace preguntas (máximo 5 minutos por ticket)
3. Cada miembro selecciona su estimación en secreto
4. Todos revelan al mismo tiempo
5. Si hay **consenso** (misma cifra o cifras adyacentes): se toma la moda
6. Si hay **divergencia** (diferencia > 3 puntos): debate de 2 minutos entre el más alto y el más bajo
7. Re-votar una vez. Si sigue habiendo divergencia, se toma la **mediana**

### Herramienta

Usamos **Planning Poker** integrado en Jira (plugin Agile Poker).

## T-Shirt Sizing (para refinement)

Para estimaciones rápidas en refinement usamos t-shirt sizing:

| Talla | Equivalente SP | Significado |
|-------|---------------|-------------|
| **XS** | 1 | Trivial, menos de medio día |
| **S** | 2-3 | Sencillo, 1 día |
| **M** | 5 | Moderado, 2-3 días |
| **L** | 8 | Complejo, 3-5 días |
| **XL** | 13+ | Muy complejo, necesita dividirse |

## Velocity

- La velocity se mide como el **promedio de SP completados** en los últimos 3 sprints
- No se usa para comparar equipos, solo para planificación interna
- Se ajusta tras cambios de equipo (altas, bajas, vacaciones)

### Ejemplo

| Sprint | SP comprometidos | SP completados |
|--------|-----------------|----------------|
| Sprint 23 | 34 | 31 |
| Sprint 24 | 32 | 33 |
| Sprint 25 | 35 | 30 |
| **Media** | **33.7** | **31.3** |

Para el Sprint 26, el equipo debería comprometerse con ~**31 SP**.

## Anti-patrones a evitar

| Anti-patrón | Por qué es malo | Qué hacer |
|------------|-----------------|-----------|
| Estimar en horas | Crea presión de tiempo, ignora complejidad | Usar story points |
| Que el lead estime por todos | No aprovecha el conocimiento colectivo | Planning poker |
| Inflar estimaciones | Velocity artificial, sprint planning inútil | Ser honesto, dividir tickets grandes |
| No re-estimar | Las cosas cambian, las estimaciones también | Ajustar si se descubre complejidad |
| Castigar por estimaciones "erróneas" | Nadie querrá estimar honestamente | Las estimaciones son estimaciones, no compromisos |

---

> **Última actualización:** Enero 2026  
> **Responsable:** Scrum Masters

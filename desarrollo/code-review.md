# 🔍 Guía de Code Review

## Propósito

Las code reviews son una práctica fundamental para mantener la calidad del código, compartir conocimiento y detectar problemas antes de que lleguen a producción.

## Roles

| Rol | Responsabilidad |
|-----|----------------|
| **Autor** | Prepara un PR limpio, descriptivo y de tamaño razonable |
| **Reviewer** | Revisa el código buscando correctitud, claridad y mantenibilidad |
| **Approver** | Da la aprobación final (puede ser el mismo reviewer) |

## Qué revisar

### Checklist del reviewer

- [ ] **Correctitud:** ¿El código hace lo que dice el ticket?
- [ ] **Tests:** ¿Hay tests que cubran los cambios? ¿Son significativos?
- [ ] **Seguridad:** ¿Hay inputs sin validar? ¿Secretos expuestos? ¿SQL injection?
- [ ] **Performance:** ¿Hay queries N+1? ¿Bucles innecesarios? ¿Memoria excesiva?
- [ ] **Legibilidad:** ¿Se entiende el código sin necesidad de explicación adicional?
- [ ] **Naming:** ¿Los nombres de variables, funciones y clases son descriptivos?
- [ ] **DRY:** ¿Hay duplicación que debería extraerse?
- [ ] **Error handling:** ¿Se manejan los errores correctamente?
- [ ] **Backwards compatibility:** ¿Los cambios rompen algo existente?
- [ ] **Documentación:** ¿Se actualizaron los READMEs o docs si aplica?

### Qué NO revisar

- Estilo de código (lo maneja el linter/formatter automáticamente)
- Preferencias personales que no afectan la calidad
- Cosas fuera del alcance del PR

## Cómo dar feedback

### Prefijos de comentarios

| Prefijo | Significado | Bloquea merge? |
|---------|-------------|----------------|
| `blocker:` | Debe corregirse antes de merge | ✅ Sí |
| `suggestion:` | Mejora recomendada pero no obligatoria | ❌ No |
| `question:` | Necesito entender la decisión | ❌ No |
| `nit:` | Detalle menor, cosmético | ❌ No |
| `praise:` | Algo bien hecho, refuerzo positivo | ❌ No |

### Ejemplos de buen feedback

```
# ✅ Bien
blocker: Esta query puede causar N+1. Considera usar `select_related()` 
para cargar las relaciones en una sola query.

suggestion: Podrías extraer esta lógica a un método privado para mejorar 
la legibilidad. Algo como `_calculate_discount()`.

praise: Excelente manejo del caso edge con fechas futuras. 
No lo habría pensado.
```

```
# ❌ Mal  
"Esto está mal"
"No me gusta"
"¿Por qué hiciste esto?"
"Yo lo haría diferente"
```

## Tiempos

| Métrica | Objetivo |
|---------|----------|
| Primera revisión | < 24 horas |
| Respuesta a comentarios | < 12 horas |
| PR abierto total | < 3 días |
| Tamaño ideal de PR | < 400 líneas cambiadas |

## Reglas de aprobación

| Tipo de cambio | Approvals requeridos |
|---------------|---------------------|
| Cambio estándar | 1 |
| Infraestructura / IaC | 2 |
| Autenticación / seguridad | 2 + security review |
| Pagos / datos sensibles | 2 + lead approval |
| Cambio en CI/CD | 2 |
| Solo documentación | 1 |

## PRs grandes

Si un PR tiene más de **400 líneas cambiadas**:

1. Considera dividirlo en PRs más pequeños
2. Si no es posible, añade una descripción detallada del approach
3. Organiza los commits de forma lógica para revisar commit por commit
4. Ofrece una sesión de walkthrough al reviewer

## Auto-merge

Se permite auto-merge (sin review) solo para:

- Actualizaciones de dependencias via Dependabot (si CI pasa)
- Cambios de typos en documentación (< 5 líneas)

---

> **Última actualización:** Febrero 2026  
> **Responsable:** Engineering Leads

# 📦 Gestión de Dependencias

## Política general

- Las dependencias se actualizan de forma **proactiva y regular**
- Toda dependencia debe estar **justificada** (no añadir paquetes innecesarios)
- Las vulnerabilidades críticas y altas se parchean en **menos de 7 días**

## Herramientas

| Herramienta | Uso |
|-------------|-----|
| **Dependabot** | Alertas de seguridad y PRs automáticos (GitHub) |
| **Snyk** | Escaneo de vulnerabilidades en CI/CD |
| **Poetry** | Gestión de dependencias Python |
| **pnpm** | Gestión de dependencias Node.js |

## Proceso de actualización

### Actualizaciones automáticas (Dependabot)

Dependabot está configurado para crear PRs automáticos:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    reviewers:
      - "w2m-travel/backend-team"
    labels:
      - "dependencies"
    open-pull-requests-limit: 10

  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    reviewers:
      - "w2m-travel/frontend-team"
    labels:
      - "dependencies"
```

### Proceso para PRs de Dependabot

1. Dependabot crea el PR automáticamente
2. CI ejecuta build + tests
3. Si CI pasa y es un **patch version**: merge automático (auto-merge habilitado)
4. Si es **minor version**: review de 1 dev
5. Si es **major version**: review de 2 devs + testing manual

### Actualizaciones manuales (mensuales)

El primer lunes de cada mes, el equipo dedica tiempo a actualizar dependencias:

```bash
# Python
poetry update
poetry show --outdated

# Node.js
pnpm update
pnpm outdated
```

## Vulnerabilidades

### Clasificación

| Severidad | Plazo de resolución | Ejemplo |
|-----------|-------------------|---------|
| **Crítica** (CVSS ≥ 9.0) | 24 horas | RCE, SQL injection en dependencia |
| **Alta** (CVSS 7.0-8.9) | 7 días | XSS, AuthN bypass |
| **Media** (CVSS 4.0-6.9) | 30 días | Information disclosure |
| **Baja** (CVSS < 4.0) | Próximo ciclo de mantenimiento | DoS menor |

### Proceso ante vulnerabilidad

1. Snyk/Dependabot notifica la vulnerabilidad
2. El equipo de seguridad evalúa el impacto real
3. Si hay parche disponible: actualizar inmediatamente
4. Si no hay parche: evaluar mitigaciones temporales
5. Documentar la decisión en el ticket de Jira

## Reglas para añadir dependencias

Antes de añadir una nueva dependencia, verificar:

- [ ] ¿Realmente la necesitamos? ¿Se puede implementar con lo que ya tenemos?
- [ ] ¿Está activamente mantenida? (commits recientes, issues respondidos)
- [ ] ¿Tiene una licencia compatible? (MIT, Apache 2.0, BSD → OK)
- [ ] ¿Cuántas dependencias transitivas añade?
- [ ] ¿Tiene vulnerabilidades conocidas?
- [ ] ¿El equipo la ha usado antes o es nueva tecnología?

### Licencias permitidas

| Licencia | Permitida | Notas |
|----------|-----------|-------|
| MIT | ✅ | Sin restricciones |
| Apache 2.0 | ✅ | Sin restricciones |
| BSD (2/3 clause) | ✅ | Sin restricciones |
| ISC | ✅ | Sin restricciones |
| LGPL | ⚠️ | Consultar con legal |
| GPL | ❌ | No permitida (copyleft) |
| AGPL | ❌ | No permitida (copyleft fuerte) |

---

> **Última actualización:** Febrero 2026  
> **Responsable:** Engineering Leads + Security Team

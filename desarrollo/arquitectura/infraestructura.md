# ☁️ Infraestructura

## Proveedor cloud

**Microsoft Azure** — Región principal: **West Europe (Netherlands)**. Región secundaria: **North Europe (Ireland)**.

## Diagrama de infraestructura

```
┌──────────────────────────────────────────────────────────────────┐
│                        AZURE - West Europe                        │
│                                                                    │
│  ┌───────────────────────────────────────────────┐                │
│  │              Azure Front Door (CDN + WAF)      │                │
│  └───────────────────┬───────────────────────────┘                │
│                      │                                             │
│  ┌───────────────────▼───────────────────────────┐                │
│  │           Azure API Management (APIM)          │                │
│  │         Rate limiting, Auth, Routing            │                │
│  └──┬──────┬──────┬──────┬──────┬────────────────┘                │
│     │      │      │      │      │                                  │
│  ┌──▼──┐┌──▼──┐┌──▼──┐┌──▼──┐┌──▼──┐                             │
│  │AKS  ││AKS  ││AKS  ││AKS  ││AKS  │   Azure Kubernetes Service  │
│  │Book ││Fly  ││Hotel││Activ││Pay  │   (Microservices)            │
│  └──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘                             │
│     │      │      │      │      │                                  │
│  ┌──▼──────▼──────▼──────▼──────▼────┐                            │
│  │       Azure Service Bus            │                            │
│  │    (Topics, Subscriptions)         │                            │
│  └───────────────────────────────────┘                            │
│                                                                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐         │
│  │PostgreSQL│ │  Redis   │ │Key Vault │ │ Blob Storage │         │
│  │Flexible  │ │ Cache    │ │(Secrets) │ │ (Files/imgs) │         │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘         │
│                                                                    │
│  ┌──────────────────────────────────────┐                         │
│  │         Azure Monitor + Log Analytics│                         │
│  │    Application Insights, Alerts      │                         │
│  └──────────────────────────────────────┘                         │
│                                                                    │
└──────────────────────────────────────────────────────────────────┘
```

## Componentes principales

| Componente | Servicio Azure | SKU/Tier | Propósito |
|-----------|---------------|----------|-----------|
| CDN + WAF | Azure Front Door | Premium | Distribución global, protección DDoS |
| API Gateway | Azure API Management | Standard v2 | Routing, rate limiting, auth |
| Compute | Azure Kubernetes Service | Standard | Orquestación de microservicios |
| Base de datos | Azure Database for PostgreSQL | Flexible Server (GP) | Datos persistentes |
| Cache | Azure Cache for Redis | Standard C2 | Cache, sesiones, rate limiting |
| Mensajería | Azure Service Bus | Standard | Eventos entre servicios |
| Secretos | Azure Key Vault | Standard | Secretos, certificados, claves |
| Storage | Azure Blob Storage | Hot (LRS) | Imágenes, documentos, backups |
| Monitoring | Azure Monitor | — | Logs, métricas, alertas |
| CI/CD | GitHub Actions | — | Build, test, deploy |
| Container Registry | Azure Container Registry | Basic | Imágenes Docker |
| DNS | Azure DNS | — | Gestión de dominios |

## Entornos

| Entorno | Propósito | Cluster AKS | Base de datos | Acceso |
|---------|-----------|-------------|---------------|--------|
| **dev** | Desarrollo diario | 2 nodos (B4ms) | Burstable B2s | Todos los devs |
| **staging** | Pre-producción, QA | 3 nodos (D4s_v3) | GP D2s_v3 | Devs + QA |
| **production** | Producción | 5 nodos (D8s_v3) | GP D4s_v3 HA | SRE + Leads |

## Networking

- **VNet** con subnets separadas para AKS, BD, Redis y Service Bus
- **Private Endpoints** para todos los servicios PaaS (sin acceso público)
- **NSG** (Network Security Groups) con reglas least-privilege
- **Azure Firewall** para tráfico egress
- Comunicación interna via **Service Mesh** (Istio)

## IaC (Infrastructure as Code)

- **Terraform** para toda la infraestructura
- Repositorio: `platform-infra-terraform`
- State almacenado en **Azure Blob Storage** con locking via lease
- Módulos reutilizables para componentes comunes
- Plan obligatorio antes de apply (revisado por 2 personas)

## Disaster Recovery

| Componente | RPO | RTO | Estrategia |
|-----------|-----|-----|------------|
| Base de datos | 5 min | 1 hora | Geo-replication a North Europe |
| Blob Storage | <1 min | 1 hora | GRS (Geo-Redundant Storage) |
| AKS | N/A | 30 min | Re-deploy en región secundaria |
| Configuración | 0 | 15 min | IaC (Terraform) |

## Costes (estimación mensual)

| Componente | Coste estimado |
|-----------|---------------|
| AKS (prod) | ~€2,500 |
| PostgreSQL (prod) | ~€800 |
| Redis | ~€300 |
| APIM | ~€600 |
| Front Door | ~€400 |
| Service Bus | ~€100 |
| Storage + otros | ~€300 |
| **Total estimado** | **~€5,000/mes** |

---

> **Última actualización:** Marzo 2026  
> **Responsable:** Platform / SRE Team  
> **Contacto:** platform@w2m.com

# 🔒 Política de Seguridad

## Alcance

Esta política aplica a todos los empleados, contratistas y colaboradores externos que tengan acceso a los sistemas de W2M Travel Group.

## Gestión de contraseñas

### Requisitos mínimos

- Longitud mínima: **16 caracteres**
- Debe incluir: mayúsculas, minúsculas, números y al menos 1 carácter especial
- No reutilizar las últimas **12 contraseñas**
- Cambio obligatorio cada **90 días** para cuentas privilegiadas
- Cambio cada **180 días** para cuentas estándar

### Gestor de contraseñas

- Es **obligatorio** usar el gestor corporativo (1Password Teams)
- Prohibido almacenar contraseñas en texto plano, navegadores o post-its
- Compartir credenciales solo a través del vault compartido del equipo

## Autenticación multifactor (MFA)

| Servicio | MFA obligatorio | Método preferido |
|----------|----------------|-----------------|
| GitHub Enterprise | ✅ Sí | TOTP / Security Key |
| Azure Portal | ✅ Sí | Microsoft Authenticator |
| Slack | ✅ Sí | TOTP |
| Email corporativo | ✅ Sí | Microsoft Authenticator |
| VPN | ✅ Sí | Certificado + TOTP |
| Servicios internos (Jira, Confluence) | ✅ Sí | SSO con Entra ID |

## Acceso remoto y VPN

- Todo acceso a recursos internos desde fuera de la oficina **requiere VPN**
- La VPN usa **WireGuard** con certificados individuales
- Las sesiones VPN se desconectan automáticamente tras **8 horas** de inactividad
- Prohibido usar VPNs de terceros o proxies para acceder a recursos corporativos

## Dispositivos

### Portátiles corporativos

- Cifrado de disco completo obligatorio (BitLocker en Windows, FileVault en macOS)
- Actualizaciones del SO aplicadas en un máximo de **7 días** tras su publicación
- Antivirus/EDR corporativo (CrowdStrike Falcon) siempre activo
- Bloqueo automático de pantalla tras **5 minutos** de inactividad

### Dispositivos personales (BYOD)

- Solo permitidos para Slack y email (no para acceso a código o infraestructura)
- Requieren inscripción en Intune para configuración básica de seguridad
- No se permite almacenar código fuente en dispositivos personales

## Gestión de secretos y credenciales

- Los secretos de aplicación se almacenan en **Azure Key Vault**
- Prohibido hardcodear secretos en el código fuente
- Los secretos en CI/CD se gestionan mediante **GitHub Secrets** (org-level o repo-level)
- Rotación de secretos de producción cada **60 días**
- Los tokens de servicio tienen una vida máxima de **90 días**

## Clasificación de la información

| Nivel | Descripción | Ejemplos | Controles |
|-------|-------------|----------|-----------|
| **Público** | Información publicable | Docs en repos públicos, blog | Ninguno especial |
| **Interno** | Solo para empleados | Wikis internas, Slack general | Autenticación requerida |
| **Confidencial** | Acceso restringido | Datos financieros, contratos | MFA + need-to-know |
| **Secreto** | Altamente sensible | Datos de clientes, credenciales prod | MFA + auditoría + cifrado |

## Respuesta ante incidentes

1. **Detectar:** Si sospechas de un incidente de seguridad, notifica inmediatamente al canal `#seguridad-incidentes`
2. **Contener:** No intentes solucionar por tu cuenta; el equipo de seguridad tomará control
3. **Escalar:** Incidentes P1 (brecha de datos) se escalan al CISO en menos de **30 minutos**
4. **Documentar:** Todo incidente se documenta en un [postmortem](../procesos/postmortem.md)

## Auditorías

- Se realizan auditorías de acceso **trimestrales**
- Los accesos no utilizados en 90 días se revocan automáticamente
- Log de auditoría se retiene durante **2 años**

---

> **Última actualización:** Marzo 2026  
> **Responsable:** Equipo de Seguridad (CISO)  
> **Contacto:** seguridad@w2m.com

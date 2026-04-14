# 💻 Setup Local

## Requisitos previos

Asegúrate de tener instaladas las [herramientas obligatorias](herramientas.md) antes de continuar.

## 1. Clonar los repositorios

```bash
# Crear directorio de trabajo
mkdir -p ~/w2m && cd ~/w2m

# Clonar los servicios principales
gh repo clone w2m-travel/booking-service
gh repo clone w2m-travel/flights-service
gh repo clone w2m-travel/hotels-service
gh repo clone w2m-travel/activities-service
gh repo clone w2m-travel/web-frontend

# Clonar la infraestructura (solo si trabajas en platform)
gh repo clone w2m-travel/platform-infra-terraform
```

## 2. Configurar Python (para servicios backend)

```bash
# Instalar Python 3.12 con pyenv
pyenv install 3.12.2
pyenv global 3.12.2

# Verificar versión
python --version  # Python 3.12.2

# Instalar Poetry
curl -sSL https://install.python-poetry.org | python3 -
```

### Para cada servicio Python

```bash
cd booking-service

# Crear entorno virtual e instalar dependencias
poetry install

# Activar el entorno
poetry shell

# Copiar variables de entorno
cp .env.example .env
# Editar .env con tus valores locales

# Ejecutar migraciones
alembic upgrade head

# Arrancar el servicio
uvicorn src.main:app --reload --port 8001
```

## 3. Configurar Node.js (para frontend y servicios Node)

```bash
# Instalar Node.js 20 LTS con nvm
nvm install 20
nvm use 20

# Verificar versión
node --version  # v20.x.x

# Instalar pnpm
npm install -g pnpm
```

### Para el frontend

```bash
cd web-frontend

# Instalar dependencias
pnpm install

# Copiar variables de entorno
cp .env.local.example .env.local

# Arrancar en modo desarrollo
pnpm dev  # http://localhost:3000
```

## 4. Docker y servicios de infraestructura local

```bash
# Levantar PostgreSQL, Redis y otros servicios
cd booking-service
docker compose up -d

# Verificar que están corriendo
docker compose ps
```

Servicios que levanta `docker-compose.yml`:

| Servicio | Puerto | Credenciales locales |
|----------|--------|---------------------|
| PostgreSQL | 5432 | `postgres:postgres` |
| Redis | 6379 | Sin contraseña |
| LocalStack (AWS mock) | 4566 | N/A |
| MailHog (email mock) | 8025 | N/A |

## 5. Configurar IDE (VS Code)

### Extensiones recomendadas

El repositorio incluye un `.vscode/extensions.json` con las extensiones recomendadas. VS Code te pedirá instalarlas automáticamente.

Extensiones clave:
- **Python** (ms-python.python)
- **Pylance** (ms-python.vscode-pylance)
- **Ruff** (charliermarsh.ruff)
- **ESLint** (dbaeumer.vscode-eslint)
- **Prettier** (esbenp.prettier-vscode)
- **GitLens** (eamodio.gitlens)
- **Docker** (ms-azuretools.vscode-docker)
- **GitHub Copilot** (github.copilot)

### Settings

El repositorio incluye `.vscode/settings.json` con la configuración del equipo. No lo modifiques; usa tus user settings para personalizaciones.

## 6. Verificar que todo funciona

```bash
# Backend: ejecutar tests
cd booking-service
pytest tests/unit/ -v

# Frontend: ejecutar tests
cd web-frontend
pnpm test

# Verificar que el servicio arranca
cd booking-service
uvicorn src.main:app --reload --port 8001
# Abrir http://localhost:8001/docs → Swagger UI
```

## 7. Configurar Git

```bash
# Configurar nombre y email
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@w2m.com"

# Configurar firma de commits (recomendado)
git config --global commit.gpgsign true

# Configurar pull con rebase
git config --global pull.rebase true

# Configurar default branch
git config --global init.defaultBranch main
```

## Troubleshooting

| Problema | Solución |
|----------|----------|
| `poetry install` falla | Asegúrate de usar Python 3.12: `pyenv shell 3.12.2` |
| Docker no arranca | Verificar que Docker Desktop está corriendo |
| Puerto ocupado | `lsof -i :PORT` y mata el proceso |
| Tests de integración fallan | Verifica que `docker compose up -d` está corriendo |
| `permission denied` en macOS | `xattr -d com.apple.quarantine /path/to/binary` |

¿Problema no listado? Pregunta en `#onboarding` o `#dev-help` en Slack.

---

> **Última actualización:** Febrero 2026  
> **Responsable:** Engineering Leads

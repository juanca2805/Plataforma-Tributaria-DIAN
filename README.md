# ProyectoDian — Plataforma Tributaria

Repositorio de orquestación: une el backend (`Backend/ProyectoDian`, .NET 10) y el frontend
(`frontEnd`, React + Vite) como submodules de Git, junto con la configuración de Docker Compose
para levantar todo el stack (Postgres + API + Web) con un solo comando.

## Clonar el proyecto

```bash
git clone --recurse-submodules https://github.com/<tu-usuario>/<este-repo>.git DeclaracionDian
cd DeclaracionDian
```

Si ya clonaste sin `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

## Levantar todo con Docker

Requisito: Docker Desktop instalado y corriendo.

```bash
docker compose up -d --build
```

Esto construye las imágenes de la API y el frontend, levanta Postgres (con un volumen propio,
vacío en un clon nuevo) y aplica las migraciones de EF Core automáticamente al arrancar la API.

- Frontend: http://localhost:5174
- API / Swagger: http://localhost:5235/swagger
- Postgres: `localhost:55432` (usuario/clave por defecto: `User` / `UserDev`, base `robin`)

Para apagar todo (los datos quedan intactos en el volumen `postgres_data`):

```bash
docker compose down
```

Para reconstruir tras cambiar código:

```bash
docker compose up -d --build
```

## Motor de IA (análisis de documentos)

El análisis automático de documentos usa la API de Anthropic (Claude). Necesitas tu propia clave:

```bash
# En la raíz del repo, crea un .env (no se sube a git) con:
echo "ANTHROPIC_API_KEY=sk-ant-..." >> .env
```

Sin esta clave, la aplicación funciona igual, pero al intentar analizar un documento la API
responde con un error explicando que falta configurarla — el resto de la plataforma no se ve
afectado.

## Personalizar tu entorno local

`docker-compose.yml` es la configuración compartida (no la edites para tu caso particular).
Para overrides propios de tu máquina (por ejemplo, apuntar Postgres a datos que ya tenías antes
de usar Compose), crea un `docker-compose.override.yml` en esta misma carpeta — Docker Compose lo
combina automáticamente y este archivo no se sube al repo (ver `.gitignore`).

## Estructura

- `Backend/ProyectoDian/` — submodule del backend (.NET 10, Clean Architecture).
- `frontEnd/` — submodule del frontend (React 19 + TypeScript + Vite).
- `Documentacion/` — descripción funcional del proyecto y el esquema de base de datos.
- `docker-compose.yml` — orquestación de los 3 servicios (postgres, api, web).

## Trabajar en el código

Cada submodule es un repositorio Git independiente con su propio remoto. Los cambios se hacen y
se suben normalmente dentro de `Backend/ProyectoDian` o `frontEnd`:

```bash
cd Backend/ProyectoDian
git add .
git commit -m "..."
git push
```

Después, desde la raíz, actualiza la referencia del submodule para que quede registrada:

```bash
cd ..
git add Backend/ProyectoDian
git commit -m "Actualiza referencia de Backend/ProyectoDian"
```

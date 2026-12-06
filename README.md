# UX Support — Gogs

> Respaldo técnico del proyecto, generado el 2026-12-06.

Definición Docker Compose para Gogs, el servicio de Git ligero autoalojado, respaldado por PostgreSQL y con volúmenes persistentes. Este repositorio contiene únicamente la configuración de despliegue; los datos y respaldos fueron excluidos.

## Contenido

- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos](#requisitos)
- [Despliegue](#despliegue)
- [Variables de entorno](#variables-de-entorno)
- [Operación](#operación)
- [Seguridad y datos excluidos](#seguridad-y-datos-excluidos)

## Arquitectura

| Servicio | Imagen / Build | Puertos | Depende de |
|---|---|---|---|
| `db` | `postgres:16-alpine` | — | — |
| `gogs` | `gogs/gogs:latest` | 3002:3000, 2222:22 | db |

**Características principales**

- Gogs autoalojado
- PostgreSQL como base de datos
- Volúmenes persistentes gestionados por Compose

## Estructura del proyecto

```text
├── README.md
├── docker-compose.yml
```

## Requisitos

- Docker Engine 24 o superior
- Docker Compose v2 (`docker compose`)
- Acceso a las imágenes y registros utilizados por los servicios

## Despliegue

```bash
# 1. Preparar variables de entorno
# revisar y crear .env si el compose lo requiere

# 2. Levantar el stack
docker compose up -d

# 3. Verificar estado y logs
docker compose ps
docker compose logs -f --tail=100
```

## Variables de entorno

El proyecto no incluye un archivo `.env.example`. Revisar el compose para detectar variables requeridas.

## Operación

```bash
docker compose restart <servicio>   # reiniciar un servicio
docker compose pull && docker compose up -d   # actualizar imágenes
docker compose down                # detener el stack (conserva volúmenes)
```

## Seguridad y datos excluidos

Este repositorio fue preparado como respaldo de código y configuración. Se excluyeron deliberadamente:

- Bases de datos, dumps SQL, archivos SQLite y volúmenes de datos (`volumes/`, `db_data/`, `pgdata/`, etc.).
- Archivos `.env` reales, certificados, claves privadas y material criptográfico.
- Credenciales y secretos embebidos en archivos de configuración; los valores fueron reemplazados por `CHANGE_ME`.
- Directorios de runtime (`data/`, `uploads/`, `logs/`, `storage/`, `node_modules/`, artefactos de build).

Antes de desplegar, completar las variables en `.env` con las credenciales del entorno y rotar cualquier secreto que haya estado expuesto.

## Origen

- **Host:** `10.250.10.25`
- **Ruta original:** `/root/proyectos/gogs`
- **Fecha de respaldo:** 2026-12-06

---
_Respaldo técnico de proyecto interno. Todos los derechos reservados._

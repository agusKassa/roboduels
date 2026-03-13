# RoboDuels

Proyecto full-stack para diseñar robots de combate y enfrentarlos en combates PvE y PvP.

- **Frontend**: Vue 3 + Vite + TypeScript
- **Backend**: Fastify + TypeScript + Prisma
- **Base de datos**: PostgreSQL
- **Cache**: Redis

---

## Requisitos previos

- [Node.js](https://nodejs.org/) >= 18
- [Docker](https://www.docker.com/) y Docker Compose

---

## Instalación

Estos pasos se hacen una sola vez después de clonar el repositorio.

### 1. Clonar el repositorio

```bash
git clone <url-del-repo>
cd roboduels
```

### 2. Instalar dependencias

```bash
npm run install:all
```

Esto instala las dependencias del frontend y el backend en un solo comando.

### 3. Configurar variables de entorno

```bash
cp backend/.env.example backend/.env
```

El archivo `.env` ya viene configurado para funcionar con Docker Compose localmente. Solo es necesario editarlo si se usan puertos o credenciales distintas.

### 4. Levantar la infraestructura (base de datos y Redis)

```bash
docker compose up -d
```

Esto inicia PostgreSQL en el puerto `5432` y Redis en el puerto `6379` en segundo plano.

### 5. Aplicar las migraciones de base de datos

```bash
npm run db:migrate --prefix backend
```

Al ejecutarse por primera vez, Prisma pedirá un nombre para la migración. Escribir `init` y pulsar Enter.

> Este paso solo es necesario la primera vez, o cuando se añadan cambios al schema de Prisma.

---

## Levantar el proyecto

Una vez completada la instalación, para el día a día solo son necesarios estos pasos.

**Terminal 1 — Backend:**

```bash
docker compose up -d
npm run dev:backend
```

El servidor estará disponible en `http://localhost:3000`.
Verificar que funciona en `http://localhost:3000/health`.

**Terminal 2 — Frontend:**

```bash
npm run dev:frontend
```

La aplicación estará disponible en `http://localhost:5173`.

---

## Scripts disponibles

Todos los scripts se ejecutan desde la raíz del proyecto.

| Script | Descripción |
|---|---|
| `npm run install:all` | Instala dependencias de frontend y backend |
| `npm run dev:backend` | Inicia el backend con hot-reload |
| `npm run dev:frontend` | Inicia el frontend en modo desarrollo |
| `npm run build:backend` | Compila el backend a JavaScript |
| `npm run build:frontend` | Genera el build de producción del frontend |
| `npm run db:migrate --prefix backend` | Crea y aplica una nueva migración de base de datos |
| `npm run db:generate --prefix backend` | Regenera el cliente de Prisma |
| `npm run db:studio --prefix backend` | Abre Prisma Studio para explorar la base de datos |

---

## Estructura del proyecto

```
roboduels/
├── frontend/               # Vue 3 + Vite + TypeScript
│   └── src/
│       ├── components/
│       ├── features/
│       ├── pages/
│       ├── stores/
│       ├── services/
│       ├── types/
│       └── composables/
├── backend/                # Fastify + TypeScript
│   ├── prisma/
│   │   └── schema.prisma   # Modelos de base de datos
│   ├── src/
│   │   ├── index.ts        # Entrada del servidor
│   │   └── modules/        # auth, users, robots, friends, combat, story
│   ├── .env                # Variables de entorno (no se sube al repo)
│   └── .env.example        # Plantilla de variables de entorno
├── docker-compose.yml      # PostgreSQL + Redis
├── roboduels.md            # Documento de diseño del proyecto
├── planificacion.md        # Tickets y estado del desarrollo
└── README.md
```

---

## Detener el proyecto

```bash
# Detener los contenedores (conserva los datos)
docker compose down

# Detener y eliminar todos los datos
docker compose down -v
```

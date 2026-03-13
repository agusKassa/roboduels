# Planificación — RoboDuels

Tickets de desarrollo organizados por fases. Cada ticket tiene un estado que se actualiza conforme avanza el trabajo.

**Estados:** `pendiente` | `en progreso` | `completado` | `bloqueado`

---

## Fase 1 — Infraestructura base

### TICKET-001 · Setup inicial del proyecto

**Estado:** `completado`

**Descripción:**
Crear la estructura base del monorepo con frontend (Vue + Vite + TypeScript) y backend (Fastify + TypeScript), incluyendo Docker Compose para PostgreSQL y Redis.

**Tareas:**
- [x] Crear estructura de carpetas del monorepo
- [x] Scaffoldear frontend con Vite (vue-ts)
- [x] Inicializar backend con Node + TypeScript + Fastify
- [x] Inicializar Prisma con schema completo
- [x] Configurar Docker Compose (postgres + redis)
- [x] Crear `.gitignore`, `.env.example`
- [x] Crear README con instrucciones de instalación

---

### TICKET-002 · Configuración de herramientas del frontend

**Estado:** `pendiente`

**Descripción:**
Instalar y configurar el stack completo del frontend: Vue Router, Pinia, Tailwind CSS, Axios y Vue Query.

**Tareas:**
- [ ] Instalar y configurar Vue Router
- [ ] Instalar y configurar Pinia
- [ ] Instalar y configurar Tailwind CSS
- [ ] Instalar Axios
- [ ] Instalar Vue Query (TanStack Query para Vue)
- [ ] Crear layout base y rutas iniciales (login, dashboard)
- [ ] Crear store vacío de usuario

---

### TICKET-003 · Migraciones iniciales de base de datos

**Estado:** `pendiente`

**Descripción:**
Aplicar el schema de Prisma a la base de datos y generar el cliente. Verificar que todos los modelos (User, Robot, Friendship, Combat, StoryProgress) se crean correctamente.

**Tareas:**
- [ ] Levantar Docker Compose
- [ ] Ejecutar `prisma migrate dev` con migración `init`
- [ ] Verificar tablas en Prisma Studio
- [ ] Añadir datos de prueba (seed) básicos para robots enemigos del modo historia

---

### TICKET-004 · Autenticación con Google OAuth

**Estado:** `pendiente`

**Descripción:**
Implementar login con Google usando NextAuth / Auth.js en el backend. El frontend debe mostrar el botón de login y manejar la sesión.

**Tareas:**
- [ ] Configurar proyecto en Google Cloud Console (OAuth 2.0)
- [ ] Instalar y configurar Auth.js en el backend
- [ ] Endpoint de callback OAuth
- [ ] Crear o buscar usuario en BD tras login
- [ ] Generar y devolver sesión/token JWT
- [ ] Frontend: botón "Login con Google"
- [ ] Frontend: guardar sesión en Pinia store
- [ ] Frontend: guard de rutas privadas con Vue Router

---

## Fase 2 — Core gameplay

### TICKET-005 · CRUD de robots (backend)

**Estado:** `pendiente`

**Descripción:**
Endpoints REST para crear, leer, actualizar y eliminar robots. Aplicar la restricción de máximo 3 robots por usuario.

**Tareas:**
- [ ] `GET /robots` — listar robots del usuario autenticado
- [ ] `POST /robots` — crear robot (validar máx. 3)
- [ ] `PUT /robots/:id` — editar robot
- [ ] `DELETE /robots/:id` — eliminar robot
- [ ] Validación de propiedad del robot (solo el dueño puede editar/borrar)

---

### TICKET-006 · Sistema de componentes y stats

**Estado:** `pendiente`

**Descripción:**
Definir el catálogo de componentes disponibles (armas, motores, armaduras, ruedas) y la lógica de cálculo de stats derivadas.

**Tareas:**
- [ ] Definir catálogo de componentes con sus stats (puede ser JSON estático al inicio)
- [ ] Implementar función de cálculo: `attack`, `speed`, `defense`, `durability`
- [ ] Implementar sistema de peso y límite por categoría
- [ ] Exponer endpoint `GET /components` con el catálogo
- [ ] Tests unitarios de la lógica de cálculo de stats

---

### TICKET-007 · Robot Builder UI

**Estado:** `pendiente`

**Descripción:**
Página de construcción de robots en el frontend. Selector de componentes con previsualización de stats en tiempo real.

**Tareas:**
- [ ] Página `/builder`
- [ ] Selector de componentes por categoría (arma, motor, armadura, ruedas)
- [ ] Panel de stats con actualización en tiempo real
- [ ] Indicador de peso total y límite
- [ ] Formulario para nombre del robot
- [ ] Botón guardar (llama a `POST /robots`)
- [ ] Listado de robots del usuario en `/dashboard`

---

### TICKET-008 · Visualización 3D del robot (básica)

**Estado:** `pendiente`

**Descripción:**
Integrar Three.js / TroisJS para mostrar una representación 3D básica del robot en el builder, con geometrías simples por componente.

**Tareas:**
- [ ] Instalar Three.js y TroisJS
- [ ] Canvas 3D en la página del builder
- [ ] Geometría base del robot (cuerpo, ruedas, arma)
- [ ] Cambio de geometría al cambiar componente
- [ ] Controles: rotar y zoom con el ratón

---

## Fase 3 — Combate

### TICKET-009 · Motor de combate (backend)

**Estado:** `pendiente`

**Descripción:**
Implementar la lógica determinística de combate por turnos. El motor calcula el resultado completo a partir de las stats de dos robots.

**Tareas:**
- [ ] Función `resolveCombat(robot1, robot2)` → log de turnos + ganador
- [ ] Fórmula de daño: `damage = (attack * random(0.8–1.2)) - defense` (mín. 1)
- [ ] Iniciativa por velocidad (robot más rápido ataca primero)
- [ ] Bucle de turnos hasta que un robot llega a 0 HP
- [ ] Guardar resultado en tabla `combats` y `combat_robots`
- [ ] Tests unitarios del motor de combate

---

### TICKET-010 · Modo historia — enemigos predefinidos

**Estado:** `pendiente`

**Descripción:**
Definir los robots enemigos del modo historia y cargarlos en la base de datos como seed. Implementar el endpoint de progresión.

**Tareas:**
- [ ] Seed con robots enemigos (Liga 1, Liga 2, Liga final)
- [ ] Seed con `story_progress` inicial para cada usuario (todos en `locked` salvo el primero)
- [ ] `GET /story` — devuelve progresión del usuario autenticado
- [ ] `POST /story/:enemyId/fight` — dispara el combate contra el enemigo

---

### TICKET-011 · Progresión del modo historia

**Estado:** `pendiente`

**Descripción:**
Al ganar un combate de historia, desbloquear el siguiente rival. Al perder, mantener el estado actual.

**Tareas:**
- [ ] Lógica de desbloqueo al ganar
- [ ] Actualizar `story_progress` en BD
- [ ] Frontend: página `/arena` con listado de rivales y estados (bloqueado / disponible / completado)
- [ ] Frontend: pantalla de resultado del combate (ganador, log de turnos)

---

## Fase 4 — Multiplayer

### TICKET-012 · Sistema de amigos

**Estado:** `pendiente`

**Descripción:**
Permitir buscar usuarios, enviar solicitudes de amistad y aceptarlas/rechazarlas.

**Tareas:**
- [ ] `GET /users/search?q=` — buscar usuarios por nombre o email
- [ ] `POST /friends/request/:userId` — enviar solicitud
- [ ] `POST /friends/accept/:friendshipId` — aceptar solicitud
- [ ] `POST /friends/block/:friendshipId` — bloquear
- [ ] `GET /friends` — listar amigos aceptados
- [ ] `GET /friends/requests` — listar solicitudes pendientes
- [ ] Frontend: página `/profile` con sección de amigos

---

### TICKET-013 · PvP entre amigos (WebSocket)

**Estado:** `pendiente`

**Descripción:**
Implementar el flujo de desafío entre amigos en tiempo real usando WebSocket. El servidor calcula el combate cuando ambos jugadores eligen su robot.

**Tareas:**
- [ ] Instalar y configurar Socket.IO en el backend
- [ ] Evento `challenge:send` — Jugador A desafía a Jugador B
- [ ] Evento `challenge:accept` — Jugador B acepta
- [ ] Evento `robot:select` — cada jugador elige su robot
- [ ] Servidor resuelve combate al recibir ambas selecciones
- [ ] Evento `combat:result` — envía resultado a ambos jugadores
- [ ] Frontend: notificación de desafío entrante
- [ ] Frontend: modal de selección de robot y pantalla de resultado

---

### TICKET-014 · Historial de combates

**Estado:** `pendiente`

**Descripción:**
Mostrar el historial completo de combates del usuario con detalles de cada enfrentamiento.

**Tareas:**
- [ ] `GET /combats` — historial paginado del usuario autenticado
- [ ] Frontend: sección de historial en `/profile`
- [ ] Mostrar: oponente, robot usado, resultado, fecha, modo (pvp/historia)

---

## Fase 5 — Mejoras visuales

### TICKET-015 · Animaciones de combate

**Estado:** `pendiente`

**Descripción:**
Añadir animaciones visuales a la pantalla de combate para hacer el resultado más dinámico y atractivo.

**Tareas:**
- [ ] Animación de ataque por turno (robot atacante se mueve hacia el defensor)
- [ ] Barra de HP animada
- [ ] Efecto de impacto al recibir daño
- [ ] Animación de victoria/derrota al finalizar el combate

---

### TICKET-016 · Robots 3D detallados

**Estado:** `pendiente`

**Descripción:**
Mejorar la representación 3D de los robots, sustituyendo geometrías básicas por modelos más elaborados o con más detalle visual por componente.

**Tareas:**
- [ ] Definir modelos o geometrías más detalladas por tipo de componente
- [ ] Aplicar materiales y colores según el componente seleccionado
- [ ] Iluminación mejorada en el canvas del builder
- [ ] Vista del robot en la pantalla de combate

---

### TICKET-017 · UI polish

**Estado:** `pendiente`

**Descripción:**
Revisión general de la interfaz para asegurar coherencia visual, accesibilidad y buena experiencia de usuario.

**Tareas:**
- [ ] Instalar y configurar Headless UI + Heroicons
- [ ] Diseño responsive para móvil
- [ ] Loading states y skeletons en todas las páginas con datos remotos
- [ ] Mensajes de error claros y manejados globalmente
- [ ] Transiciones de página con Vue Router
- [ ] Revisión de contraste y accesibilidad básica

---

## Notas

- Los tickets se actualizan conforme avanza el desarrollo.
- Un ticket puede abrirse en cualquier momento si surge trabajo no previsto.
- Los tickets bloqueados deben indicar de qué otro ticket dependen.

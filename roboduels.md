# Robot Combat Builder & Arena

Proyecto full-stack para diseñar robots de combate y enfrentarlos en un sistema de combates PvE y PvP.

## Objetivo del proyecto

- Demostrar arquitectura moderna de frontend y backend.
- Incluir autenticación real (Google).
- Modelado de datos relativamente complejo.
- Interacciones visuales atractivas.
- Sistema de combates y estadísticas.

## Tecnologías principales

- Frontend: Vue
- Backend: Node
- Base de datos: PostgreSQL

---

# 1. Arquitectura general

## Arquitectura propuesta

```
Client (SPA)
↓
API Backend
↓
Base de datos
```

## Componentes principales

### Frontend SPA
- Interfaz del usuario
- Constructor de robots
- Visualización de combates
- Gestión de amigos

### Backend API
- Autenticación
- Lógica de combate
- Gestión de robots
- Sistema de amistades
- Sistema de rankings

### Base de datos
- Usuarios
- Robots
- Combates
- Amistades
- Estadísticas

---

# 2. Stack tecnológico

## Frontend

### Framework principal
- **Vue.js** — framework reactivo para SPA.

### Bundler
- **Vite** — build tool rápido para desarrollo.

### Lenguaje
- **TypeScript** — tipado fuerte para evitar errores.

### Routing
- **Vue Router** — manejo de rutas en la aplicación.

### Estado global
- **Pinia** — manejar estado global (usuario, robots, amigos).

### UI Framework
- **Tailwind CSS** — diseño rápido y consistente.

### Componentes UI
- **Headless UI** — componentes accesibles.

### Iconos
- **Heroicons**

### HTTP Client
- **Axios** — comunicación con el backend.

### Gestión de datos remotos
- **Vue Query** — cache de requests y sincronización.

### 3D / visualización
- **Three.js** — visualización de robots en 3D.

### Wrapper para Vue
- **TroisJS** — integración de Three.js con Vue.

### Física
- **Rapier** — motor de física para simulaciones simples.

### Testing
- **Vitest**
- **Playwright**

---

## Backend

### Runtime
- **Node.js**

### Framework HTTP
- **Fastify** — elegido por:
  - alto rendimiento
  - tipado con TypeScript
  - plugins simples

### ORM
- **Prisma** — función:
  - mapear base de datos a TypeScript
  - migraciones

### Base de datos
- **PostgreSQL** — elegido por:
  - robustez
  - buen soporte JSON
  - ecosistema moderno

### Cache
- **Redis** — función:
  - cache de combates
  - rate limiting

### Autenticación
- **NextAuth / Auth.js** — función:
  - login social
  - sesiones

### Proveedor OAuth
- **Google**

### Tiempo real
- **Socket.IO** — función:
  - combates PvP en vivo
  - notificaciones de combate

---

# 3. Arquitectura del frontend

Estructura de carpetas:

```
src/
├── components/       # componentes reutilizables
├── features/
│   ├── robot-builder/
│   ├── combat/
│   ├── friends/
│   └── story-mode/
├── pages/
│   ├── login
│   ├── dashboard
│   ├── builder
│   ├── arena
│   └── profile
├── stores/           # pinia stores
├── services/         # clientes API
├── types/            # tipos TypeScript
└── composables/      # lógica reutilizable
```

---

# 4. Arquitectura del backend

Estructura:

```
src/
└── modules/
    ├── auth/
    │   ├── login
    │   └── sesiones
    ├── users/
    │   ├── perfil
    │   └── estadísticas
    ├── robots/
    │   ├── crear robot
    │   ├── editar robot
    │   └── eliminar robot
    ├── friends/
    │   ├── solicitudes
    │   └── amistades
    ├── combat/
    │   ├── lógica de combate
    │   └── historial
    └── story/
        └── modo historia
```

---

# 5. Autenticación

Sistema OAuth con Google.

## Flujo

1. Usuario presiona login con Google
2. Redirección a OAuth
3. Google devuelve token
4. Backend crea o busca usuario
5. Se genera sesión

## Datos almacenados

- email
- nombre
- avatar
- id de proveedor

---

# 6. Sistema de robots

Restricción: máximo 3 robots por usuario.

Cada robot tendrá:

- nombre
- peso
- motor
- arma
- ruedas
- armadura
- stats calculadas

## Ejemplo de stats

- peso
- potencia
- velocidad
- resistencia
- daño

---

# 7. Modo historia

Combates PvE contra robots del sistema.

## Estructura

- **Liga 1**: 3 enemigos
- **Liga 2**: 3 enemigos
- **Liga final**: campeón

## Progresión

Victoria → desbloquea siguiente rival.

Los robots enemigos estarán almacenados en la base.

---

# 8. Combate PvP entre amigos

## Sistema

1. Enviar solicitud de amistad
2. Aceptar solicitud
3. Poder desafiar a combate

## Flujo

```
Jugador A desafía
↓
Jugador B acepta
↓
Servidor inicia combate
```

## Resultados

- ganador
- perdedor
- historial actualizado

---

# 9. Tracking de estadísticas

Cada usuario tendrá:

- victorias
- derrotas
- victorias contra amigos
- derrotas contra amigos

También historial:

- combates
- robots usados
- fecha

---

# 10. Esquema de base de datos

## Tabla users

- id
- email
- name
- avatar
- created_at

---

## Tabla robots

- id
- user_id
- name
- weapon
- motor
- armor
- wheels
- weight
- power
- speed
- durability
- created_at

Constraint: máx. 3 robots por usuario (validado en backend).

---

## Tabla friendships

- id
- user_id
- friend_id
- status (`pending` / `accepted` / `blocked`)

---

## Tabla combats

- id
- player1_id
- player2_id
- winner_id
- mode (`pvp` / `story`)
- created_at

---

## Tabla combat_robots

- id
- combat_id
- robot_id
- player_id

---

## Tabla story_progress

- id
- user_id
- enemy_id
- status (`locked` / `unlocked` / `completed`)

---

# 11. Lógica básica de combate

## Stats

- attack
- defense
- speed

## Algoritmo

1. Comparar speed
2. Robot más rápido ataca primero
3. Daño = ataque - defensa
4. Repetir turnos
5. Ganador cuando vida llega a 0

---

# 12. Deploy

| Componente    | Plataforma       |
|---------------|------------------|
| Frontend      | Vercel           |
| Backend       | Render / Fly.io  |
| Base de datos | PostgreSQL cloud |
| Cache         | Redis cloud      |

---

# 13. Docker

Contenedores:

- frontend
- backend
- postgres
- redis

---

# 14. Features que elevan el proyecto

Para que el proyecto destaque:

- robots en 3D
- animaciones de combate
- historial de combates
- ranking entre amigos
- UI pulida

---

# 15. Posibles mejoras futuras

- torneos
- ranking global
- ligas
- IA para robots enemigos
- simulación física más realista

---

# 16. Modelo de datos en Prisma

A continuación se presenta un esquema inicial para el ORM usando **Prisma** con **PostgreSQL**.

Archivo: `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String        @id @default(uuid())
  email         String        @unique
  name          String
  avatar        String?
  createdAt     DateTime      @default(now())

  robots        Robot[]
  friendships   Friendship[]  @relation("UserFriendships")
  friends       Friendship[]  @relation("FriendFriendships")

  combatsAsP1   Combat[]      @relation("Player1")
  combatsAsP2   Combat[]      @relation("Player2")

  storyProgress StoryProgress[]
}

model Robot {
  id         String   @id @default(uuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id])

  name       String
  weapon     String
  motor      String
  armor      String
  wheels     String

  weight     Int
  power      Int
  speed      Int
  durability Int

  createdAt  DateTime @default(now())
}

model Friendship {
  id        String   @id @default(uuid())

  userId    String
  friendId  String

  user      User @relation("UserFriendships", fields: [userId], references: [id])
  friend    User @relation("FriendFriendships", fields: [friendId], references: [id])

  status    FriendshipStatus
  createdAt DateTime @default(now())
}

model Combat {
  id        String   @id @default(uuid())

  player1Id String?
  player2Id String?

  player1   User? @relation("Player1", fields: [player1Id], references: [id])
  player2   User? @relation("Player2", fields: [player2Id], references: [id])

  winnerId  String?

  mode      CombatMode
  createdAt DateTime @default(now())

  robots    CombatRobot[]
}

model CombatRobot {
  id       String @id @default(uuid())

  combatId String
  robotId  String
  playerId String?

  combat   Combat @relation(fields: [combatId], references: [id])
}

model StoryProgress {
  id       String   @id @default(uuid())
  userId   String
  enemyId  Int
  status   StoryStatus

  user     User     @relation(fields: [userId], references: [id])
}

enum FriendshipStatus {
  pending
  accepted
  blocked
}

enum CombatMode {
  pvp
  story
}

enum StoryStatus {
  locked
  unlocked
  completed
}
```

---

# 17. Arquitectura del sistema de combate

El sistema de combate será determinístico y basado en turnos, lo que permite:

- reproducibilidad
- simplicidad de debugging
- posibilidad de replays

## Modelo de stats del robot

Cada robot tendrá:

- attack
- defense
- speed
- durability
- energy

Derivadas de los componentes elegidos:

| Componente | Impacto   |
|------------|-----------|
| arma       | attack    |
| motor      | speed     |
| armadura   | defense   |
| peso       | energy    |
| ruedas     | movilidad |

## Flujo de combate

```
Inicio combate
↓
Cargar stats robots
↓
Calcular iniciativa (speed)
↓
Turnos alternados
↓
Aplicar daño
↓
Verificar destrucción
↓
Registrar ganador
```

## Algoritmo simplificado

```
turn = robot_mas_rapido

while robot1.hp > 0 and robot2.hp > 0:
    damage = attacker.attack - defender.defense
    if damage < 1:
        damage = 1
    defender.hp -= damage
    cambiar_turno()

winner = robot_con_hp
```

## Fórmula de daño

```
damage = (attack * random(0.8 - 1.2)) - defense
```

Esto introduce variabilidad en los combates.

## Estado de combate

El backend mantiene un `combat_state` con:

- turn
- robot1_hp
- robot2_hp
- last_action

Este estado puede ser transmitido mediante WebSocket para combates PvP.

---

# 18. Robot Builder (constructor visual)

El robot builder es una de las piezas clave del proyecto. Debe permitir crear robots visualmente.

## Componentes configurables

Usuario puede elegir:

- chasis
- arma
- motor
- armadura
- ruedas

Cada componente tiene stats.

### Ejemplo

**Arma:**
- sierra
- martillo
- cuchilla

**Motor:**
- ligero
- estándar
- industrial

**Armadura:**
- aluminio
- acero
- titanio

## Sistema de peso

Cada componente tiene peso.

```
peso_total = suma_componentes
```

Restricción: `peso_total <= limite_categoria`

### Ejemplo

- Categoría: lightweight
- Límite: 60 kg

## Cálculo de estadísticas

```
attack     = arma.damage
speed      = motor.speed - peso_total
defense    = armadura.defense
durability = chasis.hp
```

## Visualización del robot

El robot se construirá usando Three.js.

Modelo simple:

- base
- ruedas
- arma

Cada componente puede ser modelo 3D o geometría básica.

## Interacción del builder

El usuario puede:

- rotar robot
- zoom
- cambiar componentes
- ver stats en tiempo real

---

# 19. Sistema de amigos

## Flujo

```
buscar usuario
↓
enviar solicitud
↓
usuario acepta
↓
se crea amistad
```

## Estados

- pending
- accepted
- blocked

---

# 20. Desafíos entre amigos

## Flujo PvP

```
Jugador A desafía
↓
Jugador B acepta
↓
Servidor crea combate
↓
Ambos eligen robot
↓
Se inicia combate
```

---

# 21. Historial de combates

Se guardará:

- robot usado
- resultado
- oponente
- fecha
- modo

Esto permite:

- estadísticas
- ranking entre amigos

---

# 22. Sistema de estadísticas

Por usuario:

- total_victorias
- total_derrotas
- victorias_amigos
- derrotas_amigos
- victorias_story

También se pueden calcular dinámicamente mediante queries.

---

# 23. Sistema de enemigos del modo historia

Robots predefinidos:

- enemy_1
- enemy_2
- enemy_3
- boss

Cada enemigo tendrá:

- nombre
- stats
- nivel

### Ejemplo

**Destructor MK1:**

- attack: 12
- defense: 8
- speed: 6
- durability: 40

---

# 24. Roadmap de desarrollo

## Fase 1 — Infraestructura base

- repo
- docker
- base de datos
- autenticación

## Fase 2 — Core gameplay

- robot builder
- sistema de robots
- stats

## Fase 3 — Combate

- motor de combate
- modo historia

## Fase 4 — Multiplayer

- amigos
- PvP
- historial

## Fase 5 — Mejoras visuales

- robots 3D
- animaciones
- UI polish

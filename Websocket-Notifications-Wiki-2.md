<html><head></head><body><h1>📘 Wiki Técnica: Resumen Centralizado y WebSockets para el Dashboard</h1>
<hr>
<h2>🎯 Objetivo</h2>
<p>Implementar un sistema eficiente de resumen para un <strong>Dashboard</strong> que centraliza datos desde múltiples bases de datos (MongoDB, PostgreSQL, Redis), permitiendo una actualización en tiempo real mediante WebSockets y manteniendo la eficiencia del servidor.</p>
<hr>
<h2>📊 ¿Qué es el Resumen Centralizado?</h2>
<p>El resumen del Dashboard es un consolidado de:</p>
<ul>
<li>
<p>Cantidad total de usuarios.</p>
</li>
<li>
<p>Total de puntuaciones.</p>
</li>
<li>
<p>Últimos registros de actividad.</p>
</li>
<li>
<p>Información adicional como logs o sesiones.</p>
</li>
</ul>
<p>Se puede implementar de distintas maneras, cada una con ventajas y desventajas.</p>
<hr>
<h2>🔧 Opción 1: API Agregadora que llama a otras APIs</h2>
<p>Una sola API (<code inline="">/api/dashboard/summary</code>) que realiza varias consultas (internas o externas) para obtener los datos de cada módulo.</p>
<h3>✅ Ventajas</h3>
<ul>
<li>
<p>Fácil de mantener.</p>
</li>
<li>
<p>Permite agregar o quitar módulos sin afectar el frontend.</p>
</li>
</ul>
<h3>⚠️ Desventajas</h3>
<ul>
<li>
<p>Puede ser más lenta al esperar varias respuestas.</p>
</li>
<li>
<p>Difícil de escalar si crece mucho el número de servicios consultados.</p>
</li>
</ul>
<h3>🧪 Ejemplo de Endpoint Agregador</h3>
<pre><code class="language-ts">// /api/dashboard/summary
export async function GET() {
  const [users, scores, logs] = await Promise.all([
    fetch("/api/users/summary"),
    fetch("/api/scores/summary"),
    fetch("/api/logs/latest"),
  ]);

  return Response.json({
    users: await users.json(),
    scores: await scores.json(),
    logs: await logs.json(),
  });
}
</code></pre>
<hr>
<h2>📦 Opción 2: Consultas directas desde el backend</h2>
<p>La API de resumen hace consultas directas a las bases de datos mediante Mongoose o Prisma.</p>
<h3>✅ Ventajas</h3>
<ul>
<li>
<p>Rápido y directo.</p>
</li>
<li>
<p>Reduce llamadas HTTP internas.</p>
</li>
</ul>
<h3>⚠️ Desventajas</h3>
<ul>
<li>
<p>Acoplamiento fuerte entre módulos.</p>
</li>
<li>
<p>Si cambia un modelo, puede romper otras partes.</p>
</li>
</ul>
<h3>🧪 Ejemplo con Mongoose (MongoDB)</h3>
<pre><code class="language-ts">const totalScores = await ScoreModel.countDocuments();
const lastScores = await ScoreModel.find().sort({ createdAt: -1 }).limit(5);
</code></pre>
<h3>🧪 Ejemplo con Prisma (PostgreSQL)</h3>
<pre><code class="language-ts">const userCount = await prisma.user.count();
const latestUsers = await prisma.user.findMany({
  orderBy: { createdAt: "desc" },
  take: 5,
});
</code></pre>
<hr>
<h2>🧱 Opción 3: Redis como caché para el resumen</h2>
<p>Guarda el resumen en Redis y solo lo recalcula cada cierto tiempo o cuando hay cambios.</p>
<h3>✅ Ventajas</h3>
<ul>
<li>
<p>Extremadamente rápido.</p>
</li>
<li>
<p>Muy útil si los datos no cambian cada segundo.</p>
</li>
</ul>
<h3>⚠️ Desventajas</h3>
<ul>
<li>
<p>Necesitas invalidar la caché cuando haya cambios.</p>
</li>
<li>
<p>Requiere lógica extra de sincronización.</p>
</li>
</ul>
<hr>
<h2>🧬 Opción 4: Actualización Reactiva con WebSockets</h2>
<p>Cada vez que se crea o actualiza un recurso (usuario, puntuación, log), se emite un evento WebSocket para actualizar el resumen en tiempo real.</p>
<h3>✅ Ventajas</h3>
<ul>
<li>
<p>Muy eficiente en UX (no hay necesidad de recargar).</p>
</li>
<li>
<p>Ideal para aplicaciones con múltiples usuarios activos.</p>
</li>
</ul>
<h3>⚠️ Desventajas</h3>
<ul>
<li>
<p>Requiere más lógica (suscripciones, sockets).</p>
</li>
<li>
<p>Aumenta la complejidad del sistema.</p>
</li>
</ul>
<hr>
<h2>💡 Propuesta de Implementación: Modelo "Liga"</h2>
<p>Crear una colección o documento centralizado llamado <code inline="">LigaResumen</code>:</p>
<ul>
<li>
<p>Cada vez que un servicio actualiza usuarios o puntuaciones, también actualiza el resumen global o guarda un log.</p>
</li>
<li>
<p>Se puede almacenar en Redis y actualizar vía WebSocket.</p>
</li>
</ul>
<hr>
<h2>🔔 WebSockets para Notificaciones</h2>
<h3>🎯 Objetivo</h3>
<p>Establecer una comunicación <strong>real-time segura</strong> para enviar notificaciones desde el servidor al cliente cuando haya cambios importantes (por ejemplo, creación/actualización de un proyecto).</p>
<h3>🧱 Herramientas</h3>
<ul>
<li>
<p><code inline="">socket.io</code></p>
</li>
<li>
<p><code inline="">jsonwebtoken</code></p>
</li>
</ul>
<h3>📦 Instalación</h3>
<pre><code class="language-bash">pnpm add socket.io socket.io-client jsonwebtoken
</code></pre>
<h3>🔐 Verificar Token</h3>
<pre><code class="language-ts">// lib/utils.ts
import jwt from 'jsonwebtoken';

export function verifySocketToken(token: string): { userId: string; role: string } | null {
  try {
    return jwt.verify(token, process.env.JWT_SECRET!);
  } catch {
    return null;
  }
}
</code></pre>
<h3>🌐 Configurar el servidor Socket</h3>
<pre><code class="language-ts">// server/socket.ts
import { Server } from "socket.io";
import { verifySocketToken } from "@/lib/utils";

let io: Server | null = null;

export const setupSocket = (server: any) =&gt; {
  if (io) return io;
  io = new Server(server, {
    path: "/api/socket",
    cors: { origin: "*", methods: ["GET", "POST"] },
  });

  io.use((socket, next) =&gt; {
    const token = socket.handshake.auth.token;
    const user = verifySocketToken(token);
    if (user) {
      socket.data.user = user;
      next();
    } else {
      next(new Error("Authentication error"));
    }
  });

  io.on("connection", (socket) =&gt; {
    console.log("🟢 Conectado:", socket.data.user);

    socket.on("disconnect", () =&gt; {
      console.log("🔴 Desconectado:", socket.data.user);
    });
  });

  return io;
};
</code></pre>
<h3>📡 Inicializar en <code inline="">/pages/api/socket.ts</code></h3>
<pre><code class="language-ts">import { setupSocket } from "@/server/socket";

export default function handler(req: any, res: any) {
  if (!res.socket.server.io) {
    setupSocket(res.socket.server);
  }
  res.end();
}
</code></pre>
<h3>🧠 Emitir Evento desde Backend</h3>
<pre><code class="language-ts">io?.emit("project:created", {
  message: "Nuevo proyecto agregado",
  data: nuevoProyecto,
});
</code></pre>
<h3>💻 Cliente (Next.js + socket.io-client)</h3>
<pre><code class="language-ts">import { io } from "socket.io-client";

const socket = io("http://localhost:3000", {
  path: "/api/socket",
  auth: { token: "JWT_TOKEN_AQUI" }
});

socket.on("project:created", (data) =&gt; {
  console.log("📦 Proyecto creado:", data);
});
</code></pre>
<h3>✅ Ventajas</h3>

Ventaja | Descripción
-- | --
Tiempo real | Recibes notificaciones al instante
Mejor experiencia de usuario | No se necesita refrescar la página
Escalable | Puedes emitir eventos por usuario o canal


<hr>
<h2>🧩 Integración WebSockets + Dashboard</h2>
<p>Cuando se crea/modifica un recurso importante, emite un evento WebSocket que actualiza el frontend sin necesidad de recargar:</p>
<pre><code class="language-ts">// Ejemplo
io.emit("dashboard:update", {
  type: "project",
  action: "created",
  data: nuevoProyecto
});
</code></pre>
<p>El cliente escucha el evento:</p>
<pre><code class="language-ts">socket.on("dashboard:update", (data) =&gt; {
  actualizarResumen(data);
});
</code></pre>
<hr>
<h2>📈 Próximos Pasos: Visualización de Datos</h2>
<p>Puedes agregar gráficos para enriquecer la experiencia del Dashboard usando:</p>
<ul>
<li>
<p><a href="https://recharts.org/en-US"><code inline="">Recharts</code></a></p>
</li>
<li>
<p><a href="https://www.chartjs.org/"><code inline="">Chart.js</code></a></p>
</li>
<li>
<p><a href="https://formidable.com/open-source/victory/"><code inline="">Victory</code></a></p>
</li>
</ul>
<p>Ejemplo con Recharts:</p>
<pre><code class="language-tsx">&lt;ResponsiveContainer width="100%" height={300}&gt;
  &lt;LineChart data={datosResumen}&gt;
    &lt;XAxis dataKey="fecha" /&gt;
    &lt;YAxis /&gt;
    &lt;Tooltip /&gt;
    &lt;Line type="monotone" dataKey="usuarios" stroke="#8884d8" /&gt;
    &lt;Line type="monotone" dataKey="puntuaciones" stroke="#82ca9d" /&gt;
  &lt;/LineChart&gt;
&lt;/ResponsiveContainer&gt;
</code></pre>
<hr>
<p>¿Te gustaría que esta wiki se transforme en una guía pública o artículo técnico?</p></body></html># 📘 Wiki Técnica: Resumen Centralizado y WebSockets para el Dashboard

---

## 🎯 Objetivo

Implementar un sistema eficiente de resumen para un **Dashboard** que centraliza datos desde múltiples bases de datos (MongoDB, PostgreSQL, Redis), permitiendo una actualización en tiempo real mediante WebSockets y manteniendo la eficiencia del servidor.

---

## 📊 ¿Qué es el Resumen Centralizado?

El resumen del Dashboard es un consolidado de:

* Cantidad total de usuarios.
* Total de puntuaciones.
* Últimos registros de actividad.
* Información adicional como logs o sesiones.

Se puede implementar de distintas maneras, cada una con ventajas y desventajas.

---

## 🔧 Opción 1: API Agregadora que llama a otras APIs

Una sola API (`/api/dashboard/summary`) que realiza varias consultas (internas o externas) para obtener los datos de cada módulo.

### ✅ Ventajas

* Fácil de mantener.
* Permite agregar o quitar módulos sin afectar el frontend.

### ⚠️ Desventajas

* Puede ser más lenta al esperar varias respuestas.
* Difícil de escalar si crece mucho el número de servicios consultados.

### 🧪 Ejemplo de Endpoint Agregador

```ts
// /api/dashboard/summary
export async function GET() {
  const [users, scores, logs] = await Promise.all([
    fetch("/api/users/summary"),
    fetch("/api/scores/summary"),
    fetch("/api/logs/latest"),
  ]);

  return Response.json({
    users: await users.json(),
    scores: await scores.json(),
    logs: await logs.json(),
  });
}
```

---

## 📦 Opción 2: Consultas directas desde el backend

La API de resumen hace consultas directas a las bases de datos mediante Mongoose o Prisma.

### ✅ Ventajas

* Rápido y directo.
* Reduce llamadas HTTP internas.

### ⚠️ Desventajas

* Acoplamiento fuerte entre módulos.
* Si cambia un modelo, puede romper otras partes.

### 🧪 Ejemplo con Mongoose (MongoDB)

```ts
const totalScores = await ScoreModel.countDocuments();
const lastScores = await ScoreModel.find().sort({ createdAt: -1 }).limit(5);
```

### 🧪 Ejemplo con Prisma (PostgreSQL)

```ts
const userCount = await prisma.user.count();
const latestUsers = await prisma.user.findMany({
  orderBy: { createdAt: "desc" },
  take: 5,
});
```

---

## 🧱 Opción 3: Redis como caché para el resumen

Guarda el resumen en Redis y solo lo recalcula cada cierto tiempo o cuando hay cambios.

### ✅ Ventajas

* Extremadamente rápido.
* Muy útil si los datos no cambian cada segundo.

### ⚠️ Desventajas

* Necesitas invalidar la caché cuando haya cambios.
* Requiere lógica extra de sincronización.

---

## 🧬 Opción 4: Actualización Reactiva con WebSockets

Cada vez que se crea o actualiza un recurso (usuario, puntuación, log), se emite un evento WebSocket para actualizar el resumen en tiempo real.

### ✅ Ventajas

* Muy eficiente en UX (no hay necesidad de recargar).
* Ideal para aplicaciones con múltiples usuarios activos.

### ⚠️ Desventajas

* Requiere más lógica (suscripciones, sockets).
* Aumenta la complejidad del sistema.

---

## 💡 Propuesta de Implementación: Modelo "Liga"

Crear una colección o documento centralizado llamado `LigaResumen`:

* Cada vez que un servicio actualiza usuarios o puntuaciones, también actualiza el resumen global o guarda un log.
* Se puede almacenar en Redis y actualizar vía WebSocket.

---

## 🔔 WebSockets para Notificaciones

### 🎯 Objetivo

Establecer una comunicación **real-time segura** para enviar notificaciones desde el servidor al cliente cuando haya cambios importantes (por ejemplo, creación/actualización de un proyecto).

### 🧱 Herramientas

* `socket.io`
* `jsonwebtoken`

### 📦 Instalación

```bash
pnpm add socket.io socket.io-client jsonwebtoken
```

### 🔐 Verificar Token

```ts
// lib/utils.ts
import jwt from 'jsonwebtoken';

export function verifySocketToken(token: string): { userId: string; role: string } | null {
  try {
    return jwt.verify(token, process.env.JWT_SECRET!);
  } catch {
    return null;
  }
}
```

### 🌐 Configurar el servidor Socket

```ts
// server/socket.ts
import { Server } from "socket.io";
import { verifySocketToken } from "@/lib/utils";

let io: Server | null = null;

export const setupSocket = (server: any) => {
  if (io) return io;
  io = new Server(server, {
    path: "/api/socket",
    cors: { origin: "*", methods: ["GET", "POST"] },
  });

  io.use((socket, next) => {
    const token = socket.handshake.auth.token;
    const user = verifySocketToken(token);
    if (user) {
      socket.data.user = user;
      next();
    } else {
      next(new Error("Authentication error"));
    }
  });

  io.on("connection", (socket) => {
    console.log("🟢 Conectado:", socket.data.user);

    socket.on("disconnect", () => {
      console.log("🔴 Desconectado:", socket.data.user);
    });
  });

  return io;
};
```

### 📡 Inicializar en `/pages/api/socket.ts`

```ts
import { setupSocket } from "@/server/socket";

export default function handler(req: any, res: any) {
  if (!res.socket.server.io) {
    setupSocket(res.socket.server);
  }
  res.end();
}
```

### 🧠 Emitir Evento desde Backend

```ts
io?.emit("project:created", {
  message: "Nuevo proyecto agregado",
  data: nuevoProyecto,
});
```

### 💻 Cliente (Next.js + socket.io-client)

```ts
import { io } from "socket.io-client";

const socket = io("http://localhost:3000", {
  path: "/api/socket",
  auth: { token: "JWT_TOKEN_AQUI" }
});

socket.on("project:created", (data) => {
  console.log("📦 Proyecto creado:", data);
});
```

### ✅ Ventajas

| Ventaja                      | Descripción                               |
| ---------------------------- | ----------------------------------------- |
| Tiempo real                  | Recibes notificaciones al instante        |
| Mejor experiencia de usuario | No se necesita refrescar la página        |
| Escalable                    | Puedes emitir eventos por usuario o canal |

### ⚠️ Desventajas

| Desventaja                        | Mitigación                                         |
| --------------------------------- | -------------------------------------------------- |
| Mayor complejidad                 | Estructuras limpias y modulares                    |
| Requiere control de autenticación | Usa JWT para conexión segura                       |
| Infraestructura más robusta       | Usa servicios como Socket.io Cloud si es necesario |

---

## 🧩 Integración WebSockets + Dashboard

Cuando se crea/modifica un recurso importante, emite un evento WebSocket que actualiza el frontend sin necesidad de recargar:

```ts
// Ejemplo
io.emit("dashboard:update", {
  type: "project",
  action: "created",
  data: nuevoProyecto
});
```

El cliente escucha el evento:

```ts
socket.on("dashboard:update", (data) => {
  actualizarResumen(data);
});
```

---

## 📈 Próximos Pasos: Visualización de Datos

Puedes agregar gráficos para enriquecer la experiencia del Dashboard usando:

* [`[Recharts](https://recharts.org/en-US)`](https://recharts.org/en-US)
* [`[Chart.js](https://www.chartjs.org/)`](https://www.chartjs.org/)
* [`[Victory](https://formidable.com/open-source/victory/)`](https://formidable.com/open-source/victory/)

Ejemplo con Recharts:

```tsx
<ResponsiveContainer width="100%" height={300}>
  <LineChart data={datosResumen}>
    <XAxis dataKey="fecha" />
    <YAxis />
    <Tooltip />
    <Line type="monotone" dataKey="usuarios" stroke="#8884d8" />
    <Line type="monotone" dataKey="puntuaciones" stroke="#82ca9d" />
  </LineChart>
</ResponsiveContainer>
```

---

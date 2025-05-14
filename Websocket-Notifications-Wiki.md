<html><head></head><body><h1>📃 Wiki: Implementación de Notificaciones con WebSockets</h1>
<p>Esta wiki documenta el proceso para implementar <strong>notificaciones en tiempo real</strong> usando <strong>WebSockets</strong> en una aplicación con <strong>NestJS</strong> (backend) y <strong>Next.js</strong> (frontend).</p>
<hr>
<h2>🧠 ¿Qué es WebSocket?</h2>
<p>WebSocket es un protocolo que permite una conexión persistente y bidireccional entre cliente y servidor. A diferencia del modelo tradicional HTTP request/response, permite al servidor enviar datos al cliente en cualquier momento.</p>
<hr>
<h2>✅ Casos de uso comunes</h2>
<ul>
<li>
<p>Notificaciones en tiempo real</p>
</li>
<li>
<p>Actualización de dashboards</p>
</li>
<li>
<p>Chat en vivo</p>
</li>
<li>
<p>Indicadores de actividad del usuario (online/offline)</p>
</li>
</ul>
<hr>
<h2>🛠️ Tecnologías utilizadas</h2>
<ul>
<li>
<p><strong>NestJS</strong>: Backend para gestionar la emisión de eventos WebSocket</p>
</li>
<li>
<p><strong>Socket.IO</strong>: Biblioteca para implementar WebSockets de manera simple y eficiente</p>
</li>
<li>
<p><strong>Next.js</strong>: Cliente React que recibe notificaciones</p>
</li>
</ul>
<hr>
<h2>🔄 Paso a paso para implementar WebSockets</h2>
<h3>👉 Backend (NestJS)</h3>
<h4>1. Instalar dependencias</h4>
<pre><code class="language-bash">pnpm add @nestjs/websockets @nestjs/platform-socket.io socket.io
</code></pre>
<h4>2. Crear gateway para notificaciones</h4>
<pre><code class="language-ts">// notifications.gateway.ts
import {
  WebSocketGateway,
  WebSocketServer,
  OnGatewayConnection,
  OnGatewayDisconnect,
} from '@nestjs/websockets';
import { Server, Socket } from 'socket.io';

@WebSocketGateway({
  cors: {
    origin: '*',
  },
})
export class NotificationsGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer() server: Server;

  handleConnection(client: Socket) {
    console.log(`Client connected: ${client.id}`);
  }

  handleDisconnect(client: Socket) {
    console.log(`Client disconnected: ${client.id}`);
  }

  sendNotification(message: string) {
    this.server.emit('notification', { message });
  }
}
</code></pre>
<h4>3. Usar el gateway en tu servicio</h4>
<pre><code class="language-ts">// projects.service.ts
constructor(private readonly gateway: NotificationsGateway) {}

async createProject(data) {
  const project = await this.projectModel.create(data);
  this.gateway.sendNotification('Nuevo proyecto creado');
  return project;
}
</code></pre>
<hr>
<h3>👉 Frontend (Next.js)</h3>
<h4>1. Instalar cliente Socket.IO</h4>
<pre><code class="language-bash">pnpm add socket.io-client
</code></pre>
<h4>2. Crear hook personalizado</h4>
<pre><code class="language-ts">// hooks/useSocket.ts
import { useEffect, useState } from 'react';
import { io, Socket } from 'socket.io-client';

let socket: Socket;

export const useSocket = () =&gt; {
  const [notifications, setNotifications] = useState&lt;string[]&gt;([]);

  useEffect(() =&gt; {
    socket = io(process.env.NEXT_PUBLIC_SOCKET_URL!);

    socket.on('notification', (data) =&gt; {
      setNotifications((prev) =&gt; [...prev, data.message]);
    });

    return () =&gt; {
      socket.disconnect();
    };
  }, []);

  return { notifications };
};
</code></pre>
<h4>3. Usar hook en un componente</h4>
<pre><code class="language-tsx">const { notifications } = useSocket();

return (
  &lt;ul&gt;
    {notifications.map((msg, idx) =&gt; (
      &lt;li key={idx}&gt;{msg}&lt;/li&gt;
    ))}
  &lt;/ul&gt;
);
</code></pre>
<hr>
<h2>🌐 Seguridad y rendimiento</h2>
<ul>
<li>
<p>Autenticación en la conexión (por ejemplo, usando JWT)</p>
</li>
<li>
<p>Validación de permisos por canal/sala</p>
</li>
<li>
<p>Uso de <code inline="">rooms</code> para segmentar eventos por usuario o grupo</p>
</li>
<li>
<p>Sincronización entre múltiples servidores con Redis (<code inline="">socket.io-redis</code>)</p>
</li>
</ul>
<hr>
<h2>🔹 Ventajas de usar WebSockets</h2>

Ventajas
--
Baja latencia
Conexión persistente y bidireccional
Reducción de solicitudes HTTP
Experiencia de usuario más fluida


<hr>
<h2>🎁 Bonus: Ideas de mejora</h2>
<ul>
<li>
<p>Usar <code inline="">zustand</code> o <code inline="">redux</code> para mantener las notificaciones sincronizadas</p>
</li>
<li>
<p>Agregar reconexión automática y control de errores en el cliente</p>
</li>
<li>
<p>Implementar WebSocket + HTTP fallback para navegadores antiguos</p>
</li>
</ul>
<hr>
<h2>🔗 Integración con tu sistema de logs o "liga"</h2>
<p>Puedes enviar notificaciones en tiempo real desde cada microservicio a un gateway o agregador que centralice los logs y actualice el dashboard usando WebSockets.</p>
<hr>
<p>📄 Fin del documento.</p></body></html>
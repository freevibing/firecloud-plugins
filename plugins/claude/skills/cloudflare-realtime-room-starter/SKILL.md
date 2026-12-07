---
name: "cloudflare-realtime-room-starter"
description: "Starter shape for Durable Object realtime rooms, chat, presence, and lobbies."
---

# Starter: Durable Object Realtime Room

Use this starter shape for chat rooms, lobbies, collaborative sessions, presence, cursors, and simple multiplayer rooms.

## Triggers

- realtime room
- chat app
- presence
- collaborative cursors
- lobby
- WebSocket broadcast
- shared room state

## Platform primitives

```txt
Worker route
Durable Object namespace binding: ROOMS
Room Durable Object
WebSocket hibernation-compatible socket handling
DO storage for durable room history; socket attachments for transient presence
```

## Manifest

For Firecloud preview/publish, declare both the Durable Object binding and the
WebSocket route mapping. Include `/ws/*` in `run_worker_first` so published
Workers for Platforms traffic reaches the Worker instead of SPA fallback.

```json
{
  "assets": {
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api/*", "/ws/*"]
  },
  "websocket_routes": [
    {
      "pattern": "/ws/rooms/:roomId",
      "binding": "ROOMS",
      "objectId": ":roomId"
    }
  ],
  "bindings": [
    { "type": "durable_object_namespace", "name": "ROOMS", "className": "Room" }
  ]
}
```

## File layout

```txt
/app/src/server.ts
/app/src/objects/Room.ts
/app/src/shared/realtime-protocol.ts
/app/src/client.tsx
/app/firecloud.json
```

## Browser client requirements

Client code must use `wss://` unconditionally for WebSocket URLs. This platform
serves previews and published apps over HTTPS only, including local preview
routing, so do not generate `ws://`, `ws:`, or `location.protocol` switching
between `ws` and `wss`.

Do not use native blocking browser dialogs (`prompt`, `alert`, `confirm`, or
`beforeunload`) for join/setup/name/error flows. Build in-app forms and status UI
instead, backed by Cloudflare-native session or storage primitives when state
must persist.

## Protocol shape

```ts
type ClientMessage =
  | { type: "join"; clientId: string; name: string }
  | { type: "updateProfile"; clientId: string; name: string }
  | { type: "chat"; clientId: string; text: string };

type ServerMessage =
  | { type: "snapshot"; users: UserPresence[]; messages: ChatMessage[] }
  | { type: "presence"; users: UserPresence[]; onlineCount: number }
  | { type: "chat"; message: ChatMessage };
```

Protocol rules:

- Send an initial `snapshot` immediately after accepting a socket. Do not make the client wait for a snapshot before sending `join` if the server waits for `join` before sending the snapshot.
- Include a stable `clientId` in `join`/profile/update messages. Generate it in the browser once (for example `crypto.randomUUID()` stored in localStorage only as a reconnect identity, not as critical app data) so refreshes upsert the same logical user instead of leaking new guests.
- Use explicit message names. If the client sends `paint`, the server must handle `paint`; if the client waits for `painted`, the server must send `painted`. Keep these unions in one shared protocol file and import them on both sides.

## Worker responsibility

The Worker entrypoint must re-export every Durable Object class named by the
manifest. If `Room` lives in `/app/src/objects/Room.ts`, `/app/src/server.ts`
must include either `export { Room };` after importing it or
`export { Room } from "./objects/Room";`. Importing the class without exporting
it is not enough: the Firecloud preview wrapper reads `userModule["Room"]`.

For a public room, `/app/src/server.ts` can be:

```ts
export { Room } from "./objects/Room";

export interface Env {
  ROOMS: DurableObjectNamespace;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const roomId = new URL(request.url).pathname.match(
      /^\/ws\/rooms\/([^/]+)$/,
    )?.[1];
    if (!roomId) return new Response("Not found", { status: 404 });
    return env.ROOMS.getByName(roomId).fetch(request);
  },
};
```

For private rooms, authenticate and authorize room access before forwarding.
Generated-App stubs support `fetch()`, not arbitrary class methods: keep the
namespace type plain, without a `Room` type argument.

## Room responsibility

```txt
accept WebSockets
send snapshot immediately on connect
attach/recover socket metadata
upsert users by stable clientId on join/updateProfile/reconnect
maintain presence
broadcast joins/leaves/messages
persist critical state or keep it reconstructable
clean up on close/error
```

## Correct Durable Object class and upgrade pattern

For generated apps, prefer the current Cloudflare base-class style. Import
`DurableObject` from `cloudflare:workers`, extend `DurableObject<Env>`, and use
`this.ctx` / `this.env`. Avoid `export class Room { constructor(state, env) {} }`
in generated code even though legacy examples may still work; it is easier for
agents to get hibernation, storage, and typing wrong with the legacy shape.

Prefer the hibernation-compatible WebSocket API for chat/presence rooms:

```ts
import { DurableObject } from "cloudflare:workers";
import type { Env } from "../server";

type SocketAttachment = { clientId: string; name: string; joinedAt: number };
type UserPresence = SocketAttachment;
type ChatMessage = {
  id: string;
  userId: string;
  name: string;
  text: string;
  createdAt: number;
};

type ClientMessage =
  | { type: "join"; clientId: string; name: string }
  | { type: "updateProfile"; clientId: string; name: string }
  | { type: "chat"; clientId: string; text: string };

export class Room extends DurableObject<Env> {
  private sockets = new Map<WebSocket, SocketAttachment>();
  private messages: ChatMessage[] = [];

  constructor(ctx: DurableObjectState, env: Env) {
    super(ctx, env);
    this.ctx.blockConcurrencyWhile(async () => {
      this.messages =
        (await this.ctx.storage.get<ChatMessage[]>("messages")) ?? [];
    });
    for (const ws of this.ctx.getWebSockets()) {
      const attachment = ws.deserializeAttachment() as SocketAttachment | null;
      if (attachment) this.sockets.set(ws, attachment);
    }
  }

  async fetch(request: Request): Promise<Response> {
    if (request.headers.get("Upgrade")?.toLowerCase() !== "websocket") {
      return new Response("Expected WebSocket", { status: 426 });
    }

    const pair = new WebSocketPair();
    const [client, server] = Object.values(pair) as [WebSocket, WebSocket];
    const attachment: SocketAttachment = {
      clientId: crypto.randomUUID(),
      name: "Guest",
      joinedAt: Date.now(),
    };

    server.serializeAttachment(attachment);
    this.sockets.set(server, attachment);
    this.ctx.acceptWebSocket(server);
    server.send(JSON.stringify(this.snapshot()));
    this.broadcastPresence();

    return new Response(null, { status: 101, webSocket: client });
  }

  async webSocketMessage(ws: WebSocket, message: string | ArrayBuffer) {
    const text =
      typeof message === "string" ? message : new TextDecoder().decode(message);
    let msg: ClientMessage;
    try {
      msg = JSON.parse(text) as ClientMessage;
    } catch {
      return;
    }

    if (!msg || typeof msg !== "object") return;
    if (msg.type === "join" || msg.type === "updateProfile") {
      const existing = this.sockets.get(ws);
      const attachment: SocketAttachment = {
        clientId:
          cleanClientId(msg.clientId) ||
          existing?.clientId ||
          crypto.randomUUID(),
        name: cleanName(msg.name),
        joinedAt: existing?.joinedAt ?? Date.now(),
      };
      // Dedupe logical users across reconnects: keep this socket current and remove stale sockets with the same clientId.
      for (const [otherWs, other] of this.sockets) {
        if (otherWs !== ws && other.clientId === attachment.clientId)
          this.sockets.delete(otherWs);
      }
      this.sockets.set(ws, attachment);
      ws.serializeAttachment(attachment);
      ws.send(JSON.stringify(this.snapshot()));
      this.broadcastPresence();
      return;
    }

    if (msg.type === "chat") {
      const sender = this.sockets.get(ws);
      const text = String(msg.text || "")
        .trim()
        .slice(0, 500);
      if (!text) return;
      const message: ChatMessage = {
        id: crypto.randomUUID(),
        userId: sender?.clientId ?? msg.clientId,
        name: sender?.name ?? "Guest",
        text,
        createdAt: Date.now(),
      };
      // Keep the latest 100 messages. Change the retention policy for the product.
      this.messages = [...this.messages, message].slice(-100);
      await this.ctx.storage.put("messages", this.messages);
      this.broadcast(JSON.stringify({ type: "chat", message }));
    }
  }

  async webSocketClose(ws: WebSocket) {
    this.sockets.delete(ws);
    this.broadcastPresence();
  }

  async webSocketError(ws: WebSocket) {
    this.sockets.delete(ws);
    this.broadcastPresence();
  }

  private snapshot() {
    const users = this.currentUsers();
    return {
      type: "snapshot",
      users,
      messages: this.messages,
      onlineCount: users.length,
    };
  }

  private broadcastPresence() {
    const users = this.currentUsers();
    this.broadcast(
      JSON.stringify({ type: "presence", users, onlineCount: users.length }),
    );
  }

  private currentUsers(): UserPresence[] {
    const byClientId = new Map<string, UserPresence>();
    for (const user of this.sockets.values())
      byClientId.set(user.clientId, user);
    return Array.from(byClientId.values()).sort(
      (a, b) => a.joinedAt - b.joinedAt,
    );
  }

  private broadcast(text: string) {
    for (const ws of this.sockets.keys()) {
      try {
        ws.send(text);
      } catch {
        this.sockets.delete(ws);
      }
    }
  }
}

function cleanName(value: string) {
  const name = String(value || "").trim();
  return name ? name.slice(0, 24) : "Guest";
}

function cleanClientId(value: string) {
  return String(value || "")
    .trim()
    .slice(0, 100);
}
```

The constructor's `blockConcurrencyWhile` keeps new events from reading an empty
cache before stored history loads. Each chat message is saved before broadcast;
reconnecting clients receive that history in their snapshot. Socket attachments
restore presence, not the authoritative history. Do not defer required writes to
an unscheduled alarm or rely on memory surviving hibernation. For other shared
records, adapt the stored data and mutation protocol, including edits/deletion.

If hibernation is deliberately not needed, the standard API is acceptable: call
`server.accept()`, attach `message`/`close` listeners to `server`, and still
return `client` in the `101` response. Never accept or return the wrong side.

## Do not

- keep all room sockets in Worker global memory
- use one global DO for all rooms
- skip the binding manifest
- omit `className` on a `durable_object_namespace` binding
- omit `websocket_routes` for previewed Durable Object WebSocket apps
- generate browser clients with `ws://`, `ws:`, or `ws`/`wss` protocol branching
- use native blocking browser dialogs for join/setup/name/error flows
- import a DO class in `/app/src/server.ts` without re-exporting it from that entrypoint
- write generated DO classes as plain `export class Room { ... }` instead of `extends DurableObject<Env>`
- mix `this.ctx.acceptWebSocket(server)` with `server.addEventListener("message", ...)`; hibernating sockets must use DO methods `webSocketMessage`, `webSocketClose`, and `webSocketError`
- call `accept()` on the client side of `WebSocketPair`
- return the server side of `WebSocketPair` in the `101` response
- accept both sides of a `WebSocketPair`
- mix protocol parsing into React components
- put all server/client/protocol code in one large file

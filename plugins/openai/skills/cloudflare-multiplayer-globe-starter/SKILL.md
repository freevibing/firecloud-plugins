---
name: "cloudflare-multiplayer-globe-starter"
description: "Starter shape for globe.gl multiplayer chat with a Room Durable Object."
---

# Starter: globe.gl Multiplayer Chat

Use this starter for a globe.gl app with multiple users, player markers, chat, presence, or synchronized locations.

## Correct default architecture

```txt
Browser globe.gl client
  ├─ renders globe, markers, chat UI
  └─ connects to /ws/rooms/:roomId

Worker /app/src/server.ts
  ├─ serves API routes
  ├─ routes WebSocket upgrades
  └─ forwards each room to env.ROOMS.getByName(roomId)

Room Durable Object /app/src/objects/Room.ts
  ├─ exports `class Room extends DurableObject<Env>`
  ├─ owns room membership
  ├─ owns player positions/colors/names
  ├─ broadcasts chat and movement
  ├─ uses WebSocket hibernation-compatible patterns
  └─ stores/reconstructs critical room state
```

## Required binding and routes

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

## Suggested files

```txt
/app/package.json
/app/public/index.html
/app/src/client.tsx
/app/src/components/GlobeView.tsx
/app/src/components/ChatPanel.tsx
/app/src/components/PlayerList.tsx
/app/src/objects/Room.ts
/app/src/server.ts
/app/src/shared/protocol.ts
/app/src/shared/geo.ts
/app/firecloud.json
```

## State model

Room DO owns authoritative state:

```ts
type Player = {
  id: string;
  name: string;
  color: string;
  lat: number;
  lng: number;
  joinedAt: number;
};

type ChatMessage = {
  id: string;
  playerId: string;
  name: string;
  text: string;
  createdAt: number;
};
```

Client may optimistically render local movement, but server/room broadcasts are authoritative.

## Message protocol

```ts
type ClientMessage =
  | { type: "join"; name: string; color?: string }
  | { type: "move"; lat: number; lng: number }
  | { type: "chat"; text: string };

type ServerMessage =
  | {
      type: "snapshot";
      selfId: string;
      players: Player[];
      messages: ChatMessage[];
    }
  | { type: "player_joined"; player: Player }
  | { type: "player_left"; playerId: string }
  | { type: "player_moved"; player: Player }
  | { type: "chat"; message: ChatMessage }
  | { type: "system"; text: string };
```

## Anti-pattern this starter prevents

Do not implement:

```txt
/app/src/server.ts
  global Map of clients
  manually broadcasts WebSockets from Worker memory
```

That fails the Cloudflare architecture review because Worker memory is not a durable shared room coordinator. Use a Durable Object room.

## Done checklist

- `ROOMS` binding declared with `className: "Room"`.
- `Room` DO class extends `DurableObject<Env>` and is exported.
- WebSocket route includes a room ID.
- Player state lives in Room DO.
- Chat broadcast lives in Room DO.
- Frontend code is split into components.
- Protocol types are shared.
- No handwritten Node WebSocket server.

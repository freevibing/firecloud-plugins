---
name: "cloudflare-platform-realtime"
description: "Live updates, chat, presence and multiplayer: Firecloud Durable Object bindings, hibernating WebSockets and a room starter that persists history."
---

# Realtime state

Use Durable Objects when clients need live updates, presence, ordering or room
coordination. Sharing saved records across devices alone can use D1 with HTTP;
activate `cloudflare-platform-data-storage` for that simpler path. For people who
talk with sound or camera, activate `cloudflare-platform-calls`.

For a realtime room, activate **`cloudflare-realtime-room-starter`** before
writing the implementation. It contains the complete Firecloud manifest,
`Room` class, raw-message handlers, socket recovery and persistent chat history.
It is a separate skill, not a resource path under this skill. For a globe scene,
activate `cloudflare-multiplayer-globe-starter` after the room contract.

## Firecloud contract

A Worker routes to one object per room/entity with
`env.ROOMS.getByName(roomId).fetch(request)` for WebSocket upgrades, and calls the
class's own methods on the stub with plain data for everything else. Type the
binding as `DurableObjectNamespace<Room>`.
Extend `DurableObject<Env>` from `cloudflare:workers`; use `this.ctx`/`this.env`
and re-export the class from `/app/src/server.ts`.

Use `/app/firecloud.json`'s **`bindings` array**, not Wrangler's
`durable_objects`. Merge this shape with the App's existing fields:

```json
{
  "assets": {
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api/*", "/ws/*"]
  },
  "bindings": [
    { "type": "durable_object_namespace", "name": "ROOMS", "className": "Room" }
  ],
  "websocket_routes": [
    {
      "pattern": "/ws/rooms/:roomId",
      "binding": "ROOMS",
      "objectId": ":roomId"
    }
  ]
}
```

Keep the WebSocketPair's server side in the object with
`this.ctx.acceptWebSocket(server)` and return its client side in the 101
response. Hibernating handlers receive **raw data**:
`webSocketMessage(ws: WebSocket, message: string | ArrayBuffer)`.
Browser `message` listeners receive `MessageEvent`; do not use that signature
for a Durable Object handler, and do not attach `message` listeners to
hibernating server sockets.

Restore durable state in the constructor with `this.ctx.blockConcurrencyWhile`
and `this.ctx.storage.get`; await `storage.put` before broadcasting committed
changes. In-memory fields and socket attachments alone do not persist records.
An alarm method does not run unless scheduled. The room starter shows immediate
writes and reload, without needing an alarm.

## Browser and proof

Use `wss://` for this platform's HTTPS previews/publications. Use in-app forms
for joining/naming, an initial snapshot on connection, explicit matching protocol
types and reconnects that do not duplicate logical users. Recover socket metadata
through attachments and `this.ctx.getWebSockets()` after hibernation.

Verify with two independent browser contexts: initial snapshot, a mutation
reaching the other client, reconnect/reload, and persistence. A build or one
connected socket is insufficient. Use the `testing-playwright` skill if needed.

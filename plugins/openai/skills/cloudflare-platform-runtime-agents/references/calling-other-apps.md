# Use the tools of another App

Read this when an App, or its assistant, should use tools that another App, Firecloud itself or an
outside MCP server offers.

| Who calls                                                   | Use                                                                     |
| ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| The assistant, always the same server                       | `mcpConnections` or `mcpServers` on the binding                         |
| The assistant, a tool App it finds when it needs one        | The two runtime tools below                                             |
| The App's server, after a person's click, without AI        | `POST /v1/app-mcp`                                                      |
| The App's server, with nobody signed in                     | The App's own identity, with the official MCP client                    |
| One of the App's own MCP tools that only passes the call on | A `source: "mcp_connection"` tool: `apps-and-websites`, App integration |

In every case the call is made on the server. No credential, OAuth token or signed header reaches the
browser. A server that is not MCP, such as a `POST /api/mcp` route of one's own, cannot be used this way.

## Give the assistant a server's tools

Name a connection from Firecloud's registry, or a server's address:

```json
{
  "assets": {
    "run_worker_first": ["/_firecloud/agents/*"]
  },
  "bindings": [
    {
      "type": "think_agent",
      "name": "APP_AGENT",
      "agentName": "app-assistant",
      "models": ["openai/gpt-5.4-nano", "openai/gpt-5.4-mini"],
      "instructions": "Use tools before answering factual questions.",
      "maxToolResultChars": 96000,
      "mcpConnections": ["workspace-docs"],
      "mcpConnectionScopes": {},
      "mcpServers": [
        {
          "name": "workspace-docs",
          "url": "https://docs.example.com/mcp"
        }
      ]
    }
  ]
}
```

- If the binding has `chatTools`, list each of the server's tools there as `mcp:NAME`, with the
  name the assistant sees. An unlisted tool never reaches it.
- Point at the server's real MCP address, usually ending in `/mcp`.
- Firecloud finds the tools, holds the credentials and gives them to the model.
- Use the connection the owner asked for, and its tools' exact names. Prefixes depend on the server.

To let the assistant read about the owner's Apps, use the `platform` connection with only the scopes it
needs:

```json
{
  "mcpConnections": ["platform"],
  "mcpConnectionScopes": {
    "platform": ["platform:apps:list", "platform:apps:read"]
  }
}
```

That gives tools such as `platform_list_apps`, `platform_get_app_summary`,
`platform_list_app_mcp_servers` and `platform_list_mcp_connections`. They only read. Anything that
changes something needs its own scope.

## Let the assistant find a tool App when it needs one

1. Give the `platform` connection the scopes `platform:mcp:runtime:discover` and
   `platform:mcp:runtime:call`. If `allowedTools` is set, add
   `platform_list_runtime_app_mcp_tools` and `platform_call_runtime_app_mcp_tool`. If `chatTools` is set, add both there with `mcp:` in front.
2. Have the provider's owner grant this App the tools and scopes it may use. The preview and the
   published App need a grant each. A connection, an instruction or a scope is not a grant, and an App
   cannot grant itself one.
3. The assistant takes the provider's exact `published:` id from the App's own list of providers, reads
   the tools with `platform_list_runtime_app_mcp_tools` (a query and a cursor, at most 20 tools), and
   calls one with `platform_call_runtime_app_mcp_tool`.

Rules:

- Provider names stay out of the code, and tasks that need no tool use none.
- The call keeps the signed-in maker, the calling App and who is billed. The provider's charges stay the
  provider's.
- Keep the returned references, versions and origin of an asset. Do not put media bytes in the text.
- After a timeout, read the provider's status or use its idempotency key. Never repeat a change that may
  have happened, or publish something just because an asset is ready.
- Providers that exist only as a preview cannot be used this way.

## Call a tool App from a server route

For a picker or another action without AI, send `POST /v1/app-mcp` through the `think_agent` binding:

- `{ action: "discover", runtimeAppId, query?, cursor?, limit? }` returns the tools this App may use, and
  `nextCursor`.
- `{ action: "call", runtimeAppId, toolName, arguments? }` returns an MCP result. Look at `isError` and
  `structuredContent.result` before using it.

Rules:

- Do the App's own sign-in, ownership and origin checks first. Then forward
  `X-Firecloud-Actor-Context` and `X-Firecloud-Actor-Signature`. Put no person's id or credential in the
  body.
- The same scopes and grants apply as above, and the settings a caller sends cannot widen them.
- A body holds up to 258 KiB. Send references to media, not the media.
- **502 with `app_mcp_outcome_unknown`, or a dropped connection**, can follow a change that did
  happen. Find
  out through the provider's status or idempotency key, and do not simply repeat it.

## Call a sibling App when nobody is signed in

A queue, a timer, a webhook, a retry or a `waitUntil` has no person behind it. Then the App shows its own
identity: send `FIRECLOUD_RUNTIME_METADATA.appIdentity`, which Firecloud signs, as the header
`X-Firecloud-App-Identity`. When a person is signed in, forward their headers instead.

Add exactly `@modelcontextprotocol/client@2.3.1` and use its transport. Do not rebuild the protocol with
`fetch()`:

```ts
import {
  Client,
  StreamableHTTPClientTransport,
} from "@modelcontextprotocol/client";

interface Env {
  FIRECLOUD_RUNTIME_METADATA: { appIdentity: string | null };
}

async function callSiblingTool(
  env: Env,
  mcpUrl: string,
  name: string,
  args: Record<string, unknown>,
) {
  const appIdentity = env.FIRECLOUD_RUNTIME_METADATA.appIdentity;
  if (!appIdentity) throw new Error("This deployment has no app identity.");

  const transport = new StreamableHTTPClientTransport(new URL(mcpUrl), {
    requestInit: {
      headers: { "X-Firecloud-App-Identity": appIdentity },
    },
  });
  const client = new Client(
    { name: "generated-app", version: "1.0.0" },
    {
      supportedProtocolVersions: ["2026-07-28"],
      versionNegotiation: { mode: { pin: "2026-07-28" } },
    },
  );

  try {
    await client.connect(transport);
    return await client.callTool({ name, arguments: args });
  } finally {
    await client.close();
  }
}
```

- It says which App calls and which organization owns it, and grants nothing. The other App's owner must
  grant this App its tools; the grant's scopes, list of tools and end date apply.
- `owner_private` does not cover it: without a grant it is refused even when both Apps have one owner.
  Removing the grant refuses it at once.
- The preview and the published App have different names, `preview:<app>` and `published:<app>`,
  and need a
  grant each.
- Keep it on the server: never return it, log it or give it to the browser.
- **Error `-32001` with `app_identity_requires_grant`**: the identity is right and the grant is
  missing. Ask
  the other App's owner for it.

---
name: "cloudflare-platform-runtime-agent-light-client"
description: "Firecloud's lightweight React client for Runtime Think agents whose tools execute on the server."
---

# Lightweight Runtime Agent Chat Client

Use this with `cloudflare-platform-runtime-agents` when a generated App talks to
a Firecloud `think_agent` and every tool executes in the managed Runtime Agent.
It preserves text, reasoning, server-tool parts, transcript snapshots,
cancel/clear, and durable stream resume without bundling the browser-side AI SDK
family.

Do not use this narrow client when the browser executes tools, supplies tool
results, or presents tool approval controls. Those Apps need the full
`useAgentChat` client described in `cloudflare-platform-runtime-agents`.

## Dependencies

```json
{
  "dependencies": {
    "agents": "0.34.1",
    "react": "^19.2.8",
    "react-dom": "^19.2.8"
  }
}
```

Create `/app/src/lib/runtime-agent-chat.ts` with the Firecloud-owned source
below. For signed-in people use `RuntimeConversations` as shown under Use it. Do not add `ai`, `chat`, `zod`,
`@ai-sdk/react`, or `@cloudflare/ai-chat` for this path.

<!-- FIRECLOUD_RUNTIME_AGENT_CHAT_CLIENT_START -->

```ts
import {
  createElement as h,
  Fragment,
  useCallback,
  useEffect,
  useMemo,
  useRef,
  useState,
  type ChangeEvent,
  type ComponentType,
  type KeyboardEvent,
} from "react";

export type RuntimeAgentFailure = {
  code: string;
  message: string;
  status: number;
  retryable: boolean;
  nextAction: string;
  resumesAt?: string;
  reason?: "use_monthly_limit" | "payer_balance" | "tools_required";
  requiredCredits?: number;
  availableCredits?: number;
};
// Generated from the HTTP allowlist.
// prettier-ignore
const failurePolicies: Record<string, [string, number, boolean, string]> = {"customer_service_unavailable":["This AI service is unavailable. Contact its operator.",403,false,"contact_operator"],"flow_budget_exceeded":["This run has reached its credit limit.",402,false,"reduce_request"],"runtime_credit_reservation_failed":["Credits could not be reserved. Try again shortly.",503,true,"retry"],"pricing_estimate_unavailable":["The selected model is unavailable. Choose another model.",503,false,"choose_model"],"model_not_runnable":["The selected model is unavailable. Choose another model.",400,false,"choose_model"],"ai_gateway_required":["This AI connection is unavailable. Contact its operator.",503,false,"contact_operator"],"missing_ai_gateway_token":["This AI connection is unavailable. Contact its operator.",503,false,"contact_operator"],"missing_workers_ai_binding":["This AI connection is unavailable. Contact its operator.",503,false,"contact_operator"],"runtime_call_unaffordable":["This request needs more credits than are available. Try a smaller request.",402,false,"reduce_request"],"use_paused":["This use is paused until its allowance resets.",402,false,"wait_for_reset"],"daily_share_used":["You have used your daily share. Wait until it resets.",402,false,"wait_for_reset"],"free_use_paused":["Free building is paused. Paid plans keep working.",402,false,"wait_for_reset"],"insufficient_runtime_credits":["There are not enough credits for this request.",402,false,"add_credits"],"insufficient_account_credits":["There are not enough credits for this request.",402,false,"add_credits"],"runtime_actor_required":["Sign in to continue.",401,false,"sign_in"],"runtime_app_has_no_person":["No person is behind this call, and this use is paid for by the people who use the App. Run it for a person, with their signed headers or a handle, or have the builder pay for this use.",401,false,"none"],"model_not_available":["The selected model is unavailable. Choose another model.",400,false,"choose_model"],"no_available_models":["No model is available. Ask the operator to enable one.",503,false,"contact_operator"],"runtime_ai_provider_failed":["The model provider could not complete this call.",502,true,"retry"],"invalid_generation_request":["This model cannot take this request.",400,false,"reduce_request"],"runtime_ai_provider_unavailable":["The provider is unavailable or could not be reached.",502,true,"retry"],"runtime_ai_provider_refused":["The provider refused this request.",502,false,"reduce_request"],"runtime_ai_provider_balance":["The provider account that pays for this model has run out of credit.",502,false,"contact_operator"],"runtime_ai_provider_key_refused":["The provider refused this server's key.",502,false,"contact_operator"],"runtime_ai_provider_model_missing":["The provider does not offer this model.",502,false,"choose_model"],"runtime_ai_invalid_model_request":["This model cannot take this request.",400,false,"reduce_request"],"runtime_ai_context_overflow":["The conversation is longer than this model's maximum context length.",400,false,"reduce_request"],"runtime_ai_rate_limited":["The provider is limiting requests right now.",429,true,"retry"],"runtime_ai_timeout":["The model took too long to answer.",504,true,"retry"],"runtime_ai_answer_unfit":["The model's answer did not match the requested format.",502,true,"retry"],"runtime_ai_refused":["The server's AI module refused this call.",503,false,"contact_operator"],"runtime_ai_cancelled":["The model call was cancelled.",499,false,"none"],"runtime_credit_ceiling_exceeded":["This request exceeds its credit ceiling. Try a smaller request.",402,false,"reduce_request"],"member_spend_limit":["You've reached your monthly spending limit in this organization. Ask an organization admin to raise it, or try again next month.",402,false,"contact_operator"],"member_spend_unavailable":["Your monthly spending limit could not be checked just now. Nothing was charged. Try again in a moment.",503,true,"retry"],"test_run_ceiling":["This request exceeds the test credit ceiling. Try a smaller request.",402,false,"reduce_request"],"test_allowance_off":["The test allowance is turned off.",402,false,"contact_operator"],"test_allowance_exhausted":["The test allowance has been used. Wait until it resets.",402,false,"wait_for_reset"],"test_allowance_unavailable":["The test allowance is temporarily unavailable.",503,true,"retry"],"generation_failed":["The model provider could not complete this call.",502,true,"retry"],"generation_timeout":["The model took too long to answer.",504,true,"retry"],"connection_interrupted":["The connection was interrupted. Reconnect to check the saved reply.",503,true,"reconnect"],"text_stream_interrupted":["The reply was interrupted. The text received is incomplete.",502,true,"retry"],"text_stream_timeout":["The model took too long to answer.",504,true,"retry"],"text_stream_cancelled":["The model call was cancelled.",499,false,"none"],"ai_request_failed":["The assistant could not complete this request.",500,false,"retry"]};

export function readRuntimeAgentFailure(
  input: unknown,
): RuntimeAgentFailure | null {
  let current = input;
  for (let depth = 0; depth < 6; depth += 1) {
    if (typeof current === "string") {
      if (current.length > 16_384) return null;
      try {
        current = JSON.parse(current);
      } catch {
        return null;
      }
    }
    if (!current || typeof current !== "object") return null;
    const value = current as Record<string, unknown>;
    if (
      typeof value.code === "string" &&
      Object.hasOwn(failurePolicies, value.code)
    ) {
      const [message, status, retryable, nextAction] =
        failurePolicies[value.code];
      const failure: RuntimeAgentFailure = {
        code: value.code,
        message,
        status,
        retryable,
        nextAction,
      };
      if (
        value.code === "model_not_available" &&
        value.reason === "tools_required"
      ) {
        failure.reason = "tools_required";
        failure.message =
          "Choose a local model with Uses tools enabled in the server's Models settings.";
      }
      if (
        typeof value.status === "number" &&
        Number.isInteger(value.status) &&
        value.status >= 400 &&
        value.status <= 599
      )
        failure.status = value.status;
      if (
        (value.code === "runtime_ai_provider_refused" ||
          value.code === "runtime_ai_provider_failed" ||
          value.code === "runtime_ai_refused") &&
        typeof value.retryable === "boolean"
      ) {
        failure.retryable = value.retryable;
        if (failure.retryable) failure.nextAction = "retry";
      }
      const funding = value.code === "runtime_call_unaffordable";
      if (
        (nextAction === "wait_for_reset" || funding) &&
        typeof value.resumesAt === "string" &&
        /^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d(?:\.\d{3})?Z$/.test(value.resumesAt) &&
        Number.isFinite(Date.parse(value.resumesAt))
      )
        failure.resumesAt = value.resumesAt;
      if (funding) {
        if (
          value.reason === "use_monthly_limit" ||
          value.reason === "payer_balance"
        )
          failure.reason = value.reason;
        for (const key of ["requiredCredits", "availableCredits"] as const) {
          if (
            typeof value[key] === "number" &&
            Number.isFinite(value[key]) &&
            value[key] >= 0
          )
            failure[key] = value[key];
        }
      }
      return failure;
    }
    current =
      value.failure ??
      value.data ??
      value.cause ??
      value.lastError ??
      value.message;
  }
  return null;
}

export function runtimeAgentFailureError(
  input: unknown,
  fallback = "ai_request_failed",
): Error & RuntimeAgentFailure {
  const closeCode =
    input && typeof input === "object"
      ? (input as { code?: unknown }).code
      : null;
  const failure =
    readRuntimeAgentFailure(input) ??
    readRuntimeAgentFailure({
      code:
        closeCode === 4401 || closeCode === 4403
          ? "runtime_actor_required"
          : fallback,
    })!;
  return Object.assign(new Error(failure.message), failure);
}

export type RuntimeAgentChatPart = {
  type: string;
  text?: string;
  state?: string;
  toolCallId?: string;
  toolName?: string;
  input?: unknown;
  output?: unknown;
  errorText?: string;
  [key: string]: unknown;
};

export type RuntimeAgentChatMessage = {
  id: string;
  role: "system" | "user" | "assistant";
  parts: RuntimeAgentChatPart[];
  metadata?: Record<string, unknown>;
};

export type RuntimeAgentConnection = Pick<
  EventTarget,
  "addEventListener" | "removeEventListener"
> & {
  send(message: string): void;
  readyState?: number;
  connectionError?: unknown;
};

type RuntimeAgentChunk = Record<string, unknown> & { type?: string };

function randomId() {
  return typeof crypto.randomUUID === "function"
    ? crypto.randomUUID().replace(/-/g, "").slice(0, 12)
    : Math.random().toString(36).slice(2, 14);
}

function asRecord(value: unknown): Record<string, unknown> {
  return value && typeof value === "object" && !Array.isArray(value)
    ? (value as Record<string, unknown>)
    : {};
}

function copyParts(parts: RuntimeAgentChatPart[]) {
  return parts.map((part) => ({ ...part }));
}

function lastPart(
  parts: RuntimeAgentChatPart[],
  predicate: (part: RuntimeAgentChatPart) => boolean,
) {
  for (let index = parts.length - 1; index >= 0; index -= 1) {
    if (predicate(parts[index])) return parts[index];
  }
  return undefined;
}

function toolPart(parts: RuntimeAgentChatPart[], toolCallId: unknown) {
  return parts.find(
    (part) => typeof toolCallId === "string" && part.toolCallId === toolCallId,
  );
}

export function applyRuntimeAgentChunk(
  currentParts: RuntimeAgentChatPart[],
  chunk: RuntimeAgentChunk,
) {
  const parts = copyParts(currentParts);
  const type = typeof chunk.type === "string" ? chunk.type : "";

  if (type === "text-start" || type === "reasoning-start") {
    parts.push({
      type: type === "text-start" ? "text" : "reasoning",
      text: "",
      state: "streaming",
    });
    return parts;
  }

  if (type === "text-delta" || type === "reasoning-delta") {
    const partType = type === "text-delta" ? "text" : "reasoning";
    const part = lastPart(parts, (candidate) => candidate.type === partType);
    const delta = typeof chunk.delta === "string" ? chunk.delta : "";
    if (part) part.text = (part.text ?? "") + delta;
    else parts.push({ type: partType, text: delta, state: "streaming" });
    return parts;
  }

  if (type === "text-end" || type === "reasoning-end") {
    const partType = type === "text-end" ? "text" : "reasoning";
    const part = lastPart(parts, (candidate) => candidate.type === partType);
    if (part) part.state = "done";
    return parts;
  }

  if (type === "file" || type === "source-url" || type === "source-document") {
    parts.push({ ...chunk, type });
    return parts;
  }

  if (type === "step-start" || type === "start-step") {
    parts.push({ type: "step-start" });
    return parts;
  }

  if (type === "tool-input-start") {
    if (toolPart(parts, chunk.toolCallId)) return parts;
    const toolName =
      typeof chunk.toolName === "string" ? chunk.toolName : "unknown";
    parts.push({
      type: "tool-" + toolName,
      toolCallId:
        typeof chunk.toolCallId === "string" ? chunk.toolCallId : randomId(),
      toolName,
      state: "input-streaming",
    });
    return parts;
  }

  if (type === "tool-input-delta") {
    const part = toolPart(parts, chunk.toolCallId);
    const delta =
      typeof chunk.inputTextDelta === "string" ? chunk.inputTextDelta : "";
    if (part?.state === "input-streaming" && delta) {
      part.input = (typeof part.input === "string" ? part.input : "") + delta;
    }
    return parts;
  }

  if (type === "tool-input-available" || type === "tool-input-error") {
    const toolName =
      typeof chunk.toolName === "string" ? chunk.toolName : "unknown";
    const part = toolPart(parts, chunk.toolCallId);
    const next = part ?? {
      type: "tool-" + toolName,
      toolCallId:
        typeof chunk.toolCallId === "string" ? chunk.toolCallId : randomId(),
      toolName,
    };
    next.state =
      type === "tool-input-error" ? "output-error" : "input-available";
    next.input = asRecord(chunk.input);
    if (typeof chunk.errorText === "string") next.errorText = chunk.errorText;
    if (!part) parts.push(next);
    return parts;
  }

  if (
    type === "tool-output-available" ||
    type === "tool-output-error" ||
    type === "tool-output-denied"
  ) {
    const part = toolPart(parts, chunk.toolCallId);
    if (!part) return parts;
    part.state =
      type === "tool-output-available"
        ? "output-available"
        : type === "tool-output-denied"
          ? "output-denied"
          : "output-error";
    if ("output" in chunk) part.output = chunk.output;
    if (typeof chunk.errorText === "string") part.errorText = chunk.errorText;
    return parts;
  }

  if (type.startsWith("data-") && chunk.transient !== true) {
    const existing =
      typeof chunk.id === "string"
        ? parts.find((part) => part.type === type && part.id === chunk.id)
        : undefined;
    if (existing) existing.data = chunk.data;
    else
      parts.push({
        type,
        ...(chunk.id ? { id: chunk.id } : {}),
        data: chunk.data,
      });
  }

  return parts;
}

function mergeAssistant(
  messages: RuntimeAgentChatMessage[],
  id: string,
  parts: RuntimeAgentChatPart[],
  metadata?: Record<string, unknown>,
) {
  const index = messages.findIndex((message) => message.id === id);
  const assistant: RuntimeAgentChatMessage = {
    id,
    role: "assistant",
    parts,
    ...(metadata ? { metadata } : {}),
  };
  if (index < 0) return [...messages, assistant];
  const next = [...messages];
  next[index] = assistant;
  return next;
}

export type RuntimeCompaction = {
  id: string;
  fromMessageId: string;
  toMessageId: string;
  createdAt: string;
};

type Transcript = {
  messages: RuntimeAgentChatMessage[];
  compactions: RuntimeCompaction[];
};

const originalMessage = (message: RuntimeAgentChatMessage) =>
  !message.id?.startsWith("compaction_");

// Read newest first. When a follow-up reaches the previously loaded path,
// keep its immutable prefix instead of downloading old tool outputs again.
export async function readRuntimeAgentHistory(
  historyUrl: string,
  signal: AbortSignal,
  previous?: Transcript,
): Promise<Transcript> {
  const pages: Transcript[] = [];
  const cursors = new Set<string>();
  let url = historyUrl;
  for (;;) {
    const response = await fetch(url, {
      signal,
      cache: "no-store",
      redirect: "error",
    });
    if (!response.ok)
      throw Object.assign(new Error("Conversation history"), {
        status: response.status,
      });
    const page = (await response.json()) as Transcript & {
      before: string | null;
    };
    if (!Array.isArray(page.messages) || !Array.isArray(page.compactions))
      throw new Error("Invalid conversation history");
    pages.push(page);
    const cursor = page.before;
    if (cursor === null) break;
    if (!cursor || cursors.has(cursor))
      throw new Error("Invalid history cursor");
    cursors.add(cursor);
    if (previous) {
      const index = previous.messages.findIndex((m) => m.id === cursor);
      if (index >= 0) {
        const messages = previous.messages.slice(0, index);
        const ids = new Set(messages.map((m) => m.id));
        pages.push({
          messages,
          compactions: previous.compactions.filter((c) =>
            ids.has(c.toMessageId),
          ),
        });
        break;
      }
    }
    url =
      historyUrl +
      (historyUrl.includes("?") ? "&" : "?") +
      "before=" +
      encodeURIComponent(cursor);
  }
  pages.reverse();
  return {
    messages: pages.flatMap((page) => page.messages).filter(originalMessage),
    compactions: pages.flatMap((page) => page.compactions),
  };
}

function useRuntimeHistory(
  historyUrl: string | undefined,
  live: RuntimeAgentChatMessage[],
) {
  const [saved, setSaved] = useState<Transcript>();
  const prior = useRef<Transcript | undefined>(undefined);
  const pending = useRef<AbortController | null>(null);
  const [historyError, setHistoryError] = useState<Error | null>(null);
  const [loadingHistory, setLoading] = useState(false);
  const resetHistory = useCallback(() => {
    pending.current?.abort();
    prior.current = undefined;
    setSaved(undefined);
    setHistoryError(null);
    setLoading(false);
  }, []);
  const refreshHistory = useCallback(
    (reconnect = false) => {
      if (!historyUrl) return;
      pending.current?.abort();
      const request = new AbortController();
      pending.current = request;
      setLoading(true);
      readRuntimeAgentHistory(
        historyUrl,
        request.signal,
        reconnect ? undefined : prior.current,
      )
        .then((result) => {
          if (request.signal.aborted) return;
          prior.current = result;
          setSaved(result);
          setHistoryError(null);
        })
        .catch((error) => {
          if (!request.signal.aborted) setHistoryError(error);
        })
        .finally(() => {
          if (!request.signal.aborted) setLoading(false);
        });
    },
    [historyUrl],
  );
  useEffect(() => {
    resetHistory();
    refreshHistory(true);
    return () => pending.current?.abort();
  }, [resetHistory, refreshHistory]);
  // Live tool updates and the in-flight reply win over persisted copies.
  const messages = useMemo(() => {
    if (!saved) return live.filter(originalMessage);
    const ordered = new Map(saved.messages.map((m) => [m.id, m]));
    for (const message of live)
      if (originalMessage(message)) ordered.set(message.id, message);
    return [...ordered.values()];
  }, [saved, live]);
  return {
    messages,
    compactions: saved?.compactions ?? [],
    loadingHistory,
    historyError,
    refreshHistory,
    resetHistory,
  };
}

export function useRuntimeAgentChat({
  agent,
  body = {},
  resume = true,
  historyUrl,
}: {
  agent: RuntimeAgentConnection;
  body?: Record<string, unknown>;
  getInitialMessages?: null;
  resume?: boolean;
  historyUrl?: string;
}) {
  const [messages, setMessagesState] = useState<RuntimeAgentChatMessage[]>([]);
  const [isServerStreaming, setIsServerStreaming] = useState(false);
  const [isRecovering, setIsRecovering] = useState(false);
  const [error, setError] = useState<(Error & RuntimeAgentFailure) | null>(
    null,
  );
  const { resetHistory, refreshHistory, ...transcript } = useRuntimeHistory(
    historyUrl,
    messages,
  );
  const messagesRef = useRef(messages);
  const bodyRef = useRef(body);
  const activeIdsRef = useRef(new Set<string>());
  // Stop is final for this client. A response already in flight, or a stale
  // resume, must not create a second partial answer after its stream was cleared.
  const cancelledIdsRef = useRef(new Set<string>());
  const replayingIdsRef = useRef(new Set<string>());
  const disconnectedIdsRef = useRef(new Set<string>());
  const resumeProbeRef = useRef<{
    id: string;
    requestIds: Set<string>;
  } | null>(null);
  const streamsRef = useRef(
    new Map<
      string,
      {
        messageId: string;
        parts: RuntimeAgentChatPart[];
        metadata?: Record<string, unknown>;
      }
    >(),
  );
  bodyRef.current = body;

  const commitMessages = useCallback(
    (
      update:
        | RuntimeAgentChatMessage[]
        | ((current: RuntimeAgentChatMessage[]) => RuntimeAgentChatMessage[]),
    ) => {
      setMessagesState((current) => {
        const next = typeof update === "function" ? update(current) : update;
        messagesRef.current = next;
        return next;
      });
    },
    [],
  );

  useEffect(() => {
    function commitStream(id: string) {
      const stream = streamsRef.current.get(id);
      if (!stream) return;
      commitMessages((current) =>
        mergeAssistant(
          current,
          stream.messageId,
          stream.parts,
          stream.metadata,
        ),
      );
    }

    function finishStream(id: string) {
      activeIdsRef.current.delete(id);
      replayingIdsRef.current.delete(id);
      disconnectedIdsRef.current.delete(id);
      resumeProbeRef.current?.requestIds.delete(id);
      streamsRef.current.delete(id);
      setIsServerStreaming(activeIdsRef.current.size > 0);
      setIsRecovering(disconnectedIdsRef.current.size > 0);
    }

    function probeForResumableStream() {
      if (!resume) return;
      const probeId = randomId();
      resumeProbeRef.current = {
        id: probeId,
        requestIds: new Set(activeIdsRef.current),
      };
      try {
        agent.send(
          JSON.stringify({
            type: "cf_agent_stream_resume_request",
            probeId,
          }),
        );
      } catch {
        // The Agents connection queues sends while reconnecting.
      }
    }

    function onMessage(event: Event) {
      const raw = (event as MessageEvent).data;
      if (typeof raw !== "string") return;
      let frame: Record<string, unknown>;
      try {
        frame = JSON.parse(raw) as Record<string, unknown>;
      } catch {
        return;
      }

      if (frame.type === "cf_agent_chat_clear") {
        resetHistory();
        activeIdsRef.current.clear();
        replayingIdsRef.current.clear();
        disconnectedIdsRef.current.clear();
        resumeProbeRef.current = null;
        streamsRef.current.clear();
        commitMessages([]);
        setIsServerStreaming(false);
        setIsRecovering(false);
        return;
      }

      if (frame.type === "cf_agent_chat_recovering") {
        setIsRecovering(Boolean(frame.recovering));
        return;
      }

      if (
        frame.type === "cf_agent_chat_messages" &&
        Array.isArray(frame.messages)
      ) {
        let next = (frame.messages as RuntimeAgentChatMessage[]).filter(
          originalMessage,
        );
        if (!frame.messages.length) resetHistory();
        else
          refreshHistory(
            frame.connect === true || next.length !== frame.messages.length,
          );
        for (const [id, stream] of streamsRef.current) {
          // A pre-disconnect partial must not overwrite the saved answer.
          // If the turn is still active, its replay will rebuild the stream.
          if (
            disconnectedIdsRef.current.has(id) ||
            replayingIdsRef.current.has(id)
          )
            continue;
          next = mergeAssistant(
            next,
            stream.messageId,
            stream.parts,
            stream.metadata,
          );
        }
        commitMessages(next);
        const latest = next.at(-1);
        if (latest?.role === "assistant") {
          const failure = readRuntimeAgentFailure(latest.metadata?.failure);
          if (
            failure &&
            (latest.metadata?.endReason === "error" ||
              latest.metadata?.endReason === "interrupted")
          )
            setError(runtimeAgentFailureError(failure));
          else if (
            latest.parts.length &&
            latest.parts.every(
              (part) =>
                part.state !== "streaming" && part.state !== "input-streaming",
            )
          ) {
            setError((current) =>
              current?.code === "connection_interrupted" ? null : current,
            );
          }
        }
        return;
      }

      if (
        frame.type === "cf_agent_message_updated" &&
        frame.message &&
        typeof frame.message === "object"
      ) {
        const updated = frame.message as RuntimeAgentChatMessage;
        commitMessages((current) => {
          const index = current.findIndex(
            (message) => message.id === updated.id,
          );
          if (index < 0) return current;
          const next = [...current];
          next[index] = updated;
          return next;
        });
        return;
      }

      if (frame.type === "cf_agent_stream_pending") {
        if (activeIdsRef.current.size > 0 || resumeProbeRef.current)
          setIsServerStreaming(true);
        return;
      }

      if (frame.type === "cf_agent_stream_resume_none") {
        const probe = resumeProbeRef.current;
        if (
          !probe ||
          (typeof frame.probeId === "string" && frame.probeId !== probe.id) ||
          (frame.reason !== undefined && frame.reason !== "idle")
        )
          return;
        // Only settle requests this probe observed. New submissions and streams
        // that have since resumed must survive a delayed idle response.
        for (const id of probe.requestIds) {
          const stream = streamsRef.current.get(id);
          if (stream?.parts.length && disconnectedIdsRef.current.has(id)) {
            const saved = messagesRef.current.find(
              (message) => message.id === stream.messageId,
            );
            const metadata = saved?.metadata ?? stream.metadata;
            const savedComplete =
              saved?.parts.length &&
              saved.parts.every(
                (part) =>
                  part.state !== "streaming" &&
                  part.state !== "input-streaming",
              );
            if (!metadata?.endReason && !savedComplete) {
              const failure = runtimeAgentFailureError(
                null,
                "connection_interrupted",
              );
              commitMessages((current) =>
                mergeAssistant(
                  current,
                  stream.messageId,
                  saved?.parts ?? stream.parts,
                  {
                    ...metadata,
                    endReason: "interrupted",
                    failure: readRuntimeAgentFailure(failure),
                  },
                ),
              );
              setError(failure);
            }
          }
          activeIdsRef.current.delete(id);
          replayingIdsRef.current.delete(id);
          disconnectedIdsRef.current.delete(id);
          streamsRef.current.delete(id);
        }
        resumeProbeRef.current = null;
        setIsServerStreaming(activeIdsRef.current.size > 0);
        setIsRecovering(disconnectedIdsRef.current.size > 0);
        return;
      }

      if (
        frame.type === "cf_agent_stream_resuming" &&
        typeof frame.id === "string"
      ) {
        const id = frame.id;
        if (cancelledIdsRef.current.has(id)) return;
        resumeProbeRef.current?.requestIds.delete(id);
        disconnectedIdsRef.current.delete(id);
        replayingIdsRef.current.add(id);
        activeIdsRef.current.add(id);
        if (!streamsRef.current.has(id)) {
          streamsRef.current.set(id, { messageId: randomId(), parts: [] });
        }
        setIsServerStreaming(true);
        setIsRecovering(false);
        setError((current) =>
          current?.code === "connection_interrupted" ? null : current,
        );
        agent.send(JSON.stringify({ type: "cf_agent_stream_resume_ack", id }));
        return;
      }

      if (
        frame.type !== "cf_agent_use_chat_response" ||
        typeof frame.id !== "string"
      ) {
        return;
      }

      const id = frame.id;
      if (cancelledIdsRef.current.has(id)) return;
      resumeProbeRef.current?.requestIds.delete(id);
      disconnectedIdsRef.current.delete(id);
      activeIdsRef.current.add(id);
      const replay = frame.replay === true;
      if (replay) replayingIdsRef.current.add(id);
      const stream = streamsRef.current.get(id) ?? {
        messageId: randomId(),
        parts: [],
      };
      streamsRef.current.set(id, stream);

      if (!frame.error && typeof frame.body === "string" && frame.body.trim()) {
        try {
          const chunk = JSON.parse(frame.body) as RuntimeAgentChunk;
          if (chunk.type === "error") {
            const failure = runtimeAgentFailureError(chunk.failure ?? chunk);
            stream.metadata = {
              ...(stream.metadata ?? {}),
              endReason: "error",
              failure: readRuntimeAgentFailure(failure),
            };
            setError(failure);
          }
          if (chunk.type === "start" && typeof chunk.messageId === "string") {
            if (frame.replay === true) stream.parts = [];
            stream.messageId = chunk.messageId;
          } else {
            stream.parts = applyRuntimeAgentChunk(stream.parts, chunk);
          }
          // Message metadata rides on start, finish and message-metadata
          // chunks. The runtime uses it to say what the turn cost
          // (metadata.usage); keep whatever else a chunk carries too.
          if (
            (chunk.type === "start" ||
              chunk.type === "finish" ||
              chunk.type === "message-metadata") &&
            chunk.messageMetadata &&
            typeof chunk.messageMetadata === "object" &&
            !Array.isArray(chunk.messageMetadata)
          ) {
            stream.metadata = {
              ...(stream.metadata ?? {}),
              ...(chunk.messageMetadata as Record<string, unknown>),
            };
          }
          // Replay can contain hundreds of stored chunks. Keep applying them
          // in wire order, but publish one React update at the explicit replay
          // boundary instead of one update per persisted chunk.
          if (!replay) {
            replayingIdsRef.current.delete(id);
            commitStream(id);
          }
        } catch {
          setError(runtimeAgentFailureError(null, "connection_interrupted"));
        }
      }

      if (frame.error) {
        const failure = runtimeAgentFailureError(frame.failure ?? frame.body);
        stream.metadata = {
          ...(stream.metadata ?? {}),
          endReason: "error",
          failure: readRuntimeAgentFailure(failure),
        };
        commitStream(id);
        setError(failure);
      }
      if (frame.replayComplete === true) {
        replayingIdsRef.current.delete(id);
        commitStream(id);
      }
      if (frame.done === true) {
        if (replayingIdsRef.current.has(id)) commitStream(id);
        finishStream(id);
        refreshHistory();
      } else setIsServerStreaming(true);
    }

    function onOpen() {
      refreshHistory(true);
      probeForResumableStream();
    }

    function onConnectionError() {
      setError(
        runtimeAgentFailureError(
          agent.connectionError,
          "connection_interrupted",
        ),
      );
    }

    function onClose(event: Event) {
      resumeProbeRef.current = null;
      if (
        (event as CloseEvent).code === 4401 ||
        (event as CloseEvent).code === 4403
      ) {
        setError(runtimeAgentFailureError(null, "runtime_actor_required"));
      }
      disconnectedIdsRef.current = new Set(activeIdsRef.current);
      if (activeIdsRef.current.size > 0) setIsRecovering(true);
    }

    agent.addEventListener("message", onMessage);
    agent.addEventListener("open", onOpen);
    agent.addEventListener("close", onClose);
    agent.addEventListener("error", onConnectionError);
    if (agent.readyState === WebSocket.OPEN) probeForResumableStream();
    return () => {
      agent.removeEventListener("message", onMessage);
      agent.removeEventListener("open", onOpen);
      agent.removeEventListener("close", onClose);
      agent.removeEventListener("error", onConnectionError);
      replayingIdsRef.current.clear();
    };
  }, [agent, commitMessages, resume, refreshHistory, resetHistory]);

  const sendMessage = useCallback(
    (message: { text?: string; parts?: RuntimeAgentChatPart[] }) => {
      const parts = message.parts ?? [
        { type: "text", text: message.text ?? "" },
      ];
      const userMessage: RuntimeAgentChatMessage = {
        id: randomId(),
        role: "user",
        parts,
      };
      const nextMessages = [...messagesRef.current, userMessage];
      const requestId = randomId();
      activeIdsRef.current.add(requestId);
      streamsRef.current.set(requestId, {
        messageId: randomId(),
        parts: [],
      });
      commitMessages(nextMessages);
      setError(null);
      setIsServerStreaming(true);
      try {
        agent.send(
          JSON.stringify({
            id: requestId,
            type: "cf_agent_use_chat_request",
            init: {
              method: "POST",
              body: JSON.stringify({
                messages: historyUrl ? [userMessage] : nextMessages,
                trigger: "submit-message",
                ...bodyRef.current,
              }),
            },
          }),
        );
      } catch {
        activeIdsRef.current.delete(requestId);
        streamsRef.current.delete(requestId);
        setIsServerStreaming(false);
        setError(runtimeAgentFailureError(null, "connection_interrupted"));
      }
    },
    [agent, commitMessages, historyUrl],
  );

  const stop = useCallback(() => {
    for (const id of activeIdsRef.current) {
      cancelledIdsRef.current.add(id);
      agent.send(JSON.stringify({ type: "cf_agent_chat_request_cancel", id }));
      const stream = streamsRef.current.get(id);
      if (stream?.parts.length)
        commitMessages((current) =>
          mergeAssistant(current, stream.messageId, stream.parts, {
            ...(stream.metadata ?? {}),
            endReason: "cancelled",
          }),
        );
    }
    activeIdsRef.current.clear();
    replayingIdsRef.current.clear();
    disconnectedIdsRef.current.clear();
    resumeProbeRef.current = null;
    streamsRef.current.clear();
    setIsServerStreaming(false);
    setIsRecovering(false);
  }, [agent, commitMessages]);

  const clearHistory = useCallback(() => {
    resetHistory();
    activeIdsRef.current.clear();
    replayingIdsRef.current.clear();
    disconnectedIdsRef.current.clear();
    resumeProbeRef.current = null;
    streamsRef.current.clear();
    commitMessages([]);
    setIsServerStreaming(false);
    setIsRecovering(false);
    agent.send(JSON.stringify({ type: "cf_agent_chat_clear" }));
  }, [agent, commitMessages, resetHistory]);

  return {
    ...transcript,
    refreshHistory,
    setMessages: commitMessages,
    sendMessage,
    stop,
    clearHistory,
    status: error ? "error" : isServerStreaming ? "streaming" : "ready",
    error,
    isStreaming: isServerStreaming,
    isServerStreaming,
    isRecovering,
    connectionError:
      isRecovering || agent.connectionError
        ? error?.code === "runtime_actor_required"
          ? error
          : runtimeAgentFailureError(
              agent.connectionError,
              "connection_interrupted",
            )
        : null,
  } as const;
}

export type RuntimeConversation = { id: string; title: string };
export type RuntimeConversationAddress = {
  agent: "RuntimeThinkAgent";
  name: string;
  basePath: string;
};

export function runtimeConversations(binding: string) {
  if (!/^[A-Za-z_][A-Za-z0-9_]{0,63}$/.test(binding))
    throw new Error("Invalid Think binding");
  const prefix = "_firecloud/agents/" + binding + "/";
  async function request(edit?: object) {
    const response = await fetch("/" + prefix + "default/conversations", {
      method: edit ? "POST" : "GET",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(edit),
      cache: "no-store",
      redirect: "error",
    });
    if (!response.ok)
      throw Object.assign(new Error("Conversation list"), {
        status: response.status,
      });
    const { conversations } = (await response.json()) as {
      conversations: RuntimeConversation[];
    };
    if (!Array.isArray(conversations))
      throw new Error("Invalid conversation list");
    return conversations;
  }
  return {
    list: () => request(),
    create: (title: string) => request({ action: "create", title }),
    rename: (id: string, title: string) =>
      request({ action: "rename", id, title }),
    remove: (id: string) => request({ action: "remove", id }),
    open: (name: string): RuntimeConversationAddress => ({
      agent: "RuntimeThinkAgent",
      name,
      basePath: prefix + encodeURIComponent(name),
    }),
  };
}

type PickerProps = {
  person: string;
  binding: string;
  chat: ComponentType<RuntimeConversationAddress>;
  labels: {
    chats: string;
    original: string;
    create: string;
    rename: string;
    removeFromList: string;
    confirmRemoval: string;
    cancel: string;
    title: string;
    retry: string;
    full: string;
  };
};

// Remount both list and chat when the signed-in person or assistant changes.
// The person key is local to React. Only the signed session selects server data.
export function RuntimeConversations(props: PickerProps) {
  return h(ConversationPicker, {
    ...props,
    key: JSON.stringify([props.person, props.binding]),
  });
}

function ConversationPicker({ binding, labels, chat }: PickerProps) {
  const api = useMemo(() => runtimeConversations(binding), [binding]);
  const [rows, setRows] = useState<RuntimeConversation[]>([]);
  const [selected, select] = useState("");
  const current = rows.find((row) => row.id === selected) ?? rows[0];
  const [editing, edit] = useState<"create" | "rename" | "remove" | null>(null);
  const [busy, setBusy] = useState(true);
  const [failed, setFailed] = useState(false);
  const [title, setTitle] = useState("");

  const refresh = useCallback(
    async (signal?: AbortSignal) => {
      setBusy(true);
      try {
        const next = await api.list();
        if (signal?.aborted) return;
        setRows(next);
        setFailed(false);
        edit(null);
      } catch {
        if (!signal?.aborted) setFailed(true);
      } finally {
        if (!signal?.aborted) setBusy(false);
      }
    },
    [api],
  );
  useEffect(() => {
    const controller = new AbortController();
    void refresh(controller.signal);
    return () => controller.abort();
  }, [refresh]);

  async function save() {
    if (!editing || busy) return;
    setBusy(true);
    try {
      const next =
        editing === "create"
          ? await api.create(title)
          : editing === "rename"
            ? await api.rename(current.id, title)
            : await api.remove(current.id);
      setRows(next);
      select(editing === "rename" ? current.id : (next[0]?.id ?? ""));
      edit(null);
    } catch {
      // A lost response may already have committed. Reload before retrying.
      setFailed(true);
    } finally {
      setBusy(false);
    }
  }

  const full = rows.length >= 100;
  const removing = editing === "remove";
  const button = (label: string, onClick: () => void, disabled = false) =>
    h("button", { type: "button", disabled: busy || disabled, onClick }, label);
  const controls = failed
    ? button(labels.retry, () => void refresh())
    : editing
      ? [
          removing
            ? h("span", { role: "alert" }, labels.confirmRemoval)
            : h("input", {
                autoFocus: true,
                "aria-label": labels.title,
                placeholder: labels.title,
                maxLength: 80,
                value: title,
                disabled: busy,
                onChange: (e: ChangeEvent<HTMLInputElement>) =>
                  setTitle(e.currentTarget.value),
                onKeyDown: (e: KeyboardEvent<HTMLInputElement>) => {
                  if (e.nativeEvent.isComposing) return;
                  if (e.key === "Escape") edit(null);
                  if (e.key === "Enter" && title.trim()) {
                    e.preventDefault();
                    void save();
                  }
                },
              }),
          button(
            removing ? labels.removeFromList : labels[editing],
            save,
            !removing && !title.trim(),
          ),
          button(labels.cancel, () => edit(null)),
        ]
      : [
          current &&
            h(
              "select",
              {
                "aria-label": labels.chats,
                value: current.id,
                disabled: busy,
                style: { maxWidth: "100%" },
                onChange: (e: ChangeEvent<HTMLSelectElement>) =>
                  select(e.currentTarget.value),
              },
              rows.map((row) =>
                h(
                  "option",
                  { key: row.id, value: row.id },
                  row.title || labels.original,
                ),
              ),
            ),
          button(
            labels.create,
            () => {
              setTitle("");
              edit("create");
            },
            full,
          ),
          current &&
            button(labels.rename, () => {
              setTitle(current.title);
              edit("rename");
            }),
          current && button(labels.removeFromList, () => edit("remove")),
          full && h("span", { role: "status" }, labels.full),
        ];
  return h(
    Fragment,
    null,
    h(
      "div",
      {
        role: "group",
        "aria-label": labels.chats,
        "aria-busy": busy,
        style: {
          display: "flex",
          flexWrap: "wrap",
          alignItems: "center",
          gap: "0.5rem",
        },
      },
      ...(Array.isArray(controls) ? controls : [controls]),
    ),
    current && !failed && h(chat, { key: current.id, ...api.open(current.id) }),
  );
}
```

<!-- FIRECLOUD_RUNTIME_AGENT_CHAT_CLIENT_END -->

## Use it

For a signed-in person, use the built-in personal picker by default. Supply
the App's translated labels, a stable component and the current person's
stable UI key. Unmount on sign-out. The session controls access. Keep the
usual Think proxy, including the JSON Content-Type on POST. No list routes
or database migrations are needed.

```tsx
import { useAgent } from "agents/react";
import {
  RuntimeConversations,
  useRuntimeAgentChat,
  type RuntimeConversationAddress,
} from "./lib/runtime-agent-chat";

function Chat(address: RuntimeConversationAddress) {
  const agent = useAgent(address);
  const chat = useRuntimeAgentChat({
    agent,
    historyUrl: "/" + address.basePath + "/history",
    body: { maxOutputTokens: 4000 },
  });
  return <ChatView chat={chat} />;
}

// Inside the signed-in App, with its own ChatView and localized labels
<RuntimeConversations
  person={user.id}
  binding="APP_AGENT"
  chat={Chat}
  labels={labels}
/>;
```

Provide labels for chats, original (the existing default chat), create,
rename, title, cancel, removeFromList, confirmRemoval, retry (reload the
list) and full (remove an entry before adding another). Explain in the
confirmation that messages remain saved and any reply continues. Switching
also leaves a turn running. Use Stop to end it. Titles come from the person
(up to 80 UTF-16 units), never from messages or a model.

For custom controls, `runtimeConversations("APP_AGENT")` provides `list()`,
`create(title)`, `rename(id, title)` and `remove(id)`. Each resolves to the
current array of up to 100 entries with id and title, newest first. The
created entry is first. Pass `open(id)` to useAgent inside a component
keyed by person, binding and id so switching remounts both hooks. Use the
same address for history. Only the default and picker-created names are
listed. Removing the last entry leaves an empty list.

Keep using the standalone hooks without the picker for visitors, Apps with
their own list, or an existing fixed or named instance. Pass the original
name and basePath unchanged. There is no automatic import of custom names.

When a turn finishes, the runtime adds what it cost to the assistant message:
`message.metadata.usage` is `{ model, inputTokens, outputTokens, credits }`,
with `credits` equal to the turn's billing row. Show it next to the answer; a
message without it belongs to a turn that reserved nothing.

`message.metadata.endReason` says why the turn ended: `"finished"`,
`"step_limit"`, `"time_limit"` or `"length"` (cut by the output ceiling). A
limit is given only when the assistant said something is left. Send
`maxSteps` and `maxSeconds` in `body` to set the limits; the parent Runtime
Agent skill explains them.

Keep the same authentication gate and same-origin `/_firecloud/agents/*`
service-binding proxy required by the parent Runtime Agent skill. This module is
a Firecloud client for that existing protocol, not permission to invent a REST
chat endpoint or a second message store.

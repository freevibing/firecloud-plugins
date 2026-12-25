# Show what a turn cost, why it ended, and what failed

Read this when the App shows people the price of a reply, explains a limit, or handles an error.

## Read the cost of a turn

`useAgentChat` and the light client both put it in `message.metadata` of the assistant's message:
`metadata.usage`, `metadata.durationMs` and `metadata.endReason`. It is stored, so a reopened
conversation shows it again. A client that reads the stream itself gets one extra chunk just before
`finish`:

```json
{
  "type": "message-metadata",
  "messageMetadata": {
    "usage": {
      "model": "openai/gpt-5.5",
      "inputTokens": 1830,
      "outputTokens": 412,
      "credits": 3,
      "calls": [
        {
          "model": "openai/gpt-5.5",
          "reasoning": "low",
          "inputTokens": 820,
          "outputTokens": 96,
          "reasoningTokens": 40,
          "cachedInputTokens": 0,
          "durationMs": 2140,
          "cost": { "amount": 1, "unit": "credits" }
        },
        {
          "model": "openai/gpt-5.5",
          "reasoning": "low",
          "inputTokens": 1010,
          "outputTokens": 316,
          "reasoningTokens": 112,
          "cachedInputTokens": 768,
          "durationMs": 4380,
          "cost": { "amount": 2, "unit": "credits" }
        }
      ]
    },
    "durationMs": 7210,
    "endReason": "finished"
  }
}
```

- `inputTokens` and `outputTokens` add up every step of the turn, tool rounds
  included. `model` is the model the turn actually ran on.
- `credits` is the figure the turn's billing row records, credit ceiling
  included. Show it as it is; an app must never estimate it.
- `calls` lists each model call of the turn in order: every tool round, and a
  summary written to shorten a long conversation. Each has:
  - `model`: the route the call went to.
  - `reasoning`: the thinking level the call was sent with, after the route's
    levels were applied to what the App asked for: `"none"` to `"max"`, `"on"`,
    `"default"` when the provider's own default was left in place, or null when
    the model does not think, or no level was sent to a model whose levels are
    unknown.
  - `inputTokens`, `outputTokens`, `reasoningTokens` and `cachedInputTokens`:
    what the provider reported. Input includes cached tokens; output includes
    reasoning tokens.
  - `durationMs`: how long the call took.
  - `cost`: `{ "amount", "unit" }`. On fire.cloud the unit is `"credits"`, what
    the call was charged. On your own servers it is `"USD"`, worked out from the
    price set for the model on the server's Models screen, as its Usage screen
    works it out. `cost` is null when the model has no price, or the provider
    reported no tokens; show it as unknown, never as zero.
- `durationMs` beside `usage` is how long the whole turn took, from its start to
  the end of its answer.
- Your own servers send `calls` from runtime 1.109.0 on, and never `credits`.
- A turn that reserved no credits may have no `usage`. Leave the cost out; `endReason` is still there.

## Say why a turn ended

`endReason` is one of:

| Value           | What happened                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `"finished"`    | The assistant stopped by itself, in the wrap-up step too, or paused for the person, or did not say in its last step that something is left |
| `"step_limit"`  | It ran out of steps and said something is left. The answer says what                                                                       |
| `"time_limit"`  | The same for the time limit, or the server ended the turn                                                                                  |
| `"length"`      | The output limit cut the reply. Offer to continue it; do not show it as done                                                               |
| `"error"`       | The turn failed. `metadata.failure` has a safe code and the next action                                                                    |
| `"interrupted"` | The connection ended without a confirmed result                                                                                            |
| `"cancelled"`   | The person stopped it. Keep the partial work                                                                                               |

Explain a limit in the App's own words, such as "Stopped after 5 minutes.", with a way to keep going.

## Handle a failure

Read `metadata.failure` when `endReason` is `error` or `interrupted`. It holds
`{ code, message, status, retryable, nextAction, resumesAt? }`.

- The light client also has these fields on `error`. With `useAgentChat`, read the message's metadata,
  after a reconnect too. An RPC or terminal error is a string holding a safe JSON object, which
  `readRuntimeAgentFailure` from the light client's file decodes.
- Decide by `code` and `nextAction`, never by the text. Do not show a provider's raw error.

| `nextAction`       | Offer                                       |
| ------------------ | ------------------------------------------- |
| `reduce_request`   | A smaller request                           |
| `sign_in`          | Sign-in                                     |
| `wait_for_reset`   | Waiting, until `resumesAt` when it is there |
| `add_credits`      | Adding credits                              |
| `choose_model`     | Another model                               |
| `reconnect`        | Connecting again                            |
| `retry`            | Trying again, when the person asks          |
| `contact_operator` | Who to write to                             |
| `none`             | Nothing; explain what happened              |

- **`runtime_call_unaffordable`** means this request does not fit; a smaller one may. It adds `reason`
  (`use_monthly_limit` or `payer_balance`), `requiredCredits`, `availableCredits` and sometimes
  `resumesAt`.
- Pass on `use_paused`, `daily_share_used` and the codes for too few credits as they are.
- `retryable` does not allow an automatic paid retry or a higher spending limit. Let the person choose.

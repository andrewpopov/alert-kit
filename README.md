# @andrewpopov/alert-kit

The **transport-pluggable alert primitive** for the fleet. A small contract
(`AlertTransport`: `isConfigured` + `send`) plus built-in Discord transports
(incoming webhook, bot DM), a fallback composite and a pure suppression state
machine — so apps can fire `info`/`warn`/`error`/
`critical` alerts without hand-rolling embed formatting, per-severity
routing, or 429 backoff each time.

## Discord transport

Rich embeds posted to a Discord incoming webhook, with per-severity routing:

```
DISCORD_WEBHOOK_URL             primary route (fallback for any severity)
DISCORD_WEBHOOK_URL_INFO        override for info alerts
DISCORD_WEBHOOK_URL_WARN        override for warn alerts
DISCORD_WEBHOOK_URL_ERROR       override for error alerts
DISCORD_WEBHOOK_URL_CRITICAL    override for critical alerts
DISCORD_ALERT_WEBHOOK           fleet-wide default, used when nothing above resolves
DISCORD_ALERT_SERVICE           embed footer text (e.g. "cairn-prod")
DISCORD_ALERT_USERNAME          webhook display name
```

An alert's route is `severityWebhookUrls[severity] ?? webhookUrl` (env
equivalents apply the same way), falling back to `env.DISCORD_ALERT_WEBHOOK`
— the fleet-wide default alert channel — only once BOTH of those are
exhausted for that severity. An explicitly-provided URL (an argument/option,
or the existing per-app `DISCORD_WEBHOOK_URL*` env vars) always wins over the
fleet default; the fleet default is the *last* resort, not a first choice.
This makes the fleet Discord channel the default alert destination with zero
per-consumer config — a new app that sets nothing still gets alerts, and an
app with its own webhook is unaffected. If nothing resolves at all, that
severity has no route — `isConfigured()` still reports true if *any* route
(including the fleet default) exists, but `send()` throws for the unrouted
severity, same as before.

Discord's embed limits are enforced by **truncating**, never by dropping the
alert or letting a request 400: title ≤ 256 chars, description ≤ 4096, field
name ≤ 256, field value ≤ 1024, footer ≤ 2048, max 25 fields — each truncated
with a trailing `…`. Every request is bounded by `timeoutMs` (default 10s). A
`429` is retried once, honoring `retry_after`/`Retry-After` (capped at 60s).
Set `totalTimeoutMs` to bound the initial POST, retry wait, and retry as one
delivery deadline; a retry that cannot fit fails without issuing a second POST.

### Destination-URL guard rail

Every consumer today passes a trusted, env-sourced webhook URL, so there's no
built-in SSRF check — nothing stops a *future* consumer from passing a
user-supplied URL instead. Pass `validateUrl(url)` to opt in: it runs against
the resolved destination URL immediately before every POST, and a thrown (or
rejected) error blocks the send. Default behavior is unchanged when omitted.
This is a guard rail, not a full SSRF stack — compose it with something like
`@andrewpopov/url-guard`'s `assertSafeUrl`:

```ts
import { assertSafeUrl } from '@andrewpopov/url-guard';

const transport = createDiscordTransport({
  webhookUrl: userSuppliedUrl,
  validateUrl: (url) => assertSafeUrl(url),
});
```

## Install

```
npm install github:andrewpopov/alert-kit#v0.7.1
```

## Use

```ts
import { createDiscordTransport, createAlerter } from '@andrewpopov/alert-kit';

const transport = createDiscordTransport({
  service: 'cairn-prod',
  severityWebhookUrls: { critical: process.env.DISCORD_WEBHOOK_URL_ONCALL },
  onSent: ({ severity, title }) => logger.info('alert sent', { severity, title }),
});
const alerter = createAlerter(transport);

// Best-effort: no-ops with { sent: false } when unconfigured, so app flows
// can call unconditionally. Still throws on a genuine transport failure.
await alerter.error('Payment webhook failed', {
  message: 'Stripe returned a 500 for charge ch_123',
  fields: { chargeId: 'ch_123', attempt: 3 },
});

// Strict: throws if unconfigured or the webhook POST fails.
await alerter.alert({ severity: 'critical', title: 'DB connection pool exhausted' });
```

## API

One entry point, `@andrewpopov/alert-kit` (`src/index.ts`). Every transport implements `AlertTransport`.

### Alerter

- `createAlerter(transport: AlertTransport, options?: AlerterOptions): Alerter`: binds strict-versus-best-effort semantics to a transport. `AlerterOptions.onSkipped({ severity, title })` runs when a best-effort alert is skipped as unconfigured; a throw from it is caught and logged with `console.error`.
  - `alerter.isConfigured(): boolean`: true if the transport has any route.
  - `alerter.alert(a: Alert): Promise<void>`: throws `AlertDeliveryError('UNCONFIGURED', ...)` ("Alerting is not configured for severity ...") when the transport has no route for `a.severity`; otherwise awaits `transport.send` and propagates its error.
  - `alerter.alertBestEffort(a: Alert): Promise<AlertResult>`: resolves `{ sent: false }` when unconfigured for that severity. When sent, calls `transport.deliver` if it exists (result `{ sent: true, receipt }`), else `transport.send` (`{ sent: true }`). A genuine transport failure still throws.
  - `alerter.info|warn|error|critical(title, opts?): Promise<AlertResult>`: `alertBestEffort` with that severity; `opts` is `Omit<Alert, 'severity' | 'title'>`.

### Discord webhook transport

- `createDiscordTransport(options?: DiscordTransportOptions = {}): AlertTransport`: posts rich embeds to Discord incoming webhooks; config is read lazily on every call.
  - Options: `env` (default `process.env`), `webhookUrl`, `severityWebhookUrls`, `service`, `username`, `timeoutMs` (default `10000`), `totalTimeoutMs` (default none), `colors`, `retryOn429` (default `true`), `fetchImpl` (default global `fetch`), `onSent({ severity, title, webhookId })`, `onSkipped({ severity, title })`, `validateUrl(url)`.
  - Route per severity: `severityWebhookUrls[sev]` or `env.DISCORD_WEBHOOK_URL_<SEV>`, else `webhookUrl` or `env.DISCORD_WEBHOOK_URL`, else `env.DISCORD_ALERT_WEBHOOK`.
  - `isConfigured(severity?)`: with a severity, true iff it resolves to a route; without, true if any route exists.
  - `send` and `deliver` throw `AlertDeliveryError`: `UNCONFIGURED` (no route; `onSkipped` runs first), `TIMEOUT` (per-request or `totalTimeoutMs` deadline), `RATE_LIMITED` (429 after the retry, or a retry that cannot fit the deadline), `SERVER_ERROR` (status >= 500), `DESTINATION_REJECTED` (other non-2xx), `NETWORK`. Messages never contain the webhook URL. `validateUrl` runs before every POST and its rejection propagates unchanged.
  - `deliver` resolves an `AlertDeliveryReceipt`; a throwing `onSent` is caught and logged, never rejects a completed delivery.
- `redactWebhookUrl(text: unknown, url?: string): string`: replaces `url` and anything webhook-shaped with `<redacted-webhook-url>`; coerces non-strings, never throws.

### Discord DM transport

- `createDiscordDmTransport(options?: DiscordDmTransportOptions = {}): AlertTransport`: opens a DM channel with a fixed user via the Discord REST API (`https://discord.com/api/v10`) and posts the embed. No per-severity routing; configured means a token and a user id both resolve.
  - Options: `env` (default `process.env`), `botToken` (else `DISCORD_BOT_TOKEN`), `userId` (else `DISCORD_ALERT_DM_USER_ID`), `service` (else `DISCORD_ALERT_SERVICE`), `fetchImpl`, `timeoutMs` (default `5000` per HTTP call), `deadlineMs` (default `8000` for the whole delivery).
  - Throws `AlertDeliveryError`: `UNCONFIGURED` ("Discord DM transport is not configured (missing bot token or recipient user id)"), `TIMEOUT`, `NETWORK`, `RATE_LIMITED` (including Discord codes 40003 and 40004, which are never retried locally), `SERVER_ERROR`, `DESTINATION_REJECTED`.
- `redactBotToken(text: unknown, token?: string): string`: replaces `token` and `Bot <token>` shapes with `<redacted-bot-token>`.

### Fallback composite

- `createFallbackTransport(transports: FallbackTransportChild[], options?: FallbackTransportOptions): AlertTransport`: tries each child configured for the alert's severity in order and stops at the first delivery. `isConfigured(severity?)` is true iff any child is. The receipt carries `route` (winning label; index when unlabeled), `attempts` (children invoked) and `attemptedRoutes` when any earlier child was skipped or failed.
  - `options.onDegraded(info: DegradedInfo)` runs when the first configured child did not deliver; a sync or async throw is contained and logged with a fixed message.
  - Throws `AlertDeliveryError('UNCONFIGURED')` ("No fallback route is configured for severity ...") when no child is configured, else `AggregateAlertDeliveryError` when all configured children fail.
- `class AggregateAlertDeliveryError extends AlertDeliveryError`: `code` is `ALL_ROUTES_FAILED`, `outcomes: AttemptedRouteOutcome[]`, `retryable` true iff any child failure was retryable.
- `class AlertDeliveryError extends Error`: `new AlertDeliveryError(code, retryable, destinationId?, retryAfterMs?, message = code)`; fields `code`, `retryable`, `destinationId`, `retryAfterMs`.

### Suppression (pure)

- `initialSuppressionState(): SuppressionState`: `{ notif: 'healthy', failStreak: 0, recoverStreak: 0, lastAlertAtMs: 0, lastAlertedStatus: null }`.
- `stepCheck(prev: SuppressionState | undefined, result: SuppressionCheckResult, opts: SuppressionOptions): SuppressionStep`: advances one check by one observation and returns `{ next, alert? }`. `ok`/`warn`/`crit` drive debounce (`failAfterRuns`), recovery (`recoverAfterRuns`), warn-to-crit escalation and reminders (`reAlertAfterMinutes`, `0` disables); `unknown` holds state and streaks. Port of deploy-kit `monitor.js` `stepCheck`. Never throws.
- `unsentAlertState(prev, next): SuppressionState`: the state to persist when `stepCheck` produced an alert that was not delivered, so the same alert fires on the next run.

### Deploy-kit bridge

- `parseDeployMonitorEvent(json: string): ParseDeployMonitorEventResult`: never throws; returns `{ ok: true, event }` or `{ ok: false, error }` (for example `invalid JSON: ...`, `eventId must be a string`, `alerts[0].kind must be one of alert, escalation, reminder, recovery`). `status` is validated only as a string.
- `severityFromDeployStatus(status, kind): Severity`: `crit` to `critical`, `warn` to `warn`, `ok` to `info`, anything else to `critical`.
- `alertsFromDeployEvent(event: DeployMonitorEvent): Alert[]`: one `Alert` per contained alert, `service: 'deploy-kit'`, with `eventId`, `host`, `createdAtMs`, `alertId`, `kind`, `status` in `fields`.

### Types

- `Severity`: `'info' | 'warn' | 'error' | 'critical'`.
- `Alert`: `{ severity, title, message?, fields?, service?, timestamp? }`.
- `AlertResult`: `{ sent, receipt? }`.
- `AlertTransport`: `isConfigured(severity?)`, `send(alert)`, optional `deliver(alert)`; `send` must throw on any failure.
- `AlertDeliveryReceipt`: `{ destinationId?, attempts, route?, attemptedRoutes? }`.
- `AlertDeliveryFailureCode`: `UNCONFIGURED | DESTINATION_REJECTED | RATE_LIMITED | TIMEOUT | NETWORK | SERVER_ERROR | ALL_ROUTES_FAILED`.
- `AttemptedRouteOutcome`: `{ label, outcome: 'skipped' | 'failed', code?, retryable?, destinationId? }`.
- `Alerter`, `AlerterOptions`: the alerter and its options.
- `DiscordTransportOptions`, `DiscordDmTransportOptions`: transport options listed above.
- `FallbackTransportEntry` (`{ transport, label? }`), `FallbackTransportChild` (a transport or an entry), `FallbackTransportOptions`, `DegradedInfo` (`{ severity, title, wonBy?, attemptedRoutes }`).
- `SuppressionStatus` (`ok | warn | crit | unknown`), `NotificationPhase` (`healthy | alerted`), `SuppressionAlertKind` (`alert | recovery | escalation | reminder`), `SuppressionCheckResult`, `SuppressionState`, `SuppressionOptions`, `SuppressionAlert`, `SuppressionStep`.
- `DeployMonitorEvent`, `DeployMonitorAlert`, `DeployMonitorStatus`, `DeployMonitorKind`, `ParseDeployMonitorEventResult`.

## Bridging deploy-kit monitor events

deploy-kit's monitor delivers a batched event as JSON on stdin to a
host-configured command:

```json
{
  "eventId": "evt-abc",
  "createdAtMs": 1700000000123,
  "host": "api-02.prod",
  "alerts": [
    { "id": "a1", "kind": "escalation", "status": "crit", "message": "service down" },
    { "id": "a2", "kind": "reminder", "status": "warn", "message": "still degraded" }
  ]
}
```

`deploy-events.ts` gives a typed bridge from that shape to alert-kit's
`Alert`, so consumers stop hand-mapping deploy-kit's `status`/`kind` enum
themselves:

```ts
import { createReadStream } from 'node:fs';
import { createDiscordTransport, createAlerter, parseDeployMonitorEvent, alertsFromDeployEvent } from '@andrewpopov/alert-kit';

const alerter = createAlerter(createDiscordTransport({ service: 'deploy-kit' }));

async function readStdin(): Promise<string> {
  const chunks: Buffer[] = [];
  for await (const chunk of process.stdin) chunks.push(chunk as Buffer);
  return Buffer.concat(chunks).toString('utf8');
}

async function main() {
  const raw = await readStdin();
  const result = parseDeployMonitorEvent(raw);
  if (!result.ok) {
    console.error('deploy-kit monitor: malformed event', result.error);
    process.exitCode = 1;
    return;
  }

  for (const alert of alertsFromDeployEvent(result.event)) {
    await alerter.alertBestEffort(alert);
  }
}

main();
```

Mapping table (`severityFromDeployStatus`):

| deploy-kit `status` | deploy-kit `kind` | alert-kit `Severity` |
|---|---|---|
| `crit` | any | `critical` |
| `warn` | any | `warn` |
| `ok` | any (including `recovery`) | `info` |
| anything else | any | `critical` (fail closed) |

**Fail-closed rule:** an unrecognized `status` value is never silently
downgraded or dropped — it maps to `'critical'`, and the raw value is
preserved in the mapped `Alert.message` (as `unknownStatus=...`) so it's
visible in the alert itself, not just in a log a human might miss.

## Verify locally

```bash
npm ci
npm run verify
npm audit --omit=dev --audit-level=high
```

### The transport seam

`AlertTransport` is `{ isConfigured(), send(alert) }`. `send` MUST throw on
any failure to deliver — including "no route for this severity" — so
`Alerter` can decide strict-vs-best-effort in one place regardless of which
transport is plugged in. Inject a fake `AlertTransport` (or a fake
`fetchImpl` into `createDiscordTransport`) in tests; never hit the network.

## Standards

See `agent_brain/knowledge/shared-package-standards.md` for the shared package standards.

## Project policies

See [Contributing](./CONTRIBUTING.md), [Support](./SUPPORT.md), and the
[Security Policy](./SECURITY.md). This package is licensed under [MIT](./LICENSE).

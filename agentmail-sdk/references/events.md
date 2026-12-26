# Events

Event types and payload shapes shared by webhooks and WebSockets. Read it when choosing event types, handling a payload, or parsing raw webhook JSON. For delivery, see [webhooks.md](webhooks.md) and [websockets.md](websockets.md).

## Contents

- [Envelope](#envelope)
- [Event types](#event-types)
- [Content rules](#content-rules)
- [Omitted bodies](#omitted-bodies)
- [Example payload](#example-payload)
- [Parsing webhook JSON](#parsing-webhook-json)

## Envelope

Every event has `type`, `event_type` and `event_id`, plus the payload key from the table below.

- **`type` is always `"event"`.** The event name is in `event_type`.
- **Raw webhook JSON is snake_case in both languages**: `event.event_type`, `event.message.message_id`. Only objects parsed by the TypeScript SDK (WebSocket events included) are camelCase: `event.eventType`.
- **Python: check `event.event_type`, not only the class.** `MessageReceivedEvent` covers all four `message.received*` values, and over WebSockets an event the installed SDK cannot match is also built as `MessageReceivedEvent`, with `message` set to `None`.
- **`event_id` is the deduplication key.** It is the same on every retry and on every webhook or WebSocket subscription that receives the event. Treat it as opaque.

## Event types

Class names are the same in both SDKs: Python `from agentmail import MessageReceivedEvent`, TypeScript `AgentMail.MessageReceivedEvent`.

| `event_type` | Payload key | Class or type | Requires |
|---|---|---|---|
| `message.received` | `message`, `thread` | `MessageReceivedEvent` | |
| `message.received.spam` | `message`, `thread` | `MessageReceivedEvent` | `label_spam_read` |
| `message.received.blocked` | `message`, `thread` | `MessageReceivedEvent` | `label_blocked_read` |
| `message.received.unauthenticated` | `message`, `thread` | `MessageReceivedEvent` | `label_unauthenticated_read` |
| `message.sent` | `send` | `MessageSentEvent` | |
| `message.delivered` | `delivery` | `MessageDeliveredEvent` | |
| `message.bounced` | `bounce` | `MessageBouncedEvent` | |
| `message.complained` | `complaint` | `MessageComplainedEvent` | |
| `message.rejected` | `reject` | `MessageRejectedEvent` | |
| `message.opened` | `open` | `MessageOpenedEvent` | Open tracking |
| `message.security.completed` (Monitor mode) | `message` | `MessageSecurityCompletedEvent` | [Agent Armor (Labs)](labs.md#agent-armor), `message_read` |
| `message.security.review` (held in Hold mode) | `message` | `MessageSecurityReviewEvent` | Agent Armor (Labs), `message_read` |
| `message.security.override` (held message released) | `message` | `MessageSecurityOverrideEvent` | Agent Armor (Labs), `message_read` |
| `domain.verified` | `domain` | `DomainVerifiedEvent` | |
| `calendar.event.created` | `inbox_id`, `calendar_event` | `CalendarEventCreatedEvent` | `calendar_event_read` |
| `calendar.event.updated` | `inbox_id`, `calendar_event`, `previous` (optional) | `CalendarEventUpdatedEvent` | `calendar_event_read` |
| `calendar.event.deleted` | `inbox_id`, `calendar_event` | `CalendarEventDeletedEvent` | `calendar_event_read` |
| `calendar.event.responded` | `inbox_id`, `calendar_event` | `CalendarEventRespondedEvent` | `calendar_event_read` |
| `calendar.event.starting` | `inbox_id`, `calendar_event`, `scheduled_at` | `CalendarEventStartingEvent` | `calendar_event_read` |
| `calendar.event.ending` | `inbox_id`, `calendar_event`, `scheduled_at` | `CalendarEventEndingEvent` | `calendar_event_read` |

- **Naming a restricted type without its [permission](admin.md#api-keys-and-permissions)** returns `403` when creating a webhook and fails the subscribe on a WebSocket.
- `message.delivered` means the recipient's server accepted the message. It is not proof of inbox placement.
- `message.opened` is sent once, for the first open. It needs `track_opens` on the message, a custom domain with tracking set up, and an HTML body.
- **`message.security.completed` is sent only for `complete` results.** No security event is sent for mail labeled `spam`, `blocked`, `unauthenticated` or `trash`, so do not wait for one indefinitely.
- Cancelling dates of a recurring series sends `calendar.event.updated`, not `deleted`, and without `previous`.
- Calendar and Agent Armor are available in the US region only.
- **`label.added` and `label.removed` are never pushed**, by WebSocket or webhook. Read them with `client.inboxes.events.list(inbox_id)`.

## Content rules

- **Only the four `message.received*` types carry message content and `thread`.** Every other `message.*` event has IDs and metadata: call `client.inboxes.messages.get` for the message. Security events have no `thread_id` either.
- **`bounce.recipients` is a list of objects** `{address, status}`. **`complaint.recipients` is a list of strings**, as in `send` and `delivery`. `reject` has a `reason` and no recipients.
- **Spam, blocked and unauthenticated mail arrives only under its own event type**, never also as `message.received`. Subscribe to those types by name if you need that mail.
- Mail dropped because it failed DMARC under the sender's `quarantine` or `reject` policy, with no trusted forwarder's ARC seal vouching for it, sends no event.
- Mail held by Agent Armor sends no `message.received` until it is released. Then `message.received` and `message.security.override` can arrive in either order.
- When a calendar invitation in the email was applied to the inbox's calendar, `message.calendar_event_id` is usually set. It can be absent if the invitation was not imported or took over 20 seconds.
- `attachments` holds metadata only. Download the content through the API.

## Omitted bodies

- **Webhook:** omitted when `text`, `html`, `extracted_text` and `extracted_html` together are over 64 KiB. Base64 images inside the HTML count.
- **WebSocket:** the same, and also when the serialized event would be over 30 KiB.
- All four fields are then absent, and `body_url` is set: a pre-signed URL that returns a JSON object with those fields. It expires one hour after the event was built (`body_expires_at`). `client.inboxes.messages.get` always has the body.

**Test for `body_url`, not for a missing `text`**, because HTML-only mail can have no `text` or `preview` either:

```python
from agentmail import AgentMail, MessageReceivedEvent


def read_body(client: AgentMail, event: MessageReceivedEvent) -> str:
    received = event.message
    if received.body_url:
        full = client.inboxes.messages.get(received.inbox_id, received.message_id)
        return full.extracted_text or full.text or full.extracted_html or full.html or ""
    return received.extracted_text or received.text or received.extracted_html or received.html or ""
```

## Example payload

A `message.received` webhook body, shortened:

```json
{
  "type": "event",
  "event_type": "message.received",
  "event_id": "c81e728d9d4c2f636f067f89cc14862c",
  "message": {
    "inbox_id": "agent@agentmail.to", "thread_id": "thd_123", "message_id": "<abc123@example.com>",
    "labels": ["received"], "timestamp": "2026-10-27T10:00:00Z",
    "from": "Jane Doe <jane@example.com>", "to": ["Agent <agent@agentmail.to>"],
    "subject": "Question about my account",
    "text": "Hi, I have a question...", "extracted_text": "Hi, I have a question...",
    "attachments": [{ "attachment_id": "att_123", "filename": "document.pdf", "size": 123456, "content_type": "application/pdf" }]
  },
  "thread": { "thread_id": "thd_123", "senders": ["Jane Doe <jane@example.com>"], "message_count": 1 }
}
```

**The sender key is `from`, a string.** `from_` is only the Python SDK attribute.

## Parsing webhook JSON

[Verify the signature](webhooks.md#verifying-signatures) first, then pick the class by `event_type`. In Python, use `MessageReceivedEvent(**payload)`: it accepts unknown keys. In TypeScript:

```typescript
import { serialization } from "agentmail";

function handle(raw: string): void {
  const payload = JSON.parse(raw);
  if (payload.event_type === "message.received") {
    const event = serialization.events.MessageReceivedEvent.parseOrThrow(payload, {
      unrecognizedObjectKeys: "passthrough",
    });
    console.log(event.message.from, event.message.subject);
  }
}
```

**Always pass `unrecognizedObjectKeys: "passthrough"`.** Without it `parseOrThrow` throws on any key the installed SDK does not know, so a new API field breaks your handler.

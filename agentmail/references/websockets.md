# WebSockets

Use WebSockets for low-latency events without exposing a public webhook endpoint. Reconnect, resubscribe, and make event processing idempotent.

## TypeScript

Current event objects use `type: "event"`; the API event name is in `eventType`.

```typescript
import { AgentMailClient } from "agentmail";

const client = new AgentMailClient({
  apiKey: process.env.AGENTMAIL_API_KEY,
});
const socket = await client.websockets.connect();

// connect() resolves once the socket is open, so subscribe right away.
// An "open" handler added here would miss the first connection.
socket.sendSubscribe({
  type: "subscribe",
  inboxIds: ["agent@agentmail.to"],
  eventTypes: ["message.received"],
});

socket.on("message", (event) => {
  if (event.type === "subscribed") {
    console.log("Subscribed", event.inboxIds);
  } else if (event.type === "event" && event.eventType === "message.received") {
    console.log(event.message.subject);
  }
});
```

Do not compare `event.type` to `message.received`; that is an API event name, not the envelope discriminator.

## Python

Use generated event classes, and inspect `event.event_type` when distinguishing received-message variants. For async code, use `AsyncAgentMail` and `async with` / `async for` — see [python.md](python.md#async-client).

```python
from agentmail import AgentMail, MessageReceivedEvent, Subscribe, Subscribed

client = AgentMail()

with client.websockets.connect() as socket:
    socket.send_subscribe(
        Subscribe(
            inbox_ids=["agent@agentmail.to"],
            event_types=["message.received"],
        )
    )

    for event in socket:
        if isinstance(event, Subscribed):
            print("Subscribed", event.inbox_ids)
        elif isinstance(event, MessageReceivedEvent):
            print(event.event_type, event.message.subject)
```

Explicitly subscribe to `message.received.spam`, `message.received.blocked`, or `message.received.unauthenticated` only when the credential has the required label permissions and the application intentionally processes those messages.

## Event types

| Event | Python class | TypeScript type |
|---|---|---|
| Subscription confirmed | `Subscribed` | `AgentMail.Subscribed` |
| New email received | `MessageReceivedEvent` | `AgentMail.MessageReceivedEvent` |
| Email sent | `MessageSentEvent` | `AgentMail.MessageSentEvent` |
| Email delivered | `MessageDeliveredEvent` | `AgentMail.MessageDeliveredEvent` |
| Email bounced | `MessageBouncedEvent` | `AgentMail.MessageBouncedEvent` |
| Spam complaint | `MessageComplainedEvent` | `AgentMail.MessageComplainedEvent` |
| Email rejected | `MessageRejectedEvent` | `AgentMail.MessageRejectedEvent` |
| Domain verified | `DomainVerifiedEvent` | `AgentMail.DomainVerifiedEvent` |

## Reconnection

The TypeScript SDK reconnects and re-subscribes on its own. The Python SDK does not: reconnect with backoff and resubscribe on every connection. A clean close ends the loop without an exception, so wait before reconnecting in that case too.

```python
import time

from agentmail import Subscribe
from agentmail.core.api_error import ApiError
from websockets.exceptions import InvalidStatus

backoff = 1
while True:
    try:
        with client.websockets.connect() as socket:
            socket.send_subscribe(Subscribe(inbox_ids=["agent@agentmail.to"]))
            for event in socket:
                backoff = 1  # reset once events are flowing
                ...
    except (ApiError, InvalidStatus) as exc:
        status = exc.status_code if isinstance(exc, ApiError) else exc.response.status_code
        if status in (401, 403):
            raise  # a retry with the same key will not help
    except Exception:
        pass  # dropped connection or network failure
    time.sleep(backoff)  # also after a clean close, which raises nothing
    backoff = min(backoff * 2, 60)
```

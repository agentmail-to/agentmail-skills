# WebSockets

Receiving events over an open connection, without a public URL. Read it when writing a long-running process that needs low latency. Event names and payload shapes are in [events.md](events.md). For code that starts and stops, use a [polling webhook](webhooks.md#polling-webhooks) instead.

## Contents

- [TypeScript](#typescript)
- [Python](#python)
- [Python reconnect loop](#python-reconnect-loop)
- [Python handler style](#python-handler-style)
- [Subscription filters](#subscription-filters)
- [Error messages](#error-messages)
- [Missed events](#missed-events)

## TypeScript

```typescript
const socket = await client.websockets.connect();

socket.on("message", (event) => {
  if (event.type === "subscribed") {
    console.log("subscribed", event.inboxIds);
  } else if (event.type === "error") {
    console.error(event.name, event.message);
  } else if (event.eventType === "message.received") {
    console.log(event.eventId, event.message.subject);
  }
});
socket.on("error", (error) => console.error(error.message));

socket.sendSubscribe({ type: "subscribe", inboxIds: ["agent@agentmail.to"], eventTypes: ["message.received"] });
```

- **Subscribe right after `await connect()`, not inside `socket.on("open")`.** `connect()` resolves once the socket is already open, so an `open` handler added afterwards does not fire for the first connection and the subscribe is never sent.
- **`on` keeps one handler per event name.** A second `socket.on("message", ...)` replaces the first.
- **The SDK reconnects and re-subscribes on its own**, with jittered backoff up to 60 s. Do not add your own reconnect loop, and do not subscribe again on `open`.
- Reconnecting stops on `socket.close()`, on the `abortSignal` passed to `connect`, or when the server refuses the handshake with 401, 402 or 403, which is reported to the `error` handler. A 403 can also mean the organization is at its WebSocket connection limit.
- **A refused first connection rejects `connect()`** with an event object that has a `message` but is not an `Error` instance. The SDK does not retry it.
- An event the installed SDK does not recognize reaches the handler as raw snake_case JSON, with `eventType` undefined. Ignore events you do not match.

## Python

```python
from agentmail import Error, MessageReceivedEvent, Subscribe, Subscribed

with client.websockets.connect() as socket:
    socket.send_subscribe(Subscribe(inbox_ids=["agent@agentmail.to"], event_types=["message.received"]))
    for event in socket:
        if isinstance(event, Subscribed):
            print("subscribed", event.inbox_ids)
        elif isinstance(event, Error):
            raise RuntimeError(f"{event.name}: {event.message}")
        elif isinstance(event, MessageReceivedEvent) and event.event_type == "message.received":
            print(event.event_id, event.message.subject)
```

With `AsyncAgentMail` as `client`:

```python
from agentmail import Error, MessageReceivedEvent, Subscribe

async with client.websockets.connect() as socket:
    await socket.send_subscribe(Subscribe(inbox_ids=["agent@agentmail.to"], event_types=["message.received"]))
    async for event in socket:
        if isinstance(event, Error):
            raise RuntimeError(f"{event.name}: {event.message}")
        if isinstance(event, MessageReceivedEvent) and event.event_type == "message.received":
            print(event.event_id, event.message.subject)
```

- `connect()` is a context manager: use `with` or `async with`, and do not await it.
- **Check `event.event_type` as well as the class.** All four `message.received*` types use `MessageReceivedEvent`, and so does any event the installed SDK cannot match, with `message` set to `None`.
- Do not pass `api_key` to `connect()`: that puts the key in the URL. The client already sends it in a header.

## Python reconnect loop

**The Python SDK does not reconnect.** A clean close by the server ends the `for` loop with no exception, so the loop must also wait after a normal exit.

```python
import random
import time

from agentmail import Error, MessageReceivedEvent, Subscribe
from agentmail.core.api_error import ApiError
from websockets.exceptions import InvalidStatus, WebSocketException

delay = 1.0
while True:
    started = time.monotonic()
    try:
        with client.websockets.connect() as socket:
            socket.send_subscribe(Subscribe(inbox_ids=["agent@agentmail.to"], event_types=["message.received"]))
            for event in socket:
                if isinstance(event, Error):
                    raise RuntimeError(f"{event.name}: {event.message}")
                if isinstance(event, MessageReceivedEvent) and event.event_type == "message.received":
                    print(event.event_id, event.message.subject)
    except (ApiError, InvalidStatus) as exc:
        status = exc.status_code if isinstance(exc, ApiError) else exc.response.status_code
        if status in (401, 403):
            raise  # Bad key, or (403) the organization is at its WebSocket connection limit.
    except (OSError, WebSocketException):
        pass  # Dropped connection or network failure.

    if time.monotonic() - started > 60:
        delay = 1.0  # The connection was healthy, so start the backoff over.
    time.sleep(random.uniform(delay / 2, delay))
    delay = min(delay * 2, 60.0)
```

- **Catch both `ApiError` and `InvalidStatus` for a refused handshake.** The async client raises `ApiError`, but the sync client raises `websockets.exceptions.InvalidStatus`. Code that catches only `ApiError` treats a bad key as a network failure and retries it forever.
- **Catch `ApiError` and `OSError` from your own handler code inside the `for` loop.** Otherwise this loop treats them as connection failures and the event is lost.

## Python handler style

```python
from agentmail import Subscribe
from agentmail.core.events import EventType

with client.websockets.connect() as socket:
    socket.on(EventType.MESSAGE, lambda event: print(event))
    socket.on(EventType.ERROR, lambda exc: print("error", exc))  # Drops arrive here, not raised.
    socket.send_subscribe(Subscribe(inbox_ids=["agent@agentmail.to"]))
    socket.start_listening()  # Blocks until the connection closes.
```

- **Import `EventType` from `agentmail.core.events`.** `agentmail.EventType` is a different thing: the type of webhook event names. Handlers fire only while `start_listening()` runs. With `AsyncAgentMail`, await it.

## Subscription filters

- **No `inbox_ids` or `pod_ids`:** everything the API key can reach.
- **No `event_types`:** every type except calendar events, which arrive only if you name them. Spam, blocked and unauthenticated mail is included only if the key had the matching label permission when the connection opened.
- **Naming a restricted type without its permission makes the subscribe fail.** See the [permissions](events.md#event-types).
- **A new subscribe replaces the event types of earlier ones** for the same inboxes or pods on that connection. List every type you want each time.

## Error messages

The server can send a message with `type: "error"`, `name` and `message`. It arrives with the events, not as an exception and not in the TypeScript `error` handler, so handle it or the failure goes unnoticed. The class is `agentmail.Error` in Python (not an exception class) and `AgentMail.Error_` in TypeScript (trailing underscore).

## Missed events

- **Events sent while you are disconnected are not replayed**, including during an automatic TypeScript reconnect.
- Catch up each time the `subscribed` message arrives: list messages with `after` set to the last timestamp you processed and `ascending` set to true, as in [Catching up after an outage](webhooks.md#catching-up-after-an-outage). With Agent Armor (Labs) in Hold mode, skip messages labeled `agent-armor-held`: listing returns them before release.
- New events already arrive live while you catch up, so deduplicate events on `event_id`, and listed messages on `inbox_id` plus `message_id`.
- Bodies are omitted sooner than on webhooks. See [Omitted bodies](events.md#omitted-bodies).

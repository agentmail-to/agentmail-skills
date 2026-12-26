# Python SDK

Mail core for `agentmail` in Python (3.10+): client, inboxes, messages, threads, drafts, attachments, errors, pods. Read it before writing Python that calls AgentMail.

## Contents

[Client](#client), [Inboxes](#inboxes), [Send, reply, forward](#send-reply-forward), [Read messages](#read-messages), [Labels](#labels), [Threads](#threads), [Drafts](#drafts), [Download attachments](#download-attachments), [Pagination](#pagination), [Errors and retries](#errors-and-retries), [Pods](#pods)

## Client

```python
import os
from agentmail import AgentMail, AgentMailEnvironment

client = AgentMail(api_key=os.environ["AGENTMAIL_API_KEY"], timeout=20.0)
eu_client = AgentMail(api_key=os.environ["AGENTMAIL_EU_API_KEY"], environment=AgentMailEnvironment.EU_PROD)
page = client.inboxes.list(request_options={"max_retries": 0, "timeout_in_seconds": 5})
```

- **`AgentMail()` reads `AGENTMAIL_API_KEY` when the package is imported**, not when you construct the client. A `load_dotenv()` after `from agentmail import AgentMail` has no effect: load the environment first, or pass `api_key=` as above. A missing key does not raise: requests fail with an API error.
- **EU keys (`am_eu_...`) are not routed automatically.** Without `EU_PROD` they go to the US host.
- Async: `AsyncAgentMail` has the same options and methods, with `await`.

## Inboxes

```python
from agentmail.inboxes import CreateInboxRequest

inbox = client.inboxes.create(request=CreateInboxRequest(username="support", client_id="support-v1"))
client.inboxes.update(inbox.inbox_id, display_name="Customer Support")
```

- **`inboxes.create` takes only `request=`.** `inboxes.create(username=...)` raises `TypeError`. `CreateInboxRequest` is not exported from top-level `agentmail`.
- `username` is random if omitted. `domain` defaults to `agentmail.to`; any other must be verified first. A repeated `client_id` returns the existing inbox.
- **Store `inbox_id`, display `email`.** `inbox_id` is the address at creation and never changes; `email` is the current sending address. There is no `.id`.
- **On update methods an omitted argument is unchanged, and `None` clears only nullable fields:** `signature`, `metadata` and `deactivate_at` on inboxes; recipients, subject, bodies and `send_at` on drafts. `email`, `display_name` and `status` cannot be cleared.
- **`delete` is asynchronous.** Until cleanup finishes, requests for the inbox return 409 `resource_deleting`; then 404, and the address is free. Poll `inboxes.get` with `request_options={"max_retries": 0}` until `NotFoundError` (the SDK otherwise retries each 409). An inbox that still has its own API keys returns 409 `cannot_delete`: revoke them first.
- Aliases, deactivation, signatures, metadata, allow/block lists and forwarding: [inbox-settings.md](inbox-settings.md).

## Send, reply, forward

```python
import base64
import hashlib
from pathlib import Path
from agentmail import SendAttachment

pdf = base64.b64encode(Path("invoice.pdf").read_bytes()).decode()
sent = client.inboxes.messages.send(
    inbox_id,
    to="customer@example.com",  # string or list; same for cc, bcc, reply_to
    subject="Your invoice",
    text="Invoice attached.", html="<p>Invoice attached.</p>",
    attachments=[
        SendAttachment(filename="invoice.pdf", content_type="application/pdf", content=pdf),
        SendAttachment(filename="terms.pdf", url="https://example.com/terms.pdf"),
    ],
    idempotency_key="invoice-1234",
)
reply_key = hashlib.sha256(f"{inbox_id}:{message_id}".encode()).hexdigest()
client.inboxes.messages.reply(inbox_id, message_id, text="Thanks, on it.", idempotency_key=reply_key)
```

- `message_id` looks like `<abc123@agentmail.to>`. Pass it back unchanged, angle brackets included.
- **`reply` and `reply_all` have no `subject`** (`TypeError`): it is derived from the original message. `reply_all` also has no `to`, `cc` or `bcc`. No send call has a `from` parameter: mail goes out from the inbox's `email`.
- **At most 50 recipients** per send or reply, `to`, `cc` and `bcc` combined.
- **Set `idempotency_key` on every send**, because the SDK retries 5xx by itself. It is a keyword argument of the method. The same key with the same request returns the original IDs and sends nothing. The same key with a different request is a 409, so on retry resend the stored body, not newly generated text. Keys are organization-wide, expire 24 hours after the send completes, and cannot contain a raw message ID: hash it, as above.
- **Attachments take `content` (base64) or `url`.** With `content`, the whole request is limited to 6 MB including base64 overhead (over it: 413), so use `url` for larger files. The URL must be fetchable without headers or cookies, or the send fails with 403 `message_rejected`.
- `track_opens=True` needs a custom domain with verified open tracking (otherwise 422) and an `html` body.
- **`messages.send` is always immediate.** To schedule, use a [draft](#drafts).

## Read messages

```python
import datetime

since = datetime.datetime.now(datetime.timezone.utc) - datetime.timedelta(days=1)
page = client.inboxes.messages.list(inbox_id, labels=["unread"], after=since, from_=["@example.com"])
for item in page.messages:
    msg = client.inboxes.messages.get(inbox_id, item.message_id)
    print(msg.from_, msg.subject, msg.extracted_text or msg.text or msg.extracted_html or msg.html)
```

- **`list`, `search` and `batch_get` return no bodies.** Call `get` for them. There is no `client.messages`: for all inboxes, use `client.threads`.
- **Body fallback order:** `extracted_text`, then `text`, then `extracted_html`, then `html`. The extracted fields drop quoted history. On forwarded mail, extraction can drop the forwarded content, so skip them there.
- **The sender is `from_`**, both as the filter and as the message attribute.
- **`before` and `after` must be `datetime`**; a string raises `AttributeError`. Use timezone-aware values: a naive one is read as local time.
- **Spam, blocked, unauthenticated and trashed mail is hidden** unless you pass the matching `include_*` and the key has the matching `label_*_read` permission. `search` never returns it.
- **`get_raw` returns JSON, not MIME.** Fetch its `download_url` for the raw source.

## Labels

```python
client.inboxes.messages.update(inbox_id, message_id, add_labels=["processed"], remove_labels=["unread"])
```

- **AgentMail adds `unread` to every received message.** Remove it once handled and it works as a processing queue.
- `batch_get` takes at most 500 IDs and `batch_update` at most 50. Both silently omit missing IDs.

## Threads

```python
latest = client.threads.get(thread_id).messages[-1]  # first page holds the newest messages
```

- Same methods at three levels, including `search`: `client.threads`, `client.inboxes.threads` (`inbox_id` first) and `client.pods.threads` (`pod_id` first).
- **Filter names differ from messages:** `senders` and `recipients`, not `from_` and `to`.
- **`get` is paginated, newest page first.** Within a page, messages run oldest to newest. For the full history, loop as in [Pagination](#pagination) and put each older page in front: `history = page.messages + history`. Messages here include bodies.
- `last_message_id` on a list item is the ID to reply to without fetching the thread. It can be a message you sent.
- `update` takes label lists only and changes every message in the thread; 422 for threads of 100 or more messages.
- `messages.delete` and `threads.delete` are permanent. For a soft delete, add the `trash` label instead.

## Drafts

```python
import datetime

to = ["customer@example.com"]  # lists only, unlike messages.send
draft = client.inboxes.drafts.create(inbox_id, to=to, subject="Pending approval", text="Draft content")
client.inboxes.drafts.send(inbox_id, draft.draft_id, idempotency_key="draft-1234-send")

send_at = datetime.datetime.now(datetime.timezone.utc) + datetime.timedelta(hours=2)
scheduled = client.inboxes.drafts.create(inbox_id, to=to, text="Reminder", send_at=send_at)
client.inboxes.drafts.update(inbox_id, scheduled.draft_id, send_at=None)  # unschedule, keep the draft
```

- **`to`, `cc`, `bcc` and `reply_to` must be lists.** The SDK sends a bare string without complaint, but the API does not define it.
- Reply draft: `in_reply_to=message_id`, plus `reply_all=True` (then no `to`, `cc`, `bcc`). Forward draft: `forward_of=message_id` with your own recipients. The kind cannot change after creation.
- **Sending deletes the draft.** If a scheduled send fails, the draft stays with `send_status` `failed`: set a new `send_at` to retry.

## Download attachments

```python
import httpx

for a in message.attachments or []:
    att = client.inboxes.messages.get_attachment(inbox_id, message.message_id, a.attachment_id)
    data = httpx.get(att.download_url, follow_redirects=True).raise_for_status().content
    text = httpx.get(att.text_url).raise_for_status().text if att.text_url else None
```

- **`get_attachment` returns a signed URL, not bytes.** `download_url` needs no API key and expires at `expires_at`. Store the bytes or the `attachment_id`, never the URL. `text_url` can be missing right after the message arrives. The signed URL is served from a CDN host rather than the API host, so an egress allowlist that contains only the API host will block the download.

## Pagination

```python
token = None
while True:
    page = client.inboxes.messages.list(inbox_id, limit=50, page_token=token)
    for item in page.messages:
        print(item.message_id)
    token = page.next_page_token
    if not token:
        break
```

- **Stop on a missing token, not on an empty page:** a page can be empty and still carry a token. `count` is this page's size, not a total.

## Errors and retries

```python
from agentmail import MessageRejectedError, NotFoundError
from agentmail.core.api_error import ApiError

try:
    client.inboxes.messages.send(inbox_id, to="user@example.com", text="Hi", request_options={"max_retries": 5})
except MessageRejectedError as e:
    print(e.body.code, e.body.message, e.body.fix)
except NotFoundError:
    print("no such inbox, or outside this key's scope")
except ApiError as e:
    code = e.body.get("code") if isinstance(e.body, dict) else getattr(e.body, "code", None)
    print(e.status_code, code)
```

- **`ApiError` is not exported from top-level `agentmail`.** The common typed classes are: `ValidationError` 400, `MessageRejectedError` 403 (sends), `NotFoundError` 404, `ConflictError` 409, `UnprocessableError` 422.
- **`e.body` is a model on typed errors and a plain `dict` on a bare `ApiError`.** Branch on `code`; `fix` says what to do.
- A typed class is raised only where the endpoint declares that status. 401, 5xx, general 429 and most 403s are a bare `ApiError`, so always catch it too. The exported `RateLimitError` is calendar-only.
- **Retries 408, 409, 429 and 5xx, twice by default**, honoring `Retry-After`. Override per call with `request_options={"max_retries": n}`.
- Timeouts and connection failures raise `httpx` exceptions (`httpx.TimeoutException`), not `ApiError`, and are not retried.

## Pods

```python
pod = client.pods.create(name="customer-acme", client_id="pod-acme-v1")
inbox = client.pods.inboxes.create(pod.pod_id, username="notifications", client_id="acme-notif-v1")
```

- **`client.pods.inboxes.create` takes flat keywords**, not `request=`. `client.threads.list` has no pod filter: use `client.pods.threads`. There is no `client.pods.messages`: read and send through `client.inboxes.messages` with the inbox ID.
- Deleting a pod has a required order: [admin.md](admin.md#deleting-a-pod).

# TypeScript SDK

Mail core for `agentmail` in TypeScript (Node 18+): client, inboxes, messages, threads, drafts, attachments, errors, pods. Read it before writing TypeScript or JavaScript that calls AgentMail.

## Contents

[Client](#client), [Inboxes](#inboxes), [Send, reply, forward](#send-reply-forward), [Read messages](#read-messages), [Labels](#labels), [Threads](#threads), [Drafts](#drafts), [Download attachments](#download-attachments), [Pagination](#pagination), [Errors and retries](#errors-and-retries), [Pods](#pods)

## Client

```typescript
import { AgentMailClient } from "agentmail";

const client = new AgentMailClient({ apiKey: process.env.AGENTMAIL_API_KEY, timeoutInSeconds: 20, maxRetries: 3 });
const page = await client.inboxes.list({}, { maxRetries: 0, timeoutInSeconds: 5 });
```

- **The class is `AgentMailClient`.** `AgentMail` is the namespace of types and errors (`AgentMail.Message`, `AgentMail.NotFoundError`); `new AgentMail()` throws.
- `new AgentMailClient()` reads `AGENTMAIL_API_KEY` at request time. A missing key throws `AgentMailError` on the first authenticated request.
- EU keys (`am_eu_...`) select the EU region automatically when neither `environment` nor `baseUrl` is set.
- **Argument order:** path parameters positionally, then one camelCase request object, then request options. Pass `{}` for the request object when you only need options.
- **Dates must be `Date` objects.** An ISO string throws `JsonError`, which is not an `AgentMailError`, before any request is made.

## Inboxes

```typescript
const created = await client.inboxes.create({ username: "support", clientId: "support-v1" });
await client.inboxes.update(created.inboxId, { displayName: "Customer Support" });
```

- `username` is random if omitted. `domain` defaults to `agentmail.to`; any other must be verified first. A repeated `clientId` returns the existing inbox.
- **Store `inboxId`, display `email`.** `inboxId` is the address at creation and never changes; `email` is the current sending address. There is no `.id`.
- **On update methods an omitted field is unchanged, and `null` clears only nullable fields:** `signature`, `metadata` and `deactivateAt` on inboxes; recipients, subject, bodies and `sendAt` on drafts. `email`, `displayName` and `status` cannot be cleared.
- **`delete` is asynchronous.** Until cleanup finishes, requests for the inbox return 409 `resource_deleting`; then 404, and the address is free. Poll `inboxes.get` until `statusCode` is 404. An inbox that still has its own API keys returns 409 `cannot_delete`: revoke them first.
- Aliases, deactivation, signatures, metadata, allow/block lists and forwarding: [inbox-settings.md](inbox-settings.md).

## Send, reply, forward

```typescript
import { createHash } from "node:crypto";
import { readFile } from "node:fs/promises";
import type { AgentMail } from "agentmail";

const attachments: AgentMail.SendAttachment[] = [
  { filename: "invoice.pdf", contentType: "application/pdf", content: await readFile("invoice.pdf", "base64") },
  { filename: "terms.pdf", url: "https://example.com/terms.pdf" },
];
const sent = await client.inboxes.messages.send(inboxId, {
  to: "customer@example.com", // string or array; same for cc, bcc, replyTo
  subject: "Your invoice",
  text: "Invoice attached.", html: "<p>Invoice attached.</p>",
  attachments,
}, { idempotencyKey: "invoice-1234" });
const replyKey = createHash("sha256").update(`${inboxId}:${messageId}`).digest("hex");
await client.inboxes.messages.reply(inboxId, messageId, { text: "Thanks, on it." }, { idempotencyKey: replyKey });
```

- **At most 50 recipients** per send or reply, `to`, `cc` and `bcc` combined.
- `messageId` looks like `<abc123@agentmail.to>`. Pass it back unchanged, angle brackets included.
- **`reply` and `replyAll` have no `subject`:** it is derived from the original message. `replyAll` also has no `to`, `cc` or `bcc`. No send call has a `from` parameter: mail goes out from the inbox's `email`.
- **Set `idempotencyKey` on every send**, because the SDK retries 5xx by itself. It is a request option (last argument), not a body field. The same key with the same request returns the original IDs and sends nothing. The same key with a different request is a 409, so on retry resend the stored body, not newly generated text. Keys are organization-wide, expire 24 hours after the send completes, and cannot contain a raw message ID: hash it, as above.
- **Attachments take `content` (base64) or `url`.** With `content`, the whole request is limited to 6 MB including base64 overhead (over it: 413), so use `url` for larger files. The URL must be fetchable without headers or cookies, or the send fails with 403 `message_rejected`.
- **`messages.send` is always immediate.** To schedule, use a [draft](#drafts). `trackOpens: true` needs a custom domain with verified open tracking (otherwise 422) and an `html` body.

## Read messages

```typescript
const since = new Date(Date.now() - 24 * 60 * 60 * 1000);
const page = await client.inboxes.messages.list(inboxId, { labels: ["unread"], after: since, from: ["@example.com"] });
for (const item of page.messages) {
  const msg = await client.inboxes.messages.get(inboxId, item.messageId);
  console.log(msg.from, msg.subject, msg.extractedText || msg.text || msg.extractedHtml || msg.html);
}
```

- **`list`, `search` and `batchGet` return no bodies.** Call `get` for them. There is no `client.messages`: for all inboxes, use `client.threads`. `batchGet` is typed as full `Message` objects, but the body fields are never populated.
- **Body fallback order:** `extractedText`, then `text`, then `extractedHtml`, then `html`. The extracted fields drop quoted history. On forwarded mail, extraction can drop the forwarded content, so skip them there.
- **Spam, blocked, unauthenticated and trashed mail is hidden** unless you pass the matching flag (`includeSpam`, `includeBlocked`, `includeUnauthenticated`, `includeTrash`) and the key has the matching `label_*_read` permission. `search` never returns it.
- **`getRaw` returns JSON, not MIME.** Fetch its `downloadUrl` for the raw source.

## Labels

```typescript
await client.inboxes.messages.update(inboxId, messageId, { addLabels: ["processed"], removeLabels: ["unread"] });
```

- **AgentMail adds `unread` to every received message.** Remove it once handled and it works as a processing queue.
- `batchGet` takes at most 500 IDs and `batchUpdate` at most 50. Both silently omit missing IDs.

## Threads

```typescript
const latest = (await client.threads.get(threadId)).messages.at(-1); // first page holds the newest messages
```

- Same methods at three levels, including `search`: `client.threads`, `client.inboxes.threads` (`inboxId` first) and `client.pods.threads` (`podId` first).
- **Filter names differ from messages:** `senders` and `recipients`, not `from` and `to`.
- **`get` is paginated, newest page first.** Within a page, messages run oldest to newest. For the full history, loop as in [Pagination](#pagination) and put each older page in front: `history = [...page.messages, ...history]`. Messages here include bodies.
- `lastMessageId` on a list item is the ID to reply to without fetching the thread. It can be a message you sent.
- `update` takes label arrays only and changes every message in the thread; 422 for threads of 100 or more messages.
- `messages.delete` and `threads.delete` are permanent. For a soft delete, add the `trash` label instead.

## Drafts

```typescript
const to = ["customer@example.com"]; // arrays only, unlike messages.send
const created = await client.inboxes.drafts.create(inboxId, { to, subject: "Pending approval", text: "Draft content" });
await client.inboxes.drafts.send(inboxId, created.draftId, {}, { idempotencyKey: "draft-1234-send" });
const sendAt = new Date(Date.now() + 2 * 60 * 60 * 1000);
const scheduled = await client.inboxes.drafts.create(inboxId, { to, text: "Reminder", sendAt });
await client.inboxes.drafts.update(inboxId, scheduled.draftId, { sendAt: null }); // unschedule, keep the draft
```

- **`drafts.send` needs its third argument**, `{}` at minimum. Without it the SDK throws `JsonError`, as it does when `to`, `cc`, `bcc` or `replyTo` is a string instead of an array.
- Reply draft: `inReplyTo: messageId`, plus `replyAll: true` (then no `to`, `cc`, `bcc`). Forward draft: `forwardOf: messageId` with your own recipients. The kind cannot change after creation.
- **Sending deletes the draft.** If a scheduled send fails, the draft stays with `sendStatus` `failed`: set a new `sendAt` to retry.

## Download attachments

```typescript
for (const a of message.attachments ?? []) {
  const att = await client.inboxes.messages.getAttachment(inboxId, message.messageId, a.attachmentId);
  const res = await fetch(att.downloadUrl);
  if (!res.ok) throw new Error(`Attachment download failed: ${res.status}`);
  const bytes = Buffer.from(await res.arrayBuffer());
  const text = att.textUrl ? await (await fetch(att.textUrl)).text() : undefined;
}
```

- **`getAttachment` returns a signed URL, not bytes.** `downloadUrl` needs no API key and expires at `expiresAt`. Store the bytes or the `attachmentId`, never the URL. `textUrl` can be missing right after the message arrives. The signed URL is served from a CDN host rather than the API host, so an egress allowlist that contains only the API host will block the download.

## Pagination

```typescript
import type { AgentMail } from "agentmail";

let pageToken: string | undefined;
do {
  const page: AgentMail.ListMessagesResponse = await client.inboxes.messages.list(inboxId, { limit: 50, pageToken });
  for (const item of page.messages) console.log(item.messageId);
  pageToken = page.nextPageToken;
} while (pageToken);
```

- **Stop on a missing token, not on an empty page:** a page can be empty and still carry a token. `count` is this page's size, not a total.

## Errors and retries

```typescript
import { AgentMail, AgentMailError, AgentMailTimeoutError } from "agentmail";

try {
  await client.inboxes.messages.send(inboxId, { to: "user@example.com", text: "Hi" }, { maxRetries: 5 });
} catch (err) {
  if (err instanceof AgentMail.NotFoundError) {
    console.error("no such inbox, or outside this key's scope");
  } else if (err instanceof AgentMailTimeoutError || (err instanceof AgentMailError && err.message === "timeout")) {
    console.error("timed out");
  } else if (err instanceof AgentMailError) {
    const body = err.body as { code?: string; message?: string; fix?: string } | undefined;
    console.error(err.statusCode, body?.code, body?.fix ?? err.message);
  } else {
    throw err;
  }
}
```

- **Typed errors live on the `AgentMail` namespace** and extend `AgentMailError`. The common typed classes are: `ValidationError` 400, `MessageRejectedError` 403 (sends), `NotFoundError` 404, `ConflictError` 409, `UnprocessableError` 422. Import `AgentMail` as a value, not with `import type`, to use them in `instanceof`. **Branch on `body.code`**; `fix` says what to do. The error object itself has no `.code`.
- A typed class is thrown only where the endpoint declares that status. 401, 5xx, general 429 and most 403s are a plain `AgentMailError`. The exported `RateLimitError` is calendar-only.
- **Retries 408, 429 and 5xx, twice by default, not 409**, honoring `Retry-After`. Override with `maxRetries` on the client or per call.
- **Handle both timeout shapes.** On Node a timeout usually arrives as an `AgentMailError` whose message is `"timeout"` and that has no `statusCode`. `AgentMailTimeoutError`, which does not extend `AgentMailError`, is also possible.

## Pods

```typescript
const created = await client.pods.create({ name: "customer-acme", clientId: "pod-acme-v1" });
const podInbox = await client.pods.inboxes.create(created.podId, { username: "notifications", clientId: "acme-notif-v1" });
```

- `client.threads.list` has no pod filter: use `client.pods.threads`. There is no `client.pods.messages`: read and send through `client.inboxes.messages` with the inbox ID. Deleting a pod has a required order: [admin.md](admin.md#deleting-a-pod).

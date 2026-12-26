# Admin: Domains, Pods, API Keys, Metrics, and IMAP/SMTP

Custom domains and their DNS records, pods for multi-tenant isolation, scoped API keys, metrics, and mail-client access. Read it before registering a domain, offboarding a tenant, giving an agent its own key, or debugging `missing_permission` or an unexpected `not_found`.

## Contents

- [Domains](#domains)
- [DKIM/SPF gotchas](#dkimspf-gotchas)
- [Pods](#pods)
- [Deleting a pod](#deleting-a-pod)
- [API keys and permissions](#api-keys-and-permissions)
- [Metrics](#metrics)
- [IMAP and SMTP](#imap-and-smtp)

Snippets are Python. TypeScript uses camelCase names and positional path IDs, followed by one request object.

## Domains

```python
import time

domain = client.domains.create(domain="example.com")
for record in domain.records:
    print(record.type, record.name, record.value, record.priority)

# after the records are published
client.domains.verify(domain.domain_id)  # returns None
for _ in range(20):
    domain = client.domains.get(domain.domain_id)
    if domain.status == "VERIFIED":
        break
    time.sleep(30)
else:
    print(domain.status, domain.reason, [r for r in domain.records if r.status != "VALID"])
```

- **`verify` returns nothing and proves nothing.** Poll `get` for `status`, or subscribe to the `domain.verified` event. DNS can take up to 48 hours to propagate, so do not block a request on it.
- **`list` and `search` items have no `status`, `reason`, or `records`.** Call `get` for each domain you need to inspect.
- `status` is uppercase: `NOT_STARTED`, `PENDING`, `INVALID`, `FAILED`, `VERIFYING`, `VERIFIED`. `FAILED` means the records look right but the domain needs another `verify`.
- `@agentmail.to` inboxes need no domain setup. Creating an inbox on an unverified custom domain returns 403 `domain_not_verified`.
- **`get_setup_link`** (one-click DNS setup): if `supported` is false, publish `records` by hand. If `conflicting_provider` is set, applying the link replaces that provider's MX records and breaks its mail: warn the user first.
- **`delete`** is permanent. It returns 409 `cannot_delete` while any inbox has its main address or an alias on the domain.

Flags with surprising effects:

| Flag | Default | Effect |
|---|---|---|
| `inbound_enabled` | `true` | `false` makes the domain send-only: the receiving MX is omitted from `records` and not required. |
| `subdomains_enabled` | off | Allows inboxes on any subdomain. Adds a required `*` wildcard MX. |
| `allow_conflicting_provider` | `false` | `create` only. Without it, a domain with Google Workspace MX records returns 422. It configures no DNS or routing. |

Turning on `inbound_enabled` or `subdomains_enabled` for a verified domain returns it to `PENDING` until the new MX verifies. Existing inboxes keep sending, but no new inboxes can be created on it meanwhile.

### DKIM/SPF gotchas

Publish exactly what `domain.records` returns. For a US-region `example.com` that looks like:

| Purpose | Type | Name | Value | Priority |
|---|---|---|---|---|
| Receiving | MX | `@` | `inbound-smtp.us-east-1.amazonaws.com` | 10 |
| Bounces (MAIL FROM) | MX | `mail` | `feedback-smtp.us-east-1.amazonses.com` | 10 |
| SPF (MAIL FROM) | TXT | `mail` | `v=spf1 include:amazonses.com -all` | |
| DKIM | TXT | `<selector>._domainkey` | `v=DKIM1; k=rsa; p=...` | |
| DMARC | TXT | `_dmarc` | `v=DMARC1; p=reject; rua=mailto:dmarc@agentmail.to` | |

EU-region domains use `eu-central-1` hostnames. Older domains may list three DKIM `CNAME` records instead. Keep them if they verify.

- **SPF lives on the MAIL FROM subdomain, not the root domain**: AgentMail sends from `mail.example.com`. Leave an existing root SPF record unchanged, and do not add `include:amazonses.com` to it.
- **Never add an `include:` of an agentmail.to hostname**: neither `agentmail.to` nor `spf.agentmail.to` publishes SPF, so the include makes SPF fail with a permanent error. If one is already there, remove only that include.
- **One SPF record per hostname**: `example.com` and `mail.example.com` are different hostnames, so each can hold its own record. Merge mechanisms into one record only when two services share the same hostname.
- **`mail` must hold only the one MX above**, and it does not replace the receiving MX. A DKIM selector must hold one TXT record.
- **One DMARC record**: an existing one is accepted if it starts with `v=DMARC1` and has a `rua=mailto:` tag. `p=none` and `p=quarantine` are also accepted.
- **Record names are relative to the DNS zone.** Many providers append the domain, so entering `mail.example.com` creates `mail.example.com.example.com`. For a registered subdomain `agents.example.com`, the names become `agents`, `mail.agents`, `_dmarc.agents`, and `<selector>._domainkey.agents`.
- **AWS Route 53**: wrap every TXT value in double quotes, enter an MX as `10 host` in one unquoted field, and leave the name blank for `@`. A DKIM value over 255 characters must be split into two quoted strings on one line of the same record. A line break creates two records and breaks DKIM.

## Pods

A pod groups one tenant's inboxes, domains, threads, and drafts. It is not a network boundary: inboxes in different pods can email each other, and organization keys see every pod.

```python
pod = client.pods.create(name="Acme", client_id="tenant-42")
inbox = client.pods.inboxes.create(pod.pod_id, username="support", client_id="tenant-42-support")
threads = client.pods.threads.list(pod.pod_id).threads
```

- **Python `client.pods.inboxes.create` takes flat keyword arguments**, unlike `client.inboxes.create(request=...)`.
- **Default pod**: anything created without a pod goes to `Default Pod`, which can never be deleted.
- Inboxes cannot move between pods. A domain belongs to one pod or to all pods, never to a subset. `client.pods.domains.list(pod_id, include_organization=True)` adds the domains shared by the organization.
- **Pod sub-clients are not full copies of the organization ones.** `client.pods.drafts` is read-only: create and send through `client.inboxes.drafts`. For messages, use `client.pods.threads` or `client.inboxes.messages`. Verify forwarding addresses through `client.forwarding`, and get setup links through `client.domains`.

### Deleting a pod

Delete in this order: inbox-scoped keys, inboxes, pod-scoped keys, domains, then the pod. A resource that still has something attached returns 409 `cannot_delete`.

```python
import time
from agentmail.core.api_error import ApiError

def delete_with_retry(delete, *ids):
    for _ in range(20):
        try:
            return delete(*ids)
        except ApiError as error:  # this 409 is not a ConflictError
            if error.status_code != 409:
                raise
            time.sleep(15)  # inbox deletion is still running
    raise TimeoutError(f"still in use: {ids}")

# each list call returns one page: follow next_page_token for larger pods
for inbox in client.pods.inboxes.list(pod_id).inboxes:
    for key in client.inboxes.api_keys.list(inbox.inbox_id).api_keys:
        client.inboxes.api_keys.delete(inbox.inbox_id, key.api_key_id)
    client.pods.inboxes.delete(pod_id, inbox.inbox_id)
for key in client.pods.api_keys.list(pod_id).api_keys:
    client.pods.api_keys.delete(pod_id, key.api_key_id)
for domain in client.pods.domains.list(pod_id).domains:
    delete_with_retry(client.pods.domains.delete, pod_id, domain.domain_id)
delete_with_retry(client.pods.delete, pod_id)
```

- **Inbox deletion is asynchronous** and takes the inbox's messages, threads, and drafts with it. Domain and pod deletes can return 409 until it finishes, so retry them with a delay.
- **The 409 from `pods.delete`, `domains.delete`, and `pods.domains.delete` arrives as the base error, not `ConflictError`**: catch `ApiError` in Python or `AgentMailError` in TypeScript, and check the status.

## API keys and permissions

The client you call sets the scope, which cannot be changed later: `client.api_keys` (organization), `client.pods.api_keys` (pod ID first), or `client.inboxes.api_keys` (inbox ID first).

```python
from agentmail.api_keys import ApiKeyPermissions, CreateApiKeyResponse, CreateBearerApiKeyRequest

key = client.inboxes.api_keys.create(
    inbox_id,
    request=CreateBearerApiKeyRequest(
        name="support-reader",
        permissions=ApiKeyPermissions(inbox_read=True, message_read=True),
    ),
)
if isinstance(key, CreateApiKeyResponse):  # TypeScript: if ("apiKey" in key)
    secret = key.api_key  # returned only here
    key_id = key.api_key_id
```

- **Python `create` takes `request=` at all three scopes.** `create(name="x")` raises `TypeError`. `update` does take flat keyword arguments. TypeScript takes a plain object.
- **The secret (`api_key`) is returned once**, in the `create` response. Store it then, along with `api_key_id`.
- **`client_id` is not an idempotent replay here**, unlike on other creates. Reusing one returns 409 `idempotency_conflict` and creates nothing. That is a `ConflictError` only at organization scope: at pod and inbox scope it arrives as the base error (`ApiError` / `AgentMailError`).
- **`expires_at`** cannot be changed later. When omitted, the new key inherits the expiry of the key that created it.
- **Delete by `api_key_id`**, not by the secret, the prefix, the name, or a bearer key's `client_id`.
- A request with `public_key` registers a key for AgentID instead of creating a secret: see [agentid.md](agentid.md).

Permissions (full list: https://docs.agentmail.to/permissions):

- **A `permissions` object is an allowlist.** Anything omitted or `false` is denied, so an object with only `message_send` set to `false` denies everything. With no object, the key has full access within its scope, except the permissions below.
- **Off by default, even with no `permissions` object**: `app_connect` (on new bearer keys) and `agent_armor_release` (Labs, see [labs.md](labs.md#agent-armor)). Grant each explicitly. Do not give `agent_armor_release` to the agent whose mail is being held.
- **A key cannot grant what it lacks**: 403 `permission_escalation`. Creating an unrestricted key needs an unrestricted key: 403 `unrestricted_key_required`.
- **Threads have no permissions of their own**, so `message_delete` also deletes whole threads.
- **Replying with a bearer key needs `message_send`.** `message_reply` applies to requests signed with a registered public key.
- **Label permissions hide mail**: without `label_spam_read`, `label_blocked_read`, `label_unauthenticated_read`, or `label_trash_read`, mail with that label is left out of lists, and fetching it returns `not_found`. The first three also gate subscribing to `message.received.spam`, `message.received.blocked`, and `message.received.unauthenticated`.
- `calendar_event_read` is also needed to receive `calendar.event.*` events.

What a key can see:

- **A `not_found` can mean out of scope.** Resources outside the key's scope, or behind a label permission it lacks, return 404 even when the ID is correct. Check `client.auth.me()` (`scope_type`, `scope_id`, `permissions`) before concluding that something was deleted.
- `missing_permission` (403) means the key's permissions, its scope, or an unverified organization ([SKILL.md](../SKILL.md#agent-sign-up)) blocks the action. The `fix` field in the error body names the remedy.

## Metrics

`query_events`, `query_usage`, and `query_rates` exist on `client.metrics`, `client.pods.metrics` (pod ID first), and `client.inboxes.metrics` (inbox ID first).

```python
from datetime import datetime, timedelta, timezone

start = datetime.now(timezone.utc) - timedelta(days=7)  # default: the last 24 hours
rates = client.metrics.query_rates(rate_types=["bounce", "complaint"], start=start)
for point in rates.get("bounce", []):
    print(point.timestamp, point.rate, point.sent)
```

- **The response is a map keyed by the wire value** (`"bounce"`, `"message.bounced"`, `"storage_bytes"`) in both languages.
- **`rate` is a fraction, not a percentage**, and is null when nothing was sent. `query_usage` values are running totals, not changes.
- AgentMail weighs signals such as bounces and complaints for the organization, and can also suspend sending for a single pod or inbox. Check all three levels.

## IMAP and SMTP

| Protocol | Host | Port |
|---|---|---|
| IMAP | `imap.agentmail.to` | 993 (TLS) |
| SMTP | `smtp.agentmail.to` | 465 (implicit TLS) or 587 (STARTTLS) |

- The username is the inbox address or one of its aliases. The password is an API key.
- On port 587, authenticating before STARTTLS fails with 538.
- **A restricted key** needs `inbox_read`, `message_read`, `message_update`, `message_send` (for SMTP), and all four label permissions. If a read permission is missing, login can succeed but new mail never appears.
- The IMAP `Drafts` folder is always empty: use the API for drafts.
- The From address should match the inbox: a mismatch may cause delivery failures.

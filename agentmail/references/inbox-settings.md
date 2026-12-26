# Inbox Settings and Mail Rules

Settings on an existing inbox (address, status, signature, metadata) and the rules that decide which mail is accepted or forwarded. Read it before changing any of these. Smart labels (Labs) are in [labs.md](labs.md#smart-labels).

## Contents

- [Address, aliases and availability](#address-aliases-and-availability)
- [Deactivation](#deactivation), [Signature](#signature), [Metadata](#metadata)
- [Allow/block lists](#allowblock-lists)
- [Auto-forwarding](#auto-forwarding)

Where only Python is shown, TypeScript is the same call with camelCase names: path parameters positional, everything else in one object, `None` as `null`. On `inboxes.update`, an omitted field is unchanged.

## Address, aliases and availability

```python
check = client.addresses.check_availability(username="support", domain="example.com")
if check.available:
    inbox = client.inboxes.update(inbox_id, email="support@example.com")
    print(inbox.email, inbox.aliases, inbox.inbox_id)  # the old address is now in aliases
else:
    print(check.suggestions)  # usernames, not full addresses

client.inboxes.aliases.create(inbox_id, address="help@example.com")
client.inboxes.aliases.delete(inbox_id, "help@example.com")
```

- **Changing `email` keeps the old address as an alias**, so its mail still arrives. `inbox_id` does not change.
- **Mail always goes out from `email`.** There is no per-send "from". To send from an alias, set `email` to that alias; the two trade places.
- **At most 5 aliases per inbox**, counting old main addresses. The main address and the original address cannot be removed.
- An alias must be on `agentmail.to` (adding one needs a paid plan) or on your own verified domain that receives mail.
- **Changing addresses needs an organization- or pod-scoped key** with `inbox_update`. An inbox-scoped key gets 403.
- **`check_availability` reserves nothing** and does not check inbox limits: still handle a failed create or update. A taken address is a normal response with `available` false, not an error.

## Deactivation

```python
import datetime
from agentmail.inboxes import CreateInboxRequest

client.inboxes.update(inbox_id, status="deactivated")
client.inboxes.update(inbox_id, status="active")

end = datetime.datetime.now(datetime.timezone.utc) + datetime.timedelta(days=30)
temp = client.inboxes.create(request=CreateInboxRequest(username="trial-agent", deactivate_at=end))
client.inboxes.update(temp.inbox_id, deactivate_at=None)  # cancel the schedule
```

```typescript
const end = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000); // a Date, not an ISO string
const temp = await client.inboxes.create({ username: "trial-agent", deactivateAt: end });
await client.inboxes.update(temp.inboxId, { deactivateAt: null }); // cancel the schedule
```

| `status` | Meaning |
| --- | --- |
| absent or `active` | Sends and receives. The field is omitted when the inbox is active. |
| `inactive` | Sends and receives. AgentMail sets it after 30 days without mail; the next send or receive clears it. |
| `deactivated` | Neither sends nor receives until you set `active`. |

- **Test only for `status == "deactivated"`.** `status != "active"` is wrong for `inactive` and absent values.
- **Incoming mail to a deactivated inbox is lost.** It is not stored, not bounced, fires no `message.received`, and does not arrive on reactivation.
- Every send path returns 403 `inbox_deactivated`. A scheduled draft that comes due fails and is not retried.
- `deactivate_at` must be in the future and takes effect within about 5 minutes after that time. Changing `status` by hand does not cancel it.
- **Only organization- and pod-scoped keys can change `deactivate_at`** on an existing inbox. An inbox-scoped key with `inbox_update` can still set its own inbox back to `active`: to cut off a key, revoke the key.
- `paused`, `pause_at` and `inbox_paused` are the old names; use `deactivated`, `deactivate_at` and `inbox_deactivated`.

## Signature

```python
from agentmail.inboxes import InboxSignature

signature = InboxSignature(text="Ava, Example Support\nexample.com", html="<b>Ava</b>, Example Support")
client.inboxes.update(inbox_id, signature=signature)
client.inboxes.update(inbox_id, signature=None)  # remove
```

- Added to every send, reply, reply-all, forward and draft, after your content and above quoted text.
- **Do not have the agent write its own sign-off as well.** AgentMail skips the signature only when the body already contains it, so different wording gives two.

## Metadata

```python
client.inboxes.update(inbox_id, metadata={"tenant_id": "acme", "seats": 5, "beta": True})
client.inboxes.update(inbox_id, metadata={"beta": None})  # remove one key
client.inboxes.update(inbox_id, metadata=None)  # clear all
```

- **Update merges.** Keys you omit stay. `{}` is rejected: clear with `None` (`null`).
- Values are strings, numbers or booleans, not lists or nested objects.
- `inboxes.search` does not search metadata. To look an inbox up by your own ID, put it in `client_id`.

## Allow/block lists

```python
client.lists.create("receive", "block", entry="spam@example.com", reason="spam")  # every inbox
client.pods.lists.create(pod_id, "send", "allow", entry="example.com")  # inboxes in the pod
client.inboxes.lists.create(inbox_id, "receive", "allow", entry="partner@example.com")  # one inbox
client.inboxes.lists.delete(inbox_id, "receive", "allow", "partner@example.com")
```

- **One entry per call**, a full address or a bare domain. There is no bulk call and no update: delete and create again.
- **The first allow entry turns the allow list on.** From then on, everything that matches no allow entry is blocked for that direction.
- **Replies check only the `reply` lists.** A `receive` allow list does not restrict replies to mail you sent, and empty `reply` lists let every reply in. To lock an inbox down, set both.
- **The narrowest scope with a match decides:** inbox, then pod, then organization.
- **Blocked incoming mail is stored, not dropped.** It gets the `blocked` label, fires `message.received.blocked` instead of `message.received`, and is hidden from lists unless you pass `include_blocked=True` with a key that has `label_blocked_read`. If it also failed sender authentication, it fires `message.received.unauthenticated` instead.
- **Blocked outgoing mail** fails with 403 `message_rejected` on every send path, `drafts.send` included.
- Entries with `read_only` true (added by AgentMail after bounces, complaints and unsubscribes) cannot be deleted through the API.

## Auto-forwarding

```python
client.forwarding.start_verification(destination="ops@example.com")  # emails a code to that address
code = input("Code from the owner of ops@example.com: ")
client.forwarding.confirm_verification(destination="ops@example.com", code=code)

client.forwarding.update(destinations=["ops@example.com"])  # whole organization
client.inboxes.forwarding.update(inbox_id, destinations=[])  # off for this inbox
client.inboxes.forwarding.delete(inbox_id)  # inherit again
print(client.forwarding.get().unverified)
```

- **Verification exists only on `client.forwarding`**; a verified address then works at every level (organization, pod, inbox). A person at the destination has to supply the code.
- **`update` replaces the level's whole list.** To add an address, `get`, append, `update`.
- **Levels never combine:** the nearest level that sets a list wins. In `get`, `destinations` is `None` (inherits from the level above), `[]` (off here) or a list.
- **An unverified destination is saved without an error and receives nothing.** `update` does not report it: check `unverified` from `get`.
- Not forwarded: `spam`, `blocked` and `unauthenticated` mail, bounces, auto-replies, and mail that was already forwarded.
- Each copy comes from the inbox's address with Reply-To set to the original sender, counts as a send, and fires `message.sent`.
- US region only: EU settings are saved but forward nothing.

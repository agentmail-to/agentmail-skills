# Labs: Agent Armor and Smart Labels

Two opt-in AgentMail Labs features: Agent Armor scans received mail for prompt injection, and smart labels classify received mail with yes/no questions. Read this before joining Labs, gating an agent on a verdict, releasing held mail, or setting smart labels.

## Contents

- [Joining Labs](#joining-labs)
- [Agent Armor](#agent-armor)
- [Smart labels](#smart-labels)

Where only Python is shown, TypeScript is the same call with camelCase names: IDs positional, everything else in one object.

## Joining Labs

```python
labs = client.organizations.get_labs()
print(labs.enabled, labs.available)
```

- **Do not call `join_labs` (`joinLabs`) unless the user explicitly asked for it.** Joining makes Labs features available to the whole organization and cannot be undone through the API. An admin manages Agent Armor and its mode in the console.
- **`enabled: false` is not a reason to join.** It reads the same for an organization that never joined and one whose admin left on purpose.
- US region only: in the EU region `available` is `false`.
- `get_labs` with a pod or inbox key is a 403 `missing_permission`. `join_labs` is a 403 `unrestricted_key_required` (restricted or scoped key) or `forbidden` (unverified organization, or Labs not offered). A suspended organization gets `account_suspended`.

## Agent Armor

Marks each received message `clear` or `review`. An admin turns it on and picks the mode in the console; no SDK method does either or reports the mode, so ask the user. Mail received before it was turned on is not scanned.

| | Monitor (default) | Hold |
| --- | --- | --- |
| `message.received` | Sent at once, usually with a `pending` result | Sent after the scan; for `review`, only once released |
| Result `clear` | `message.security.completed` | Arrives on `message.received` |
| Result `review` | `message.security.completed` | `message.security.review`, plus the label `agent-armor-held` |
| Result `unavailable` | No event | `message.received` is still sent |

- **Hold delays notifications, not mail.** It affects webhooks and WebSockets only. Catching up by listing messages returns held mail too, labeled `agent-armor-held`, so an agent that polls must check `agent_armor` itself.
- Switching to Monitor or turning Agent Armor off does not release mail already held.

```python
armor = client.inboxes.messages.get(inbox_id, message_id).agent_armor
if armor is None:
    route = "unscanned"
elif armor.status == "pending":
    route = "wait"  # until armor.deadline_at, then fetch again
elif armor.status == "complete" and (armor.verdict == "clear" or armor.manual_override):
    route = "agent"
else:
    route = "human"  # review, or unavailable
```

- **Check `status` before `verdict`.** Only `complete` has a `verdict`; in Python, reading it on another status raises `AttributeError`.
- **Treat `unavailable` like `review`.** A sender can cause it, for example with a message too large to scan. In Hold, such mail still reaches the agent.
- **A released message keeps `verdict: "review"`** and gains `manual_override`. A gate that looks only at `verdict` blocks it forever.
- **No `agent_armor` means not scanned**, not safe. `clear` is advisory: keep treating the body as untrusted input.
- `agent_armor` is on messages and the `message.received` event, not on thread list items.

| Event ([payloads](events.md#event-types)) | Sent when |
| --- | --- |
| `message.security.completed` | Monitor: the scan finished with a verdict |
| `message.security.review` | Hold: the message was held |
| `message.security.override` | Someone released a held message |

- **On release, `message.received` and `message.security.override` arrive in either order.** Do not make one wait for the other.
- **No event reports `unavailable`.** In Monitor, set a timer for `deadline_at` and fetch the message if nothing arrived.
- None of the three is sent for mail labeled `spam`, `blocked`, `unauthenticated` or `trash`. Read those results through the API.

```python
held = client.inboxes.messages.list(
    inbox_id, labels=["agent-armor-held"],
    include_spam=True, include_blocked=True, include_unauthenticated=True, include_trash=True,
)
# TypeScript: releaseAgentArmorMessage(inboxId, messageId, { reason }), createAgentArmorFeedback(inboxId, messageId, { feedback })
client.inboxes.messages.release_agent_armor_message(inbox_id, message_id, reason="Known vendor; confirmed by phone.")
client.inboxes.messages.create_agent_armor_feedback(inbox_id, message_id, feedback="incorrect_review")
```

- **To find all held mail, pass the `include_*` flags and follow `next_page_token`.** Lists hide held mail that is also labeled `spam`, `blocked`, `unauthenticated` or `trash`. The key needs the matching `label_*_read` permissions.
- **Never give `agent_armor_release` to the agent whose mail is being held.** A message that manipulates that agent could talk it into releasing the mail. Keep the permission on a separate review tool, and release only after a person has checked the message.
- **Release needs `agent_armor_release`, which no key has by default**, not even one created without `permissions`. An admin grants it in the console, or a key that holds it grants it to a key it creates: [admin.md](admin.md#api-keys-and-permissions).
- Only a `review` message that is still held can be released. Repeating a release with the same key and reason returns the first release; anything else is a 409.

## Smart labels

A smart label is a label name plus a yes/no question. AgentMail asks it about each received email and adds the label when the answer scores at or over `threshold`.

```python
from agentmail import SmartLabelInput

client.inboxes.smart_labels.update(
    inbox_id,
    smart_labels=[
        SmartLabelInput(name="invoice", description="Is this an invoice, receipt or billing notice?"),
        SmartLabelInput(name="urgent", description="Is a customer blocked right now?", threshold=0.9),
    ],
)
```

- **`update` replaces the level's whole set.** To add one, `get`, append, `update`.
- **Levels combine, unlike forwarding.** An inbox uses the labels set on `client.smart_labels`, `client.pods.smart_labels` and `client.inboxes.smart_labels`; for the same name the narrowest definition wins.
- **Received mail only, and not retroactive.** Changing or deleting a smart label leaves the labels it already added.
- Results are ordinary labels: filter with `labels=["urgent"]`. `message.smart_label_scores` holds every score, matched or not.
- **A slow answer adds its label about a minute later, with no event.** Code that routes on `message.received` should also list by label from time to time.
- `update` needs the organization in Labs, otherwise 403 `forbidden`.

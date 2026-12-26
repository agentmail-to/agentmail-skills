# Deliverability Triage

Use this when "my agent's email didn't arrive." Find the branch that matches the symptom.

## Sent, but bounced

- **A successful `send` only means AgentMail accepted the message.** Subscribe to `message.bounced`, `message.complained`, and `message.rejected` ([webhooks.md](webhooks.md) or [websockets.md](websockets.md)). `message.delivered` means the recipient's server accepted it, not that it reached the inbox.
- In a `message.bounced` event, `bounce.recipients` is a list of objects with `address` and `status`, not strings.
- Stop sending to an address that bounced. Bounces, complaints, and unsubscribes can add `read_only` block list entries, which the API cannot delete.
- **A send that fails with 403 `message_rejected` never left AgentMail.** One cause is a `send` list: a block entry for the recipient, or an allow list that does not include them. See [inbox-settings.md](inbox-settings.md#allowblock-lists).

```python
rates = client.metrics.query_rates(rate_types=["bounce", "complaint"])
bounced = client.metrics.query_events(event_types=["message.bounced"]).get("message.bounced", [])
```

AgentMail weighs signals such as bounces and complaints for the organization, and can also suspend sending for a single pod or inbox. Check all three levels: `client.metrics`, `client.pods.metrics`, and `client.inboxes.metrics`. See [admin.md](admin.md#metrics).

## Delivered, but landing in spam

- Check that `client.domains.get(domain_id).status` is `VERIFIED` and every entry in `records` has status `VALID`.
- Usual DNS mistakes: SPF or the bounce MX missing from the `mail` subdomain, an `include:` of an agentmail.to hostname, two SPF records on one hostname, and a Route 53 DKIM value split by a line break. See [admin.md](admin.md#dkimspf-gotchas).
- Send both `text` and `html`. HTML-only mail is more likely to be filtered.
- A new domain has no reputation: increase volume gradually. `@agentmail.to` shares its reputation across all users, so use a custom domain for production.

## Inbound mail never arrives ("blocked" or missing)

- **Look for hidden mail first.** Spam, blocked, and unauthenticated mail is stored but left out of lists by default:

```python
blocked = client.inboxes.messages.list(inbox_id, labels=["blocked"], include_blocked=True)
spam = client.inboxes.messages.list(inbox_id, labels=["spam"], include_spam=True)
```

- **Some mail is dropped, not hidden.** Mail that fails virus scanning, or fails DMARC when the sender's policy is `quarantine` or `reject`, creates no message and no event, and the sender gets no bounce. The sender must fix their SPF, DKIM or DMARC. For mail labeled `unauthenticated`, list with `include_unauthenticated=True`.
- Hidden mail does not fire `message.received`. It fires `message.received.blocked`, `message.received.spam`, or `message.received.unauthenticated`. Reading it or subscribing needs the matching label permission: see [admin.md](admin.md#api-keys-and-permissions).
- **Check the allow/block lists at all three levels**: the most specific level with a match wins, and an allow list blocks everyone not on it from its first entry. Replies use only the `reply` lists, never the `receive` lists. See [inbox-settings.md](inbox-settings.md#allowblock-lists).
- On a custom domain, check that the receiving MX record is `VALID` and that `inbound_enabled` is not `false`. An inbox with status `deactivated` receives nothing.

## Domain not verified

- Publish everything in `domain.records`: two MX records as well as SPF, DKIM, and DMARC. Then call `verify` and poll `get`, as shown in [admin.md](admin.md#domains).
- If it stays unverified, read `reason` on the domain, and `status` and `reason` on each record. `duplicate_records` means an extra record on that hostname; `value_mismatch` means the published value differs. `FAILED` means the records look right: call `verify` again.
- Check for a doubled hostname such as `mail.example.com.example.com`. See [admin.md](admin.md#dkimspf-gotchas).

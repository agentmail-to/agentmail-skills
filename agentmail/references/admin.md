# Admin: Domains, Allow/Block Lists, and IMAP/SMTP

These are the admin-adjacent SDK calls with enough sharp edges to document directly. For scoped API keys, permissions, metrics, and pod administration, consult the current [AgentMail API reference](https://docs.agentmail.to/api-reference). For the agent sign-up flow, see the main [SKILL.md](../SKILL.md#agent-sign-up).

## Domains

Set `feedback_enabled` / `feedbackEnabled` to `true` on create to route bounce and complaint notifications to your inboxes (optional in the API and SDKs; the CLI requires the flag). The response's `records` field lists the SPF/DKIM/DMARC verification records to add at your registrar.

```python
domain = client.domains.create(domain="yourdomain.com", feedback_enabled=True)
# domain.records -> list of VerificationRecord objects
client.domains.verify(domain_id=domain.domain_id)
```

```typescript
const domain = await client.domains.create({ domain: "yourdomain.com", feedbackEnabled: true });
// domain.records -> verification records
await client.domains.verify(domain.domainId);
```

Custom domains require a paid plan; `@agentmail.to` inboxes are free and need no verification.

### DKIM/SPF gotchas

- **Use the records the API returns**: add exactly the entries in `domain.records`, at the hostnames shown there. Do not hand-write an AgentMail `include:`.
- **SPF lives on the MAIL FROM subdomain, not the root domain**: AgentMail sends from `mail.yourdomain.com`, which gets its own SPF record (`v=spf1 include:amazonses.com -all`) and an MX record for bounces and complaints. Leave an existing root-domain SPF record unchanged. Never add `include:agentmail.to` or `include:spf.agentmail.to`: neither hostname publishes SPF, so the include makes SPF fail with a permanent error.
- **One SPF record per hostname**: the root domain and `mail.yourdomain.com` are different hostnames, so each can hold its own record. Merge mechanisms into one record only when two services share the same hostname.
- **AWS Route 53 TXT values**: wrap every TXT value in double quotes. A DKIM value longer than 255 characters (domains created before AgentMail moved to 1024-bit keys) must be split into two quoted strings on one line of the same record; a space between them is fine. A line break between the strings creates two records and breaks DKIM.

## Allow/block lists

Entries are flat: one `(inbox_id, direction, type, entry)` tuple per call — there is no batch update and no `.allow` / `.block` sub-namespace. `direction` is `"send"`, `"receive"`, or `"reply"`. `type` is `"allow"` or `"block"`; block takes priority over allow. `create` also accepts an optional `reason` for documenting why an entry was added.

```python
client.inboxes.lists.create(inbox_id="agent@agentmail.to", direction="receive", type="allow", entry="boss@company.com")
client.inboxes.lists.create(inbox_id="agent@agentmail.to", direction="receive", type="block", entry="spammer@example.com", reason="repeated abuse")

entries = client.inboxes.lists.list(inbox_id="agent@agentmail.to", direction="receive", type="allow")
entry = client.inboxes.lists.get(inbox_id="agent@agentmail.to", direction="receive", type="allow", entry="boss@company.com")
client.inboxes.lists.delete(inbox_id="agent@agentmail.to", direction="receive", type="allow", entry="boss@company.com")
```

```typescript
await client.inboxes.lists.create("agent@agentmail.to", "receive", "allow", { entry: "boss@company.com" });
await client.inboxes.lists.create("agent@agentmail.to", "receive", "block", { entry: "spammer@example.com", reason: "repeated abuse" });

const entries = await client.inboxes.lists.list("agent@agentmail.to", "receive", "allow");
await client.inboxes.lists.delete("agent@agentmail.to", "receive", "allow", "boss@company.com");
```

To replace an allow/block entry, delete the old one and create the new one — there is no bulk update.

## IMAP and SMTP

AgentMail inboxes are also reachable over standard IMAP and SMTP for legacy mail clients. Authenticate with the inbox address as the username and an API key as the password.

| Protocol | Host | Port | Auth |
|---|---|---|---|
| IMAP | `imap.agentmail.to` | 993 (SSL) | inbox address + API key |
| SMTP | `smtp.agentmail.to` | 465 (SSL) | inbox address + API key |

See https://docs.agentmail.to/imap-smtp for further setup details.

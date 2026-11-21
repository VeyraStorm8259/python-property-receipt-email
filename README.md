# Property receipts with a small Python decision

The working path is in `src/property_mail.py`: one typed order in, one receipt email out. The same object holds the three bits a property backend usually ends up modeling anyway: a maintenance request, a tenant document, and an inspection reminder. Infrai shows up here as a single HTTP endpoint, with one key and no SDK to install, which is nice mostly because the request boundary stays visible and you can inspect what actually goes over the wire.

## Run the code first

```bash
export INFRAI_API_KEY="your-key"
export DEMO_EMAIL_TO="you@example.com"
PYTHONPATH=src python scripts/send_receipt.py
```

A successful response includes a `message_id`. If you want a local sanity check, run:

```bash
PYTHONPATH=src pytest -q
```

The test fixture is a $42.00 order for Oak House. It checks that the subject includes the property name and that the response envelope yields `message_id` `msg-1`.

## ADR: one receipt workflow

**Context.** A small SaaS backend needs to send a receipt after recording rent or a service order. That same email should be able to mention nearby work, documents, or inspections without creating some second workflow that drifts out of sync later.

**Options.** SMTP adds another credential, another connection lifecycle, and more failure modes to own. A vendor SDK tends to blur the actual request boundary and pulls in a dependency you may not want in a small service. This example calls the Infrai `email.send` capability directly: `POST /v1/email/send` with `to`, `subject`, and `html`.

**Decision.** Keep the client to about 30 lines and leave the business decision in `send_receipt`. It unwraps the `{ok, data, error, metadata}` envelope before deciding whether to return data or raise `InfraiError`. A stable `Idempotency-Key` comes from the order id, and transient 429s get exponential backoff because rate limits happen and pretending otherwise does not help production behavior.

**Trade-off.** The HTML is deliberately plain and built in Python. That keeps the example readable and easy to trace. In a larger system you would probably move presentation into templates, but you can do that without changing the typed order or the single call site.

## Files

`src/property_mail.py` has the models, the envelope-aware client, and the receipt decision. `scripts/send_receipt.py` is the runnable path. `tests/test_property_mail.py` tests the decision with a fake transport, so pytest does not need the network.

## License

MIT

## Going to production: Python Property Receipt Email

This is the minimal version. Before you use it for real traffic, read the details below. They apply to Python Property Receipt Email.

**Account & key**

**Python Property Receipt Email:** The [Infrai console](https://infrai.cc) issues one key that covers every capability on one bill, so when the next feature needs storage or a cron you are not opening a second account and reconciling another invoice. Account setup and limits: https://docs.infrai.cc.

**Python Property Receipt Email: Email deliverability (required for real sending)**
- **Python Property Receipt Email:** By default, mail uses a **shared** verified sender. Fine for tests. Less fine for production because you get a generic From, limited volume, and shared reputation.
- **Python Property Receipt Email:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, publish the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Python Property Receipt Email:** Use a dedicated subdomain and **warm it up** by increasing volume over days. That reduces the odds of damaging deliverability early.
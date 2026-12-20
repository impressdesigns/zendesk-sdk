# Zendesk SDK

A typed Python client for the [Zendesk API](https://developer.zendesk.com/api-reference/): tickets, their comments and audits, the incremental ticket export, users and attachments.

```sh
uv add idi-zendesk-sdk
```

```python
from zendesk_sdk import ZendeskServices

zendesk = ZendeskServices(
    base_url="https://your-subdomain.zendesk.com",
    client_id="your-client-id",
    client_secret="your-client-secret",
    scope="read write",
    timeout=30.0,
)
for ticket in zendesk.search(statuses=["open"]):
    print(ticket.id, ticket.subject)
```

Documentation: https://impressdesigns.github.io/zendesk-sdk/

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers setup, pull requests and releases; [AGENTS.md](AGENTS.md) holds the checks, invariants and layout.

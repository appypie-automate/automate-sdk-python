# Appy Pie Automate — Python SDK

<p align="center">
  <a href="https://appypieautomate.ai"><strong>appypieautomate.ai</strong></a> ·
  <a href="https://helpdesk.appypieautomate.ai/portal/en/kb/automate">Docs</a> ·
  <a href="https://pypi.org/project/appypie-automate/">PyPI</a> ·
  <a href="https://accounts.appypie.com/register">Get Started Free</a>
</p>

<p align="center">
  <img src="https://img.shields.io/pypi/v/appypie-automate?style=flat-square&color=6c3ae8" />
  <img src="https://img.shields.io/pypi/dm/appypie-automate?style=flat-square" />
  <img src="https://img.shields.io/badge/python-%3E%3D3.8-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

Official **Python SDK** for [Appy Pie Automate](https://appypieautomate.ai) — the no-code workflow automation platform connecting 1,000+ apps. Trigger workflows, manage connects, and integrate any app programmatically.

## Installation

```bash
pip install appypie-automate
```

## Quick Start

```python
from appypie_automate import AppyPieAutomate

client = AppyPieAutomate(api_key="your-api-key")

# Trigger a workflow
result = client.trigger("your-workflow-id", {
    "email": "user@example.com",
    "name": "John Doe"
})
print(result["execution_id"])
```

## Async Support

```python
import asyncio
from appypie_automate import AsyncAppyPieAutomate

async def main():
    client = AsyncAppyPieAutomate(api_key="your-api-key")
    result = await client.trigger("wf_abc123", {"email": "user@example.com"})
    print(result)

asyncio.run(main())
```

## API Reference

### `AppyPieAutomate(api_key, **kwargs)`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `api_key` | str | ✅ | Your Appy Pie Automate API key |
| `base_url` | str | ❌ | Override API base URL |
| `timeout` | int | ❌ | Request timeout in seconds (default: 30) |

### `client.trigger(workflow_id, data)`

```python
result = client.trigger("wf_abc123", {
    "subject": "New signup",
    "email": "newuser@example.com"
})
```

### `client.connects.list()`

```python
connects = client.connects.list()
for c in connects:
    print(c["name"], c["status"])
```

## Use Cases

| Scenario | Example |
|----------|---------|
| **CRM sync** | Trigger HubSpot contact creation on form submit |
| **E-commerce** | Fire Slack alert on new Shopify order |
| **Data pipelines** | Push event data into Google Sheets automatically |
| **Support** | Create Zendesk ticket from webhook payload |

## Environment Variables

```bash
export APPYPIE_API_KEY="your-api-key-here"
```

## Links

- 📖 [Full Documentation](https://helpdesk.appypieautomate.ai/portal/en/kb/automate)
- 🔗 [1,000+ Integrations](https://www.appypieautomate.ai/integrate/app-directory)
- 📦 [PyPI Package](https://pypi.org/project/appypie-automate/)

## License

MIT © [Appy Pie LLP](https://appypieautomate.ai)

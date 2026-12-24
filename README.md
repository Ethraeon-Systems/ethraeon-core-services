# ETHRAEON core services

ETHRAEON is a native AI platform offering enterprise software, agentic solutions and distributed compute for intelligent systems. Its shared constitutional architecture amplifies human ingenuity and creativity.

This repository sets out the public scope of the core services in [`PUBLIC_SERVICE_SCOPE.yaml`](PUBLIC_SERVICE_SCOPE.yaml). No service code is published here yet.

| Service domain | Planned contents |
|---|---|
| `api_contracts` | request and response schemas, interface definitions |
| `sdk_interfaces` | SDK adapters for integrators |
| `worker_orchestration_public` | public orchestration scaffolds |
| `observability_templates` | CI/CD and monitoring templates |

Platform targets: web, iOS, Android, macOS, Windows, Linux and SaaS.

## Interfaces

The developer page at [ethraeon.ai/developer](https://ethraeon.ai/developer/) lists the service status, evidence lookup, product status, chat and image requests. Chat and image requests take an API key, issued in the ETHRAEON account after payment.

To look up whether a file's SHA-256 fingerprint is on record:

```sh
curl https://api.ethraeon.ai/edg/$(printf 'hello' | shasum -a 256 | cut -c1-64)
```

```json
{
  "sha256": "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824",
  "found": false
}
```

`found` is `false` here because no record holds the fingerprint of the word `hello`.

## Products

- [Multi-Agent Orchestrator](https://verify.ethraeon.ai/products/multi-agent-orchestrator/): Run one job across several AI agents and say yes or no to the risky steps yourself.
- [Compliance Engine](https://verify.ethraeon.ai/products/compliance-engine/): See which rules you still have no proof for.
- [VividForge](https://verify.ethraeon.ai/vividforge/): Tools for studios that build the worlds of their games and films.
- [All products](https://ethraeon.ai/products/) and [pricing](https://ethraeon.ai/pricing/)

## Deployment and integration

Installation on your own servers, including air-gapped deployments, white-label software, enterprise integration and cloud engineering are implementation work by agreement. [Request a briefing](https://ethraeon.ai/request-briefing/).

## Contact

[contact.ethraeon.ai](https://contact.ethraeon.ai/)

The application, the specifications, operational records and patent material are private. 79 technical specifications and 79 provisional applications in ten families.

Copyright 2024-2026 ETHRAEON Systems.

Humanitas Ante Machinam.

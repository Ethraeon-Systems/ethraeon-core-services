# Security Policy

This policy covers every repository of the [Ethraeon-Systems](https://github.com/Ethraeon-Systems) organization and enterprise.

## Report a vulnerability

Send the report to [jason@ethraeon.systems](mailto:jason@ethraeon.systems) with the subject "Security report". Include the address or repository, the steps to reproduce it, and its effect.

Do not open a public issue, and do not include customer data, credentials or access tokens.

## Response

- Acknowledgement within 48 hours
- Assessment and planned correction within 5 business days
- Publication after the correction is released

## Scope

- ethraeon.ai, ethraeon.systems, ethraeon.com and the other ETHRAEON domains, with their subdomains
- ETHRAEON applications, APIs, software development kits and Workers
- The repositories of the organization

## Testing rules

Use your own account and test data. Do not disrupt a service, access another customer's data, or keep data you find. Automated scanning that degrades a service is not permitted.

## Supported editions

ETH_10 is the current edition and receives security corrections.

## Practices

- Access keys are stored only as a one-way fingerprint (SHA-256). The full key is shown once, when it is issued.
- Each plan has a daily number of calls. Calls above it are refused.
- Card details are taken by Stripe and are never stored by ETHRAEON.
- Secrets are kept in the environment and in Worker secrets, outside the repositories.

Published policy: [ethraeon.ai/security](https://ethraeon.ai/security/). Trust Center: [ethraeon.ai/trust](https://ethraeon.ai/trust/).

Copyright 2024-2026 ETHRAEON Systems.

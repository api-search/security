---
anonymous_access: false
api_key_in: []
api_specs:
- filename: x402-agent-pay-com-agentpay-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Agentpay API
  slug: x402-agent-pay-com-agentpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-agentpay-api-openapi.yml
- filename: x402-agent-pay-com-discovery-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Discovery API
  slug: x402-agent-pay-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-discovery-api-openapi.yml
- filename: x402-agent-pay-com-escrow-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Escrow API
  slug: x402-agent-pay-com-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-escrow-api-openapi.yml
- filename: x402-agent-pay-com-facilitator-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Facilitator API
  slug: x402-agent-pay-com-facilitator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-facilitator-api-openapi.yml
- filename: x402-agent-pay-com-partner-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Partner API
  slug: x402-agent-pay-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-partner-api-openapi.yml
- filename: x402-agent-pay-com-registration-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Registration API
  slug: x402-agent-pay-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-registration-api-openapi.yml
- filename: x402-agent-pay-com-system-api-openapi.yml
  format: yaml
  label: x402 Agent Pay System API
  slug: x402-agent-pay-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-system-api-openapi.yml
- filename: x402-agent-pay-com-x402-core-api-openapi.yml
  format: yaml
  label: x402 Agent Pay x402 Core API
  slug: x402-agent-pay-com-x402-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-x402-core-api-openapi.yml
auth_types: []
description: Authentication for x402 Agent Pay uses API keys passed in headers.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: x402 Agent Pay Authentication
name_suffix: Authentication
oauth_flows: []
overview: x402 Agent Pay declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: x402 Agent Pay
provider_slug: x402-agent-pay-com
scheme_count: 2
schemes:
- evidence: 'Use X-Partner-Token: YOUR_API_KEY on all requests.'
  header: X-Partner-Token
  how_to_obtain: Register on the /onboard page to receive a Partner ID and API key instantly.
  location: header
  name: X-Partner-Token
  type: apiKey
- evidence: 'headers={ "Authorization" : f"Bearer {AGENTPAY_API_KEY}" }'
  header: Authorization
  how_to_obtain: Sign up at x402-agent-pay.com to receive an AGENTPAY_API_KEY.
  location: header
  name: Authorization
  type: http-bearer
slug: x402-agent-pay-com-authentication
source_filename: x402-agent-pay-com-authentication.yml
source_heading: Authentication Profile
source_url: https://x402-agent-pay.com/learn/x402-vs-api-keys
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://x402-agent-pay.com/learn/x402-vs-api-keys\nsources:\n- https://x402-agent-pay.com/learn/x402-vs-api-keys\n- https://x402-agent-pay.com/onboard\n- https://x402-agent-pay.com/getting-started.html\n- https://x402-agent-pay.com/agentcore-integration\ndescription: Authentication for x402 Agent Pay uses API keys passed in headers.\nschemes:\n- type: apiKey\n  name: X-Partner-Token\n  evidence: 'Use X-Partner-Token: YOUR_API_KEY on all requests.'\n  location: header\n  header: X-Partner-Token\n  how_to_obtain: Register on the /onboard page to receive a Partner ID and API key instantly.\n- type: http-bearer\n  name: Authorization\n  evidence: 'headers={ \"Authorization\" : f\"Bearer {AGENTPAY_API_KEY}\" }'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up at x402-agent-pay.com to receive an AGENTPAY_API_KEY.\nnote: No OAuth2, JWT, HMAC, MTLS, or other authentication\
  \ schemes are documented on the provided pages.\ndocs: https://x402-agent-pay.com/learn/x402-vs-api-keys\n"
source_yaml_url: https://artifacts.apis.io/x402-agent-pay-com/authentication/x402-agent-pay-com-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Artificial Intelligence
- Agents
- Fintech
- Cryptocurrency
---

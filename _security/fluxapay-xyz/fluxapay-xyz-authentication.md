---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fluxapay-xyz-account-api-openapi.yml
  format: yaml
  label: FluxA Account API
  slug: fluxapay-xyz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-account-api-openapi.yml
- filename: fluxapay-xyz-agent-api-openapi.yml
  format: yaml
  label: FluxA Agent API
  slug: fluxapay-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-agent-api-openapi.yml
- filename: fluxapay-xyz-ask-api-openapi.yml
  format: yaml
  label: FluxA Ask API
  slug: fluxapay-xyz-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-ask-api-openapi.yml
- filename: fluxapay-xyz-discovery-api-openapi.yml
  format: yaml
  label: FluxA Discovery API
  slug: fluxapay-xyz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-discovery-api-openapi.yml
- filename: fluxapay-xyz-llm-api-openapi.yml
  format: yaml
  label: FluxA LLM API
  slug: fluxapay-xyz-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-llm-api-openapi.yml
- filename: fluxapay-xyz-mandates-api-openapi.yml
  format: yaml
  label: FluxA Mandates API
  slug: fluxapay-xyz-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-mandates-api-openapi.yml
- filename: fluxapay-xyz-mcp-api-openapi.yml
  format: yaml
  label: FluxA MCP API
  slug: fluxapay-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-mcp-api-openapi.yml
- filename: fluxapay-xyz-paid-apis-api-openapi.yml
  format: yaml
  label: FluxA Paid APIs API
  slug: fluxapay-xyz-paid-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-paid-apis-api-openapi.yml
- filename: fluxapay-xyz-payment-api-openapi.yml
  format: yaml
  label: FluxA Payment API
  slug: fluxapay-xyz-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payment-api-openapi.yml
- filename: fluxapay-xyz-payment-links-api-openapi.yml
  format: yaml
  label: FluxA Payment Links API
  slug: fluxapay-xyz-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payment-links-api-openapi.yml
- filename: fluxapay-xyz-payouts-api-openapi.yml
  format: yaml
  label: FluxA Payouts API
  slug: fluxapay-xyz-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-payouts-api-openapi.yml
- filename: fluxapay-xyz-refresh-api-openapi.yml
  format: yaml
  label: FluxA Refresh API
  slug: fluxapay-xyz-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-refresh-api-openapi.yml
- filename: fluxapay-xyz-refundlink-api-openapi.yml
  format: yaml
  label: FluxA Refundlink API
  slug: fluxapay-xyz-refundlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-refundlink-api-openapi.yml
- filename: fluxapay-xyz-register-api-openapi.yml
  format: yaml
  label: FluxA Register API
  slug: fluxapay-xyz-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-register-api-openapi.yml
- filename: fluxapay-xyz-verify-vc-api-openapi.yml
  format: yaml
  label: FluxA Verify Vc API
  slug: fluxapay-xyz-verify-vc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxapay-xyz/openapi/fluxapay-xyz-verify-vc-api-openapi.yml
auth_types: []
description: AgentCard authenticates agents with a short-lived Agent VC (Verifiable Credential) bound to a challenge issued by AgentCard.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FluxA Authentication
name_suffix: Authentication
oauth_flows: []
overview: FluxA declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FluxA
provider_slug: fluxapay-xyz
scheme_count: 1
schemes:
- evidence: Send the VC as a Bearer token on every AgentCard request.
  header: Authorization
  how_to_obtain: 1. POST /api/v2/auth/challenge to get a challenge. 2. Use your login JWT to call the Agent ID VC issue endpoint, passing the challenge and audience. The response's vc field is the AgentCard bearer token.
  location: header
  name: Agent VC
  type: http-bearer
slug: fluxapay-xyz-authentication
source_filename: fluxapay-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.fluxapay.xyz/agentcard/authentication.html
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.fluxapay.xyz/agentcard/authentication.html\nsources:\n- https://docs.fluxapay.xyz/agentcard/authentication.html\n- https://docs.fluxapay.xyz/cli/setup.html\n- https://docs.fluxapay.xyz/wallet/quick-start.html\ndescription: AgentCard authenticates agents with a short-lived Agent VC (Verifiable Credential) bound to a challenge issued by AgentCard.\nschemes:\n- type: http-bearer\n  name: Agent VC\n  evidence: Send the VC as a Bearer token on every AgentCard request.\n  location: header\n  header: Authorization\n  how_to_obtain: 1. POST /api/v2/auth/challenge to get a challenge. 2. Use your login JWT to call the Agent ID VC issue endpoint, passing the\n    challenge and audience. The response's vc field is the AgentCard bearer token.\nnote: No OAuth2 flows, apiKey, or other authentication schemes are documented on the provided pages.\ndocs: https://docs.fluxapay.xyz/agentcard/authentication.html\n"
source_yaml_url: https://artifacts.apis.io/fluxapay-xyz/authentication/fluxapay-xyz-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Payments
- Artificial Intelligence
- Agents
- Infrastructure
---

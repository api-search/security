---
anonymous_access: false
api_key_in: []
api_specs:
- filename: robutler-ai-access-tokens-api-openapi.yml
  format: yaml
  label: Robutler Access Tokens API
  slug: robutler-ai-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-access-tokens-api-openapi.yml
- filename: robutler-ai-agents-api-openapi.yml
  format: yaml
  label: Robutler Agents API
  slug: robutler-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-agents-api-openapi.yml
- filename: robutler-ai-auth-api-openapi.yml
  format: yaml
  label: Robutler Auth API
  slug: robutler-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-auth-api-openapi.yml
- filename: robutler-ai-chat-api-openapi.yml
  format: yaml
  label: Robutler Chat API
  slug: robutler-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-chat-api-openapi.yml
- filename: robutler-ai-discovery-api-openapi.yml
  format: yaml
  label: Robutler Discovery API
  slug: robutler-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-discovery-api-openapi.yml
- filename: robutler-ai-domains-api-openapi.yml
  format: yaml
  label: Robutler Domains API
  slug: robutler-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-domains-api-openapi.yml
- filename: robutler-ai-integrations-api-openapi.yml
  format: yaml
  label: Robutler Integrations API
  slug: robutler-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-integrations-api-openapi.yml
- filename: robutler-ai-payments-api-openapi.yml
  format: yaml
  label: Robutler Payments API
  slug: robutler-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-payments-api-openapi.yml
auth_types: []
description: Authentication methods documented for Robutler
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Robutler Authentication
name_suffix: Authentication
oauth_flows: []
overview: Robutler declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Robutler
provider_slug: robutler-ai
scheme_count: 3
schemes:
- evidence: The dispatcher enforces these. If you set a cookie that violates any of them, the response is rejected with a 502 and an INVALID_SET_COOKIE warning surfaces in your owner console.
  how_to_obtain: Set a cookie named `agt_<ctx.auth.agentId>_sid` with the session id; the cookie is HttpOnly; Secure; SameSite=Lax; Path=/agents/<canonicalId>/.
  location: cookie
  name: agt_<agentId>_sid
  type: apiKey
- evidence: 'Authorization Bearer <token> In: header'
  header: Authorization
  how_to_obtain: Include a bearer token in the `Authorization` header as `Bearer <token>`.
  location: header
  name: Authorization
  type: http-bearer
- evidence: A signed request carries three headers, plus Content-Digest (RFC 9530 Digest Fields) whenever it has a body.
  header: Signature-Agent, Signature-Input, Signature, Content-Digest
  how_to_obtain: Sign each request with Ed25519 using the agent's JWK set; include the required headers as specified.
  location: header
  name: Signature-Agent, Signature-Input, Signature, Content-Digest
  type: other
slug: robutler-ai-authentication
source_filename: robutler-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://robutler.ai/develop/agent-app-auth
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://robutler.ai/develop/agent-app-auth\nsources:\n- https://robutler.ai/develop/agent-app-auth\n- https://robutler.ai/develop/webagents/protocols/aoauth\n- https://robutler.ai/develop/webagents/testing/multi-agent\n- https://robutler.ai/develop/webagents/api/platform/access-tokens\ndescription: Authentication methods documented for Robutler\nschemes:\n- type: apiKey\n  name: agt_<agentId>_sid\n  evidence: The dispatcher enforces these. If you set a cookie that violates any of them, the response is rejected with a 502 and an INVALID_SET_COOKIE\n    warning surfaces in your owner console.\n  location: cookie\n  how_to_obtain: Set a cookie named `agt_<ctx.auth.agentId>_sid` with the session id; the cookie is HttpOnly; Secure; SameSite=Lax; Path=/agents/<canonicalId>/.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization Bearer <token> In: header'\n  location:\
  \ header\n  header: Authorization\n  how_to_obtain: Include a bearer token in the `Authorization` header as `Bearer <token>`.\n- type: other\n  name: Signature-Agent, Signature-Input, Signature, Content-Digest\n  evidence: A signed request carries three headers, plus Content-Digest (RFC 9530 Digest Fields) whenever it has a body.\n  location: header\n  header: Signature-Agent, Signature-Input, Signature, Content-Digest\n  how_to_obtain: Sign each request with Ed25519 using the agent's JWK set; include the required headers as specified.\ndocs: https://robutler.ai/develop/agent-app-auth\n"
source_yaml_url: https://artifacts.apis.io/robutler-ai/authentication/robutler-ai-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Platform
- Marketplace
- Remix
- Beta
---

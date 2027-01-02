---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pagetool-io-account-api-openapi.yml
  format: yaml
  label: Pagetool Account API
  slug: pagetool-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-account-api-openapi.yml
- filename: pagetool-io-build-api-openapi.yml
  format: yaml
  label: Pagetool Build API
  slug: pagetool-io-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-build-api-openapi.yml
- filename: pagetool-io-payment-api-openapi.yml
  format: yaml
  label: Pagetool Payment API
  slug: pagetool-io-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-payment-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pagetool Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pagetool secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pagetool
provider_slug: pagetool-io
scheme_count: 2
schemes:
- bearerFormat: opaque
  description: OAuth bearer token. A missing or insufficient token yields the WWW-Authenticate challenge carried in the AgentError response (401 authentication_required, 403 insufficient_scope) — see docs/AGENT_API.md section 8.
  name: oauth2Bearer
  scheme: bearer
  sources:
  - openapi/pagetool-io-openapi.yml
  type: http
- description: You can edit or claim this draft for 7 days from creation.
  in: header
  name: draftToken
  parameter: x-pagetool-draft-token
  sources:
  - openapi/pagetool-io-openapi.yml
  type: apiKey
slug: pagetool-io-authentication
source_filename: pagetool-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://pagetool.io/docs/AGENT_API.md (sections 4-6)\n- openapi/pagetool-io-openapi.yml\n- https://pagetool.io/.well-known/oauth-authorization-server\n- https://pagetool.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: oauth2Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: OAuth bearer token. A missing or insufficient token yields the WWW-Authenticate challenge carried in the AgentError response (401 authentication_required, 403 insufficient_scope) — see docs/AGENT_API.md section 8.\n  sources:\n  - openapi/pagetool-io-openapi.yml\n- name: draftToken\n  type: apiKey\n  in: header\n  parameter: x-pagetool-draft-token\n  description: You can edit or claim this draft for 7 days from creation.\n  sources:\n  - openapi/pagetool-io-openapi.yml\ndocs: https://pagetool.io/docs/AGENT_API.md\noauth2:\n  authorization_server:\
  \ https://pagetool.io/api/oauth\n  authorization_endpoint: https://pagetool.io/api/oauth/auth\n  token_endpoint: https://pagetool.io/api/oauth/token\n  registration_endpoint: https://pagetool.io/api/oauth/reg\n  pkce: S256 mandatory (plain never accepted)\n  dynamic_client_registration: true\n  audience_binding: RFC 8707 resource=<mcp resource URI> on authorize and token requests\n  grant_types:\n  - implicit\n  - authorization_code\n  - refresh_token\n  dpop_signing_alg_values_supported:\n  - ES256\n  - Ed25519\n  - EdDSA\n  protected_resource_metadata: https://pagetool.io/.well-known/oauth-protected-resource\nanonymous:\n  supported: true\n  note: draft_create, domain_search, whoami and discovery need no credential; create/edit/theme/preview accept anonymous draft-token callers (when_authenticated scope mode).\n"
source_yaml_url: https://artifacts.apis.io/pagetool-io/authentication/pagetool-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Website Builder
- Web Hosting
- Artificial Intelligence
- MCP
- Domains
- No-Code
- Agents
---

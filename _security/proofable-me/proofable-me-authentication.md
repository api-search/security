---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proofable-me-agents-api-openapi.yml
  format: yaml
  label: Proofable Agents API
  slug: proofable-me-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-agents-api-openapi.yml
- filename: proofable-me-gates-api-openapi.yml
  format: yaml
  label: Proofable Gates API
  slug: proofable-me-gates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-gates-api-openapi.yml
- filename: proofable-me-health-api-openapi.yml
  format: yaml
  label: Proofable Health API
  slug: proofable-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-health-api-openapi.yml
- filename: proofable-me-payments-api-openapi.yml
  format: yaml
  label: Proofable Payments API
  slug: proofable-me-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-payments-api-openapi.yml
- filename: proofable-me-profile-api-openapi.yml
  format: yaml
  label: Proofable Profile API
  slug: proofable-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-profile-api-openapi.yml
- filename: proofable-me-proofs-api-openapi.yml
  format: yaml
  label: Proofable Proofs API
  slug: proofable-me-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-proofs-api-openapi.yml
- filename: proofable-me-verification-api-openapi.yml
  format: yaml
  label: Proofable Verification API
  slug: proofable-me-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-verification-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Proofable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proofable declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Proofable
provider_slug: proofable-me
scheme_count: 2
schemes:
- authorize_url: https://proofable.me/oauth/authorize
  evidence: MCP clients authenticate via **OAuth 2.0 Authorization Code with PKCE**.
  flows:
  - authorization_code
  how_to_obtain: Register a client ID via DCR, then perform the Authorization Code with PKCE flow as documented.
  name: Proofable MCP OAuth
  scopes:
  - proofable:core
  - proofable:profile
  - proofable:secrets
  - offline_access
  type: oauth2
- evidence: 'The SDK sends `Authorization: Bearer <npk_...>`.'
  header: Authorization
  how_to_obtain: Create an access key (npk_*) in Profile → Account and use it as a Bearer token.
  location: header
  name: Proofable Access Key
  type: apiKey
slug: proofable-me-authentication
source_filename: proofable-me-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.proofable.me/verification/ownership-org-oauth.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.proofable.me/verification/ownership-org-oauth.md\nsources:\n- https://docs.proofable.me/verification/ownership-org-oauth.md\n- https://docs.proofable.me/mcp/oauth.md\n- https://docs.proofable.me/sdks/authentication.md\n- https://docs.proofable.me/api/authentication.md\nschemes:\n- type: oauth2\n  name: Proofable MCP OAuth\n  evidence: MCP clients authenticate via **OAuth 2.0 Authorization Code with PKCE**.\n  flows:\n  - authorization_code\n  authorize_url: https://proofable.me/oauth/authorize\n  scopes:\n  - proofable:core\n  - proofable:profile\n  - proofable:secrets\n  - offline_access\n  how_to_obtain: Register a client ID via DCR, then perform the Authorization Code with PKCE flow as documented.\n- type: apiKey\n  name: Proofable Access Key\n  evidence: 'The SDK sends `Authorization: Bearer <npk_...>`.'\n  location: header\n  header: Authorization\n  how_to_obtain:\
  \ Create an access key (npk_*) in Profile → Account and use it as a Bearer token.\ndocs: https://docs.proofable.me/verification/ownership-org-oauth.md\n"
source_yaml_url: https://artifacts.apis.io/proofable-me/authentication/proofable-me-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Identity
- Authorization
- Proof Layer
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prosp-cc-credits-api-openapi.yml
  format: yaml
  label: Prosp Credits API
  slug: prosp-cc-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-credits-api-openapi.yml
- filename: prosp-cc-discoveries-api-openapi.yml
  format: yaml
  label: Prosp Discoveries API
  slug: prosp-cc-discoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discoveries-api-openapi.yml
- filename: prosp-cc-discovery-api-openapi.yml
  format: yaml
  label: Prosp Discovery API
  slug: prosp-cc-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discovery-api-openapi.yml
- filename: prosp-cc-icps-api-openapi.yml
  format: yaml
  label: Prosp Icps API
  slug: prosp-cc-icps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-icps-api-openapi.yml
- filename: prosp-cc-message-intelligence-api-openapi.yml
  format: yaml
  label: Prosp Message Intelligence API
  slug: prosp-cc-message-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-message-intelligence-api-openapi.yml
- filename: prosp-cc-opportunities-api-openapi.yml
  format: yaml
  label: Prosp Opportunities API
  slug: prosp-cc-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-opportunities-api-openapi.yml
- filename: prosp-cc-prospects-api-openapi.yml
  format: yaml
  label: Prosp Prospects API
  slug: prosp-cc-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-prospects-api-openapi.yml
- filename: prosp-cc-system-api-openapi.yml
  format: yaml
  label: Prosp System API
  slug: prosp-cc-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-system-api-openapi.yml
- filename: prosp-cc-tenant-api-openapi.yml
  format: yaml
  label: Prosp Tenant API
  slug: prosp-cc-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-tenant-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prosp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prosp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Prosp
provider_slug: prosp-cc
scheme_count: 2
schemes:
- evidence: 'REST API, first call: exchange them for a Bearer token with the OAuth2 client-credentials grant, then call POST /api/v1/discoveries .'
  name: REST API
  type: oauth2
- evidence: 'Sign-in OAuth 2.1 authorization code with PKCE. The agent registers itself and opens a sign-in window: choose Continue with Telegram , or sign in with an e‑mailed one‑time code.'
  name: MCP server
  type: oauth2
slug: prosp-cc-authentication
source_filename: prosp-cc-authentication.yml
source_heading: Authentication Profile
source_url: https://prosp.cc/docs/pricing/
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prosp.cc/docs/pricing/\nsources:\n- https://prosp.cc/docs/pricing/\n- https://prosp.cc/agent-setup.txt\n- https://prosp.cc/docs/mcp\nschemes:\n- type: oauth2\n  name: REST API\n  evidence: 'REST API, first call: exchange them for a Bearer token with the OAuth2 client-credentials grant, then call POST /api/v1/discoveries\n    .'\n- type: oauth2\n  name: MCP server\n  evidence: 'Sign-in OAuth 2.1 authorization code with PKCE. The agent registers itself and opens a sign-in window: choose Continue with Telegram\n    , or sign in with an e‑mailed one‑time code.'\ndocs: https://prosp.cc/docs/pricing/\n"
source_yaml_url: https://artifacts.apis.io/prosp-cc/authentication/prosp-cc-authentication.yml
summary_line: 2 schemes
tags:
- Company
- B2B
- Sales
- Outreach
- Market Research
---

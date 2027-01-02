---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fidacy-com-agents-api-openapi.yml
  format: yaml
  label: Fidacy Agents API
  slug: fidacy-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-agents-api-openapi.yml
- filename: fidacy-com-api-keys-api-openapi.yml
  format: yaml
  label: Fidacy API Keys API
  slug: fidacy-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-api-keys-api-openapi.yml
- filename: fidacy-com-assess-api-openapi.yml
  format: yaml
  label: Fidacy Assess API
  slug: fidacy-com-assess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-assess-api-openapi.yml
- filename: fidacy-com-audit-api-openapi.yml
  format: yaml
  label: Fidacy Audit API
  slug: fidacy-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-audit-api-openapi.yml
- filename: fidacy-com-mandates-api-openapi.yml
  format: yaml
  label: Fidacy Mandates API
  slug: fidacy-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-mandates-api-openapi.yml
- filename: fidacy-com-policies-api-openapi.yml
  format: yaml
  label: Fidacy Policies API
  slug: fidacy-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-policies-api-openapi.yml
- filename: fidacy-com-public-api-openapi.yml
  format: yaml
  label: Fidacy Public API
  slug: fidacy-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-public-api-openapi.yml
- filename: fidacy-com-webhooks-api-openapi.yml
  format: yaml
  label: Fidacy Webhooks API
  slug: fidacy-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods documented for Fidacy
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fidacy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fidacy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fidacy
provider_slug: fidacy-com
scheme_count: 2
schemes:
- authorize_url: https://mcp.fidacy.com/mcp
  evidence: OAuth 2.1 with PKCE (S256) and dynamic client registration.
  flows:
  - authorization_code
  how_to_obtain: Approve in the Fidacy console; the consent flow runs in the browser and mints an API key scoped to assess:write, assess:read, and audit:read.
  name: Hosted MCP (OAuth)
  scopes:
  - assess:write
  - assess:read
  - audit:read
  type: oauth2
- evidence: 'Send it on every request, either way: Authorization: Bearer fky_live_x8Qd…'
  header: Authorization
  how_to_obtain: Create an API key in the Fidacy console; the raw secret is shown once and cannot be recovered.
  location: header
  name: API key (Bearer)
  scopes:
  - assess:write
  - assess:read
  - audit:read
  - agents:read
  - agents:write
  - policy:read
  - policy:write
  - webhooks:read
  - webhooks:write
  - gdpr:erase
  - keys:read
  - keys:write
  type: http-bearer
slug: fidacy-com-authentication
source_filename: fidacy-com-authentication.yml
source_heading: Authentication Profile
source_url: https://fidacy.com/docs/hosted-mcp
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://fidacy.com/docs/hosted-mcp\nsources:\n- https://fidacy.com/docs/hosted-mcp\n- https://fidacy.com/docs/authentication\n- https://fidacy.com/docs/quickstart\n- https://fidacy.com/docs/agent-quickstart\ndescription: Authentication methods documented for Fidacy\nschemes:\n- type: oauth2\n  name: Hosted MCP (OAuth)\n  evidence: OAuth 2.1 with PKCE (S256) and dynamic client registration.\n  flows:\n  - authorization_code\n  authorize_url: https://mcp.fidacy.com/mcp\n  scopes:\n  - assess:write\n  - assess:read\n  - audit:read\n  how_to_obtain: Approve in the Fidacy console; the consent flow runs in the browser and mints an API key scoped to assess:write, assess:read,\n    and audit:read.\n- type: http-bearer\n  name: API key (Bearer)\n  evidence: 'Send it on every request, either way: Authorization: Bearer fky_live_x8Qd…'\n  location: header\n  header: Authorization\n  scopes:\n\
  \  - assess:write\n  - assess:read\n  - audit:read\n  - agents:read\n  - agents:write\n  - policy:read\n  - policy:write\n  - webhooks:read\n  - webhooks:write\n  - gdpr:erase\n  - keys:read\n  - keys:write\n  how_to_obtain: Create an API key in the Fidacy console; the raw secret is shown once and cannot be recovered.\ndocs: https://fidacy.com/docs/hosted-mcp\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/fidacy-com/authentication/fidacy-com-authentication.yml
summary_line: 2 schemes
tags:
- AI
- Security
- Platform
- Enterprise
- Authority
---

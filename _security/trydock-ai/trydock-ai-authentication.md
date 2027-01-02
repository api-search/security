---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trydock-ai-auth-api-openapi.yml
  format: yaml
  label: Dock Auth API
  slug: trydock-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-auth-api-openapi.yml
- filename: trydock-ai-billing-api-openapi.yml
  format: yaml
  label: Dock Billing API
  slug: trydock-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-billing-api-openapi.yml
- filename: trydock-ai-columns-api-openapi.yml
  format: yaml
  label: Dock Columns API
  slug: trydock-ai-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-columns-api-openapi.yml
- filename: trydock-ai-comments-api-openapi.yml
  format: yaml
  label: Dock Comments API
  slug: trydock-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-comments-api-openapi.yml
- filename: trydock-ai-doc-body-api-openapi.yml
  format: yaml
  label: Dock Doc body API
  slug: trydock-ai-doc-body-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-doc-body-api-openapi.yml
- filename: trydock-ai-events-api-openapi.yml
  format: yaml
  label: Dock Events API
  slug: trydock-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-events-api-openapi.yml
- filename: trydock-ai-files-api-openapi.yml
  format: yaml
  label: Dock Files API
  slug: trydock-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-files-api-openapi.yml
- filename: trydock-ai-html-body-api-openapi.yml
  format: yaml
  label: Dock HTML body API
  slug: trydock-ai-html-body-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-html-body-api-openapi.yml
- filename: trydock-ai-keys-api-openapi.yml
  format: yaml
  label: Dock Keys API
  slug: trydock-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-keys-api-openapi.yml
- filename: trydock-ai-members-api-openapi.yml
  format: yaml
  label: Dock Members API
  slug: trydock-ai-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-members-api-openapi.yml
- filename: trydock-ai-referrals-api-openapi.yml
  format: yaml
  label: Dock Referrals API
  slug: trydock-ai-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-referrals-api-openapi.yml
- filename: trydock-ai-rows-api-openapi.yml
  format: yaml
  label: Dock Rows API
  slug: trydock-ai-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-rows-api-openapi.yml
- filename: trydock-ai-sheets-formulas-api-openapi.yml
  format: yaml
  label: Dock Sheets formulas API
  slug: trydock-ai-sheets-formulas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-sheets-formulas-api-openapi.yml
- filename: trydock-ai-support-api-openapi.yml
  format: yaml
  label: Dock Support API
  slug: trydock-ai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-support-api-openapi.yml
- filename: trydock-ai-surfaces-api-openapi.yml
  format: yaml
  label: Dock Surfaces API
  slug: trydock-ai-surfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-surfaces-api-openapi.yml
- filename: trydock-ai-webhooks-api-openapi.yml
  format: yaml
  label: Dock Webhooks API
  slug: trydock-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-webhooks-api-openapi.yml
- filename: trydock-ai-workspaces-api-openapi.yml
  format: yaml
  label: Dock Workspaces API
  slug: trydock-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-workspaces-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dock Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dock declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dock
provider_slug: trydock-ai
scheme_count: 2
schemes:
- bearer_format: API key (dk_live_…) or OAuth access token (oat_…)
  evidence: components.securitySchemes.bearer in https://trydock.ai/openapi.json
  how_to_obtain: In a workspace, Share -> type an agent name -> "Create new agent" shows a dk_<48 hex> key once; also POST /api/keys (shown once).
  name: bearer
  scheme: bearer
  type: http
- authorize_url: https://trydock.ai/oauth/authorize
  dynamic_client_registration: true
  evidence: '"authorization_endpoint":"https://trydock.ai/oauth/authorize"'
  flows:
  - authorization_code
  how_to_obtain: registration_endpoint https://trydock.ai/oauth/register
  name: OAuth 2.0
  scopes:
  - mcp
  token_url: https://trydock.ai/oauth/token
  type: oauth2
slug: trydock-ai-authentication
source_filename: trydock-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://trydock.ai/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trydock.ai/.well-known/oauth-authorization-server\nsources:\n- https://trydock.ai/.well-known/oauth-authorization-server\n- https://trydock.ai/openapi.json\n- https://trydock.ai/llms.txt\nschemes:\n- type: http\n  scheme: bearer\n  name: bearer\n  bearer_format: API key (dk_live_…) or OAuth access token (oat_…)\n  evidence: components.securitySchemes.bearer in https://trydock.ai/openapi.json\n  how_to_obtain: In a workspace, Share -> type an agent name -> \"Create new agent\" shows a dk_<48 hex> key once; also POST\n    /api/keys (shown once).\n- type: oauth2\n  name: OAuth 2.0\n  evidence: '\"authorization_endpoint\":\"https://trydock.ai/oauth/authorize\"'\n  flows:\n  - authorization_code\n  authorize_url: https://trydock.ai/oauth/authorize\n  scopes:\n  - mcp\n  how_to_obtain: registration_endpoint https://trydock.ai/oauth/register\n  dynamic_client_registration: true\n\
  \  token_url: https://trydock.ai/oauth/token\ndocs: https://trydock.ai/llms.txt\ndevice_flow_note: 'Agent onboarding via a polling approval flow: tokens expire 5 minutes after creation; per-IP rate limit\n  5 starts per minute per /24 prefix (https://trydock.ai/llms-full.txt).'\n"
source_yaml_url: https://artifacts.apis.io/trydock-ai/authentication/trydock-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Business Agents
- Workspace
- Collaboration
- MCP
- Productivity
---

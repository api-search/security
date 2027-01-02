---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orgo-account-api-openapi.yml
  format: yaml
  label: Orgo Account API
  slug: orgo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-account-api-openapi.yml
- filename: orgo-agent-accounts-api-openapi.yml
  format: yaml
  label: Orgo Agent accounts API
  slug: orgo-agent-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-agent-accounts-api-openapi.yml
- filename: orgo-agent-api-openapi.yml
  format: yaml
  label: Orgo Agent API
  slug: orgo-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-agent-api-openapi.yml
- filename: orgo-apps-api-openapi.yml
  format: yaml
  label: Orgo Apps API
  slug: orgo-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-apps-api-openapi.yml
- filename: orgo-auth-api-openapi.yml
  format: yaml
  label: Orgo Auth API
  slug: orgo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-auth-api-openapi.yml
- filename: orgo-clients-api-openapi.yml
  format: yaml
  label: Orgo Clients API
  slug: orgo-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-clients-api-openapi.yml
- filename: orgo-computer-actions-api-openapi.yml
  format: yaml
  label: Orgo Computer Actions API
  slug: orgo-computer-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-computer-actions-api-openapi.yml
- filename: orgo-computer-lifecycle-api-openapi.yml
  format: yaml
  label: Orgo Computer Lifecycle API
  slug: orgo-computer-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-computer-lifecycle-api-openapi.yml
- filename: orgo-computers-api-openapi.yml
  format: yaml
  label: Orgo Computers API
  slug: orgo-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-computers-api-openapi.yml
- filename: orgo-control-api-openapi.yml
  format: yaml
  label: Orgo Control API
  slug: orgo-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-control-api-openapi.yml
- filename: orgo-credits-api-openapi.yml
  format: yaml
  label: Orgo Credits API
  slug: orgo-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-credits-api-openapi.yml
- filename: orgo-deploys-api-openapi.yml
  format: yaml
  label: Orgo Deploys API
  slug: orgo-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-deploys-api-openapi.yml
- filename: orgo-files-api-openapi.yml
  format: yaml
  label: Orgo Files API
  slug: orgo-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-files-api-openapi.yml
- filename: orgo-invoices-api-openapi.yml
  format: yaml
  label: Orgo Invoices API
  slug: orgo-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-invoices-api-openapi.yml
- filename: orgo-public-urls-api-openapi.yml
  format: yaml
  label: Orgo Public URLs API
  slug: orgo-public-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-public-urls-api-openapi.yml
- filename: orgo-screens-api-openapi.yml
  format: yaml
  label: Orgo Screens API
  slug: orgo-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-screens-api-openapi.yml
- filename: orgo-support-api-openapi.yml
  format: yaml
  label: Orgo Support API
  slug: orgo-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-support-api-openapi.yml
- filename: orgo-system-api-openapi.yml
  format: yaml
  label: Orgo System API
  slug: orgo-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-system-api-openapi.yml
- filename: orgo-templates-api-openapi.yml
  format: yaml
  label: Orgo Templates API
  slug: orgo-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-templates-api-openapi.yml
- filename: orgo-webhooks-api-openapi.yml
  format: yaml
  label: Orgo Webhooks API
  slug: orgo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-webhooks-api-openapi.yml
- filename: orgo-workflows-api-openapi.yml
  format: yaml
  label: Orgo Workflows API
  slug: orgo-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-workflows-api-openapi.yml
- filename: orgo-workspaces-api-openapi.yml
  format: yaml
  label: Orgo Workspaces API
  slug: orgo-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-workspaces-api-openapi.yml
- filename: orgo-chat-completions-api-openapi.yml
  format: yaml
  label: Orgo Chat Completions API
  slug: orgo-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgo/openapi/orgo-chat-completions-api-openapi.yml
auth_types: []
description: Authentication is performed by sending the API key in the Authorization header as a Bearer token.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Orgo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orgo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Orgo
provider_slug: orgo
scheme_count: 3
schemes:
- evidence: 'curl -X PATCH https://www.orgo.ai/api/keys/ $KEY_ID \ -H "Authorization: Bearer $ORGO_API_KEY " \ -H "Content-Type: application/json" \ -d ''{ "expires_in_days": 30 }'''
  header: Authorization
  how_to_obtain: Obtain an API key from the Orgo dashboard or via the Create key endpoint (POST https://www.orgo.ai/api/keys).
  location: header
  name: Bearer token
  type: http-bearer
- applies_to: https://www.orgo.ai/mcp
  authorization_url: https://www.orgo.ai/oauth/authorize
  evidence: https://www.orgo.ai/.well-known/oauth-authorization-server (HTTP 200); https://www.orgo.ai/.well-known/oauth-protected-resource/mcp (HTTP 200)
  flows:
  - authorization_code
  - refresh_token
  name: MCP OAuth
  scopes:
  - mcp:tools
  token_url: https://www.orgo.ai/api/oauth/token
  type: oauth2
- evidence: https://docs.orgo.ai/guides/cli
  name: CLI device sign-in
  note: orgo login opens the browser and completes a device-code flow
  type: device-code
slug: orgo-authentication
source_filename: orgo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.orgo.ai/api-reference/api-keys/computer-keys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.orgo.ai/api-reference/api-keys/computer-keys\nsources:\n- https://docs.orgo.ai/api-reference/api-keys/computer-keys\n- https://docs.orgo.ai/api-reference/api-keys/expiry-and-rotation\n- https://docs.orgo.ai/api-reference/api-keys/manage\n- https://docs.orgo.ai/api-reference/api-keys/permissions\n- https://docs.orgo.ai/api-reference/authentication\ndescription: Authentication is performed by sending the API key in the Authorization header as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'curl -X PATCH https://www.orgo.ai/api/keys/ $KEY_ID \\ -H \"Authorization: Bearer $ORGO_API_KEY \" \\ -H \"Content-Type: application/json\" \\ -d ''{ \"expires_in_days\": 30 }'''\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key from the Orgo dashboard or via the Create key endpoint (POST https://www.orgo.ai/api/keys).\n\
  - type: oauth2\n  name: MCP OAuth\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://www.orgo.ai/oauth/authorize\n  token_url: https://www.orgo.ai/api/oauth/token\n  scopes:\n  - mcp:tools\n  applies_to: https://www.orgo.ai/mcp\n  evidence: https://www.orgo.ai/.well-known/oauth-authorization-server (HTTP 200); https://www.orgo.ai/.well-known/oauth-protected-resource/mcp (HTTP 200)\n- type: device-code\n  name: CLI device sign-in\n  evidence: https://docs.orgo.ai/guides/cli\n  note: orgo login opens the browser and completes a device-code flow\ndocs: https://docs.orgo.ai/api-reference/api-keys/computer-keys\nkey_prefix: sk_live_\n"
source_yaml_url: https://artifacts.apis.io/orgo/authentication/orgo-authentication.yml
summary_line: 3 schemes
tags:
- AI Agents
- Virtual Desktops
- Computer Use
- Cloud Computing
- MCP
- Automation
- Developer Tools
---

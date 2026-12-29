---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: querya-io-admin-api-openapi.yml
  format: yaml
  label: Querya Admin API
  slug: querya-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-admin-api-openapi.yml
- filename: querya-io-agent-api-openapi.yml
  format: yaml
  label: Querya Agent API
  slug: querya-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-agent-api-openapi.yml
- filename: querya-io-automation-api-openapi.yml
  format: yaml
  label: Querya Automation API
  slug: querya-io-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-automation-api-openapi.yml
- filename: querya-io-billing-api-openapi.yml
  format: yaml
  label: Querya Billing API
  slug: querya-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-billing-api-openapi.yml
- filename: querya-io-changelog-api-openapi.yml
  format: yaml
  label: Querya Changelog API
  slug: querya-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-changelog-api-openapi.yml
- filename: querya-io-connect-api-openapi.yml
  format: yaml
  label: Querya Connect API
  slug: querya-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-connect-api-openapi.yml
- filename: querya-io-connectors-api-openapi.yml
  format: yaml
  label: Querya Connectors API
  slug: querya-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-connectors-api-openapi.yml
- filename: querya-io-health-api-openapi.yml
  format: yaml
  label: Querya Health API
  slug: querya-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-health-api-openapi.yml
- filename: querya-io-invites-api-openapi.yml
  format: yaml
  label: Querya Invites API
  slug: querya-io-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-invites-api-openapi.yml
- filename: querya-io-notifications-api-openapi.yml
  format: yaml
  label: Querya Notifications API
  slug: querya-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-notifications-api-openapi.yml
- filename: querya-io-onboarding-api-openapi.yml
  format: yaml
  label: Querya Onboarding API
  slug: querya-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-onboarding-api-openapi.yml
- filename: querya-io-panel-api-openapi.yml
  format: yaml
  label: Querya Panel API
  slug: querya-io-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-panel-api-openapi.yml
- filename: querya-io-site-api-openapi.yml
  format: yaml
  label: Querya Site API
  slug: querya-io-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-site-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Querya Authentication
name_suffix: Authentication
oauth_flows: []
overview: Querya secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Querya
provider_slug: querya-io
scheme_count: 2
schemes:
- applies_to: REST API (https://api.querya.io/v1)
  description: 'Docs: "Account data and actions require a signed-in session using the qy_session cookie. Browser requests must include credentials; write requests must come from Querya''s own origin. A 401 response means you need to sign in again."'
  in: cookie
  name: cookie
  parameter: qy_session
  sources:
  - openapi/querya-io-openapi.yml
  - https://querya.io/docs/
  type: apiKey
- applies_to: MCP server (https://mcp.querya.io/mcp)
  authorization_servers:
  - https://auth.querya.io
  bearer_methods_supported:
  - header
  description: Remote MCP over Streamable HTTP with OAuth. The user signs in with Google; the Google consent screen shows "Filtripixel", the Extractify app. The user then picks which Google Ads accounts to connect and whether each one allows writes.
  name: mcp-oauth
  protected_resource_metadata: https://mcp.querya.io/.well-known/oauth-protected-resource
  scopes:
  - ads.read
  - ads.write
  sources:
  - https://querya.io/docs/
  - https://querya.io/mcp/
  - https://mcp.querya.io/.well-known/oauth-protected-resource
  type: oauth2
slug: querya-io-authentication
source_filename: querya-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://querya.io/docs/\ndocs: https://querya.io/docs/\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - cookie\n  note: The REST API uses a session cookie. The MCP server uses OAuth with Google sign-in. Per https://querya.io/developers/, there is no developer API key.\nschemes:\n- name: cookie\n  type: apiKey\n  in: cookie\n  parameter: qy_session\n  applies_to: REST API (https://api.querya.io/v1)\n  description: \"Docs: \\\"Account data and actions require a signed-in session using the qy_session cookie. Browser requests must include credentials; write requests must come from Querya's own origin. A 401 response means you need to sign in again.\\\"\"\n  sources:\n  - openapi/querya-io-openapi.yml\n  - https://querya.io/docs/\n- name: mcp-oauth\n  type: oauth2\n  applies_to: MCP server (https://mcp.querya.io/mcp)\n  description: Remote MCP over Streamable HTTP with OAuth. The user signs in with Google; the Google\
  \ consent screen shows \"Filtripixel\", the Extractify app. The user then picks which Google Ads accounts to connect and whether each one allows writes.\n  authorization_servers:\n  - https://auth.querya.io\n  bearer_methods_supported:\n  - header\n  scopes:\n  - ads.read\n  - ads.write\n  protected_resource_metadata: https://mcp.querya.io/.well-known/oauth-protected-resource\n  sources:\n  - https://querya.io/docs/\n  - https://querya.io/mcp/\n  - https://mcp.querya.io/.well-known/oauth-protected-resource\nnon_interactive: false\nnote: Both schemes need an interactive Google sign-in. The developer page says \"The MCP server uses OAuth rather than a newly generated developer API key.\"\n"
source_yaml_url: https://artifacts.apis.io/querya-io/authentication/querya-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Google Ads
- Advertising
- Model Context Protocol
- AI Assistants
- Marketing
- WhatsApp
---

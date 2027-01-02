---
anonymous_access: false
api_key_in: []
api_specs:
- filename: terac-feasibility-api-openapi.yml
  format: yaml
  label: Terac Feasibility API
  slug: terac-feasibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-feasibility-api-openapi.yml
- filename: terac-filters-api-openapi.yml
  format: yaml
  label: Terac Filters API
  slug: terac-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-filters-api-openapi.yml
- filename: terac-hours-api-openapi.yml
  format: yaml
  label: Terac Hours API
  slug: terac-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-hours-api-openapi.yml
- filename: terac-opportunities-api-openapi.yml
  format: yaml
  label: Terac Opportunities API
  slug: terac-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-opportunities-api-openapi.yml
- filename: terac-organizations-api-openapi.yml
  format: yaml
  label: Terac Organizations API
  slug: terac-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-organizations-api-openapi.yml
- filename: terac-projects-api-openapi.yml
  format: yaml
  label: Terac Projects API
  slug: terac-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-projects-api-openapi.yml
- filename: terac-submissions-api-openapi.yml
  format: yaml
  label: Terac Submissions API
  slug: terac-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-submissions-api-openapi.yml
- filename: terac-webhooks-api-openapi.yml
  format: yaml
  label: Terac Webhooks API
  slug: terac-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-webhooks-api-openapi.yml
auth_types: []
description: Terac API authentication uses API keys passed as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Terac Authentication
name_suffix: Authentication
oauth_flows: []
overview: Terac declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Terac
provider_slug: terac
scheme_count: 2
schemes:
- evidence: 'All requests require an API key passed via the Authorization header: Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  how_to_obtain: Generate and manage API keys from your organization settings in the Terac dashboard.
  location: header
  name: Bearer
  type: http-bearer
- applies_to: https://terac.com/api/mcp
  authorization_server: https://terac.com/api/auth
  docs: https://terac.com/docs/researchers/mcp/install
  dynamic_client_registration: https://terac.com/api/auth/oauth2/register
  evidence: OAuth is a browser-based login with no key to manage. It is supported by clients that implement the MCP OAuth flow
  metadata: https://terac.com/.well-known/oauth-authorization-server
  name: MCP OAuth
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: terac-authentication
source_filename: terac-authentication.yml
source_heading: Authentication Profile
source_url: https://terac.com/docs/developers/guides/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://terac.com/docs/developers/guides/authentication\nsources:\n- https://terac.com/docs/developers/guides/authentication\n- https://terac.com/docs/developers/reference/getWebhookSubscriptionSecret\n- https://terac.com/docs/developers/reference/rotateWebhookSubscriptionSecret\n- https://terac.com/docs/developers/guides\ndescription: Terac API authentication uses API keys passed as Bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'All requests require an API key passed via the Authorization header: Authorization: Bearer YOUR_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate and manage API keys from your organization settings in the Terac dashboard.\n- type: oauth2\n  name: MCP OAuth\n  applies_to: https://terac.com/api/mcp\n  authorization_server: https://terac.com/api/auth\n  metadata: https://terac.com/.well-known/oauth-authorization-server\n\
  \  dynamic_client_registration: https://terac.com/api/auth/oauth2/register\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  evidence: OAuth is a browser-based login with no key to manage. It is supported by clients that implement the MCP OAuth flow\n  docs: https://terac.com/docs/researchers/mcp/install\ndocs: https://terac.com/docs/developers/guides/authentication\napi_keys:\n  scope: organization\n  management: organization settings in the Terac dashboard\n  docs: https://terac.com/docs/researchers/integrations/api-keys\n  sandbox: sandbox organizations have their own keys\n"
source_yaml_url: https://artifacts.apis.io/terac/authentication/terac-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Market Research
- User Research
- Human Data
- AI Training
- Expert Network
- Participant Recruitment
- MCP
- Webhook
---

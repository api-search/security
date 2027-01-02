---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rescuetime-resource-openapi-generated.yml
  format: yaml
  label: RescueTime Resource API
  slug: resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rescuetime/openapi/_ae-authored/rescuetime-resource-openapi-generated.yml
- filename: rescuetime-analytic-data-openapi-generated.yml
  format: yaml
  label: RescueTime Analytic Data API
  slug: analytic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rescuetime/openapi/_ae-authored/rescuetime-analytic-data-openapi-generated.yml
auth_types: []
description: API keys (Bearer header recommended, legacy key query parameter, browser session) for the Resource and Analytic Data APIs; OAuth2 authorization code for third-party applications; OAuth 2.1 with PKCE and dynamic client registration, or a read-only MCP API key, for the MCP server.
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: RescueTime Authentication
name_suffix: Authentication
oauth_flows: []
overview: RescueTime declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: RescueTime
provider_slug: rescuetime
scheme_count: 6
schemes:
- applies_to:
  - RescueTime Resource API
  - RescueTime Analytic Data API
  evidence: The recommended way to authenticate is by sending your API key as a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create a key on the API key management page (https://www.rescuetime.com/rtx/settings/api/key_management).
  location: header
  name: API key as Bearer token
  type: http-bearer
- applies_to:
  - RescueTime Resource API
  - RescueTime Analytic Data API
  evidence: For backward compatibility, you can also pass your API key as a query parameter named key in the URL.
  location: query
  name: Query parameter key (legacy)
  parameter: key
  type: apiKey
- applies_to:
  - RescueTime Resource API
  evidence: If you're making API requests from a browser where the user is already logged into RescueTime, the session cookie will automatically authenticate the request.
  location: cookie
  name: Browser session
  type: session-cookie
- applies_to:
  - RescueTime Analytic Data API (/api/oauth/data)
  auth_code_expiry: 10 minutes
  docs: https://www.rescuetime.com/rtx/developers
  flows:
    authorizationCode:
      authorizationUrl: https://www.rescuetime.com/oauth/authorize
      tokenUrl: https://www.rescuetime.com/oauth/token
  name: OAuth2 authorization code
  onboarding: Please contact us and we'll work with you to set up an OAuth2 application.
  scopes_ref: scopes/rescuetime-scopes.yml
  type: oauth2
- applies_to:
  - RescueTime MCP Server
  evidence: RescueTime registers these as public clients and requires Authorization Code with S256 PKCE.
  metadata: https://www.rescuetime.com/.well-known/oauth-authorization-server
  name: MCP OAuth 2.1 (PKCE S256, dynamic client registration)
  protected_resource: https://www.rescuetime.com/.well-known/oauth-protected-resource
  resource: https://www.rescuetime.com/mcp
  type: oauth2
- applies_to:
  - RescueTime MCP Server
  evidence: 'MCP API keys are read-only: they can inspect current focus state but cannot use the focus-control or categorization tools.'
  header: Authorization
  location: header
  name: MCP API key (read-only)
  type: http-bearer
slug: rescuetime-authentication
source_filename: rescuetime-authentication.yml
source_heading: Authentication Profile
source_url: https://www.rescuetime.com/api-docs/authentication
source_yaml: "name: RescueTime authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.rescuetime.com/api-docs/authentication\nsources:\n- https://www.rescuetime.com/api-docs/authentication\n- https://www.rescuetime.com/rtx/developers\n- https://www.rescuetime.com/mcp-guide\n- https://www.rescuetime.com/.well-known/oauth-authorization-server\n- https://www.rescuetime.com/.well-known/oauth-protected-resource\n- https://help.rescuetime.com/article/375-secure-with-two-factor-authentication\n- https://help.rescuetime.com/article/464-getting-your-api-key\n- https://help.rescuetime.com/category/201-getting-started\n- https://help.rescuetime.com/category/211-mobile-apps\ndocs: https://www.rescuetime.com/api-docs/authentication\ndescription: API keys (Bearer header recommended, legacy key query parameter, browser session) for the Resource and Analytic Data APIs; OAuth2 authorization code for third-party applications; OAuth 2.1\n  with PKCE and dynamic client registration,\
  \ or a read-only MCP API key, for the MCP server.\nschemes:\n- type: http-bearer\n  name: API key as Bearer token\n  location: header\n  header: Authorization\n  evidence: The recommended way to authenticate is by sending your API key as a Bearer token in the Authorization header.\n  how_to_obtain: Create a key on the API key management page (https://www.rescuetime.com/rtx/settings/api/key_management).\n  applies_to:\n  - RescueTime Resource API\n  - RescueTime Analytic Data API\n- type: apiKey\n  name: Query parameter key (legacy)\n  location: query\n  parameter: key\n  evidence: For backward compatibility, you can also pass your API key as a query parameter named key in the URL.\n  applies_to:\n  - RescueTime Resource API\n  - RescueTime Analytic Data API\n- type: session-cookie\n  name: Browser session\n  location: cookie\n  evidence: If you're making API requests from a browser where the user is already logged into RescueTime, the session cookie will automatically authenticate the\
  \ request.\n  applies_to:\n  - RescueTime Resource API\n- type: oauth2\n  name: OAuth2 authorization code\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.rescuetime.com/oauth/authorize\n      tokenUrl: https://www.rescuetime.com/oauth/token\n  onboarding: Please contact us and we'll work with you to set up an OAuth2 application.\n  auth_code_expiry: 10 minutes\n  docs: https://www.rescuetime.com/rtx/developers\n  scopes_ref: scopes/rescuetime-scopes.yml\n  applies_to:\n  - RescueTime Analytic Data API (/api/oauth/data)\n- type: oauth2\n  name: MCP OAuth 2.1 (PKCE S256, dynamic client registration)\n  metadata: https://www.rescuetime.com/.well-known/oauth-authorization-server\n  protected_resource: https://www.rescuetime.com/.well-known/oauth-protected-resource\n  resource: https://www.rescuetime.com/mcp\n  evidence: RescueTime registers these as public clients and requires Authorization Code with S256 PKCE.\n  applies_to:\n  - RescueTime MCP Server\n- type: http-bearer\n\
  \  name: MCP API key (read-only)\n  location: header\n  header: Authorization\n  evidence: 'MCP API keys are read-only: they can inspect current focus state but cannot use the focus-control or categorization tools.'\n  applies_to:\n  - RescueTime MCP Server\nerrors:\n  '401': '{\"error\": \"Unauthorized\", \"message\": \"Invalid API key\"}'\n  '403': '{\"error\": \"Forbidden\", \"message\": \"You don''t have permission to access this resource\"}'\n"
source_yaml_url: https://artifacts.apis.io/rescuetime/authentication/rescuetime-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Time Tracking
- Productivity
- Focus
- Timesheets
- MCP
- Analytics
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thebridge-dev-account-api-openapi.yml
  format: yaml
  label: The Bridge Account API
  slug: thebridge-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-account-api-openapi.yml
- filename: thebridge-dev-admin-api-openapi.yml
  format: yaml
  label: The Bridge Admin API
  slug: thebridge-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-admin-api-openapi.yml
- filename: thebridge-dev-auth-api-openapi.yml
  format: yaml
  label: The Bridge Auth API
  slug: thebridge-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-auth-api-openapi.yml
- filename: thebridge-dev-auth-federation-api-openapi.yml
  format: yaml
  label: The Bridge Auth Federation API
  slug: thebridge-dev-auth-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-auth-federation-api-openapi.yml
- filename: thebridge-dev-cli-workspace-api-openapi.yml
  format: yaml
  label: The Bridge Cli Workspace API
  slug: thebridge-dev-cli-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-cli-workspace-api-openapi.yml
- filename: thebridge-dev-cloud-views-api-openapi.yml
  format: yaml
  label: The Bridge Cloud Views API
  slug: thebridge-dev-cloud-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-cloud-views-api-openapi.yml
- filename: thebridge-dev-evalevents-api-openapi.yml
  format: yaml
  label: The Bridge Eval Events API
  slug: thebridge-dev-evalevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-evalevents-api-openapi.yml
- filename: thebridge-dev-event-log-api-openapi.yml
  format: yaml
  label: The Bridge Event Log API
  slug: thebridge-dev-event-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-event-log-api-openapi.yml
- filename: thebridge-dev-internal-api-openapi.yml
  format: yaml
  label: The Bridge Internal API
  slug: thebridge-dev-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-internal-api-openapi.yml
- filename: thebridge-dev-mcp-api-openapi.yml
  format: yaml
  label: The Bridge MCP API
  slug: thebridge-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-mcp-api-openapi.yml
- filename: thebridge-dev-realtime-api-openapi.yml
  format: yaml
  label: The Bridge Realtime API
  slug: thebridge-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-realtime-api-openapi.yml
- filename: thebridge-dev-session-api-openapi.yml
  format: yaml
  label: The Bridge Session API
  slug: thebridge-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-session-api-openapi.yml
- filename: thebridge-dev-tracking-api-openapi.yml
  format: yaml
  label: The Bridge Tracking API
  slug: thebridge-dev-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-tracking-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: The Bridge Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Bridge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The Bridge
provider_slug: thebridge-dev
scheme_count: 2
schemes:
- evidence: 'curl https://api.bridge.dev/v1/users \ -H "Authorization: Bearer sk_live_…"'
  header: Authorization
  location: header
  name: Bearer token
  type: apiKey
- authorize_url: https://api.thebridge.dev/auth/authorize
  evidence: You initiate the login process by redirecting the user to the /authorize endpoint (or the simpler shorthand /url/login and /url/signup endpoints).
  flows:
  - authorization_code
  how_to_obtain: Redirect the user agent to the /authorize endpoint with required query parameters (client_id, response_type=code, redirect_uri, scope, etc.) and exchange the returned code at the /token endpoint for access and ID tokens.
  name: OAuth 2.0
  scopes:
  - openid
  - profile
  - email
  - tenant
  type: oauth2
slug: thebridge-dev-authentication
source_filename: thebridge-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://thebridge.dev/identity
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://thebridge.dev/identity\nsources:\n- https://thebridge.dev/identity\n- https://thebridge.dev/docs/api-reference/authentication/\n- https://thebridge.dev/docs/auth/\n- https://thebridge.dev/docs/auth/securing/route-guards/\nschemes:\n- type: apiKey\n  name: Bearer token\n  evidence: 'curl https://api.bridge.dev/v1/users \\ -H \"Authorization: Bearer sk_live_…\"'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth 2.0\n  evidence: You initiate the login process by redirecting the user to the /authorize endpoint (or the simpler shorthand /url/login and /url/signup\n    endpoints).\n  flows:\n  - authorization_code\n  authorize_url: https://api.thebridge.dev/auth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - tenant\n  how_to_obtain: Redirect the user agent to the /authorize endpoint with required query parameters (client_id, response_type=code,\
  \ redirect_uri,\n    scope, etc.) and exchange the returned code at the /token endpoint for access and ID tokens.\ndocs: https://thebridge.dev/identity\n"
source_yaml_url: https://artifacts.apis.io/thebridge-dev/authentication/thebridge-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Authentication
- Payments
- Subscription
- Feature Flags
- Developer Platform
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: portoperatingsystem-com-access-control-api-openapi.yml
  format: yaml
  label: Port OS Access control API
  slug: portoperatingsystem-com-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-access-control-api-openapi.yml
- filename: portoperatingsystem-com-auth-links-api-openapi.yml
  format: yaml
  label: Port OS Auth Links API
  slug: portoperatingsystem-com-auth-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-auth-links-api-openapi.yml
- filename: portoperatingsystem-com-clients-api-openapi.yml
  format: yaml
  label: Port OS Clients API
  slug: portoperatingsystem-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-clients-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-group-routes-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Group Routes API
  slug: portoperatingsystem-com-endpoint-group-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-group-routes-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-groups-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Groups API
  slug: portoperatingsystem-com-endpoint-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-groups-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-simulators-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Simulators API
  slug: portoperatingsystem-com-endpoint-simulators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-simulators-api-openapi.yml
- filename: portoperatingsystem-com-endpoints-api-openapi.yml
  format: yaml
  label: Port OS Endpoints API
  slug: portoperatingsystem-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoints-api-openapi.yml
- filename: portoperatingsystem-com-media-api-openapi.yml
  format: yaml
  label: Port OS Media API
  slug: portoperatingsystem-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-media-api-openapi.yml
- filename: portoperatingsystem-com-messages-api-openapi.yml
  format: yaml
  label: Port OS Messages API
  slug: portoperatingsystem-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-messages-api-openapi.yml
- filename: portoperatingsystem-com-oauth-flows-api-openapi.yml
  format: yaml
  label: Port OS OAuth flows API
  slug: portoperatingsystem-com-oauth-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-oauth-flows-api-openapi.yml
- filename: portoperatingsystem-com-plugins-api-openapi.yml
  format: yaml
  label: Port OS Plugins API
  slug: portoperatingsystem-com-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-plugins-api-openapi.yml
- filename: portoperatingsystem-com-principals-api-openapi.yml
  format: yaml
  label: Port OS Principals API
  slug: portoperatingsystem-com-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-principals-api-openapi.yml
- filename: portoperatingsystem-com-relationships-api-openapi.yml
  format: yaml
  label: Port OS Relationships API
  slug: portoperatingsystem-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-relationships-api-openapi.yml
- filename: portoperatingsystem-com-routes-api-openapi.yml
  format: yaml
  label: Port OS Routes API
  slug: portoperatingsystem-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-routes-api-openapi.yml
- filename: portoperatingsystem-com-secrets-api-openapi.yml
  format: yaml
  label: Port OS Secrets API
  slug: portoperatingsystem-com-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-secrets-api-openapi.yml
- filename: portoperatingsystem-com-subscriptions-api-openapi.yml
  format: yaml
  label: Port OS Subscriptions API
  slug: portoperatingsystem-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-subscriptions-api-openapi.yml
- filename: portoperatingsystem-com-tokens-api-openapi.yml
  format: yaml
  label: Port OS Tokens API
  slug: portoperatingsystem-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-tokens-api-openapi.yml
auth_types: []
description: Authentication methods for Port OS as documented.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Port OS Authentication
name_suffix: Authentication
oauth_flows: []
overview: Port OS declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Port OS
provider_slug: portoperatingsystem-com
scheme_count: 4
schemes:
- evidence: Each SDK reads an access token from the PORTOS_ACCESS_TOKEN environment variable.
  header: Authorization
  how_to_obtain: Export the token from the Port OS CLI (`port auth token`) or set `PORTOS_ACCESS_TOKEN`.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: A server signs in as itself with its client ID and secret. The SDK asks for a new token shortly before each one runs out.
  how_to_obtain: Provide client ID and client secret via `PORTOS_CLIENT_ID` and `PORTOS_CLIENT_SECRET` environment variables.
  name: Client Credentials
  scopes:
  - endpoint:read
  - message:send
  token_url: https://auth.portoperatingsystem.com/auth/token
  type: oauth2
- authorize_url: https://auth.portoperatingsystem.com/oauth/authorize
  evidence: A person signs in on the Port OS page, and your app gets a code to swap for tokens. PKCE keeps that code safe.
  how_to_obtain: Register an OAuth client, then use the authorization endpoint with PKCE (code_challenge S256) to obtain an authorization code and exchange it for tokens.
  name: Authorization Code with PKCE
  scopes:
  - endpoint:read
  - message:send
  token_url: https://auth.portoperatingsystem.com/auth/token
  type: oauth2
- authorize_url: https://auth.portoperatingsystem.com/auth/device-authorization
  evidence: A device without a browser shows a short code. The person enters it on another screen, and the device waits for tokens.
  how_to_obtain: Call the device‑authorization endpoint to receive a user_code and verification_uri, have the user approve, then poll the token endpoint for tokens.
  name: Device Code
  scopes:
  - endpoint:read
  - message:send
  token_url: https://auth.portoperatingsystem.com/auth/token
  type: oauth2
slug: portoperatingsystem-com-authentication
source_filename: portoperatingsystem-com-authentication.yml
source_heading: Authentication Profile
source_url: https://portoperatingsystem.com/docs/sdks/server-side/#authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://portoperatingsystem.com/docs/sdks/server-side/#authentication\nsources:\n- https://portoperatingsystem.com/docs/sdks/server-side/#authentication\n- https://portoperatingsystem.com/docs/user-guides/how-to-set-up-an-oauth-client-for-port-os/\n- https://portoperatingsystem.com/docs/user-guides/how-to-set-up-website-based-auth-via-authorization-code-and-pkce/\n- https://portoperatingsystem.com/docs/user-guides/how-to-set-up-device-based-auth-via-code-based-linking/\ndescription: Authentication methods for Port OS as documented.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Each SDK reads an access token from the PORTOS_ACCESS_TOKEN environment variable.\n  location: header\n  header: Authorization\n  how_to_obtain: Export the token from the Port OS CLI (`port auth token`) or set `PORTOS_ACCESS_TOKEN`.\n- type: oauth2\n  name: Client Credentials\n  evidence:\
  \ A server signs in as itself with its client ID and secret. The SDK asks for a new token shortly before each one runs out.\n  token_url: https://auth.portoperatingsystem.com/auth/token\n  scopes:\n  - endpoint:read\n  - message:send\n  how_to_obtain: Provide client ID and client secret via `PORTOS_CLIENT_ID` and `PORTOS_CLIENT_SECRET` environment variables.\n- type: oauth2\n  name: Authorization Code with PKCE\n  evidence: A person signs in on the Port OS page, and your app gets a code to swap for tokens. PKCE keeps that code safe.\n  token_url: https://auth.portoperatingsystem.com/auth/token\n  authorize_url: https://auth.portoperatingsystem.com/oauth/authorize\n  scopes:\n  - endpoint:read\n  - message:send\n  how_to_obtain: Register an OAuth client, then use the authorization endpoint with PKCE (code_challenge S256) to obtain an authorization code\n    and exchange it for tokens.\n- type: oauth2\n  name: Device Code\n  evidence: A device without a browser shows a short code. The person\
  \ enters it on another screen, and the device waits for tokens.\n  token_url: https://auth.portoperatingsystem.com/auth/token\n  authorize_url: https://auth.portoperatingsystem.com/auth/device-authorization\n  scopes:\n  - endpoint:read\n  - message:send\n  how_to_obtain: Call the device‑authorization endpoint to receive a user_code and verification_uri, have the user approve, then poll the token\n    endpoint for tokens.\ndocs: https://portoperatingsystem.com/docs/sdks/server-side/#authentication\n"
source_yaml_url: https://artifacts.apis.io/portoperatingsystem-com/authentication/portoperatingsystem-com-authentication.yml
summary_line: 4 schemes
tags:
- Smart Home
- Open Source
- AI Integration
- Home Automation
- MCP
---

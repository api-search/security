---
anonymous_access: false
api_key_in: []
api_specs:
- filename: penfield-app-openapi-generated.yml
  format: yaml
  label: Penfield API
  slug: penfield-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penfield-app/openapi/_ae-authored/penfield-app-openapi-generated.yml
auth_types: []
description: Penfield supports API key exchange and OAuth 2.1 authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Penfield Authentication
name_suffix: Authentication
oauth_flows: []
overview: Penfield declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Penfield
provider_slug: penfield-app
scheme_count: 2
schemes:
- evidence: Exchange API Key for JWT
  header: Authorization
  how_to_obtain: Send a POST request to https://api.penfield.app/api/v2/auth/token with an Authorization header containing your tenant API key.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://auth.penfield.app/oauth/authorize
  evidence: Penfield uses OAuth 2.1 for authentication, compliant with the MCP 2025-11-25 Authorization Specification .
  flows:
  - client_credentials
  - authorization_code
  - device_code
  how_to_obtain: Discover endpoints via https://api.penfield.app/.well-known/oauth-authorization-server and follow the appropriate OAuth flow.
  name: OAuth 2.1
  scopes:
  - read
  - write
  - delete
  - profile
  - offline_access
  token_url: https://auth.penfield.app/oauth/token
  type: oauth2
slug: penfield-app-authentication
source_filename: penfield-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.penfield.app/api/endpoints/authentication/
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.penfield.app/api/endpoints/authentication/\nsources:\n- https://docs.penfield.app/api/endpoints/authentication/\n- https://docs.penfield.app/api/endpoints/authentication/\n- https://docs.penfield.app/onboarding/penfield-user-quick-reference/\n- https://docs.penfield.app/onboarding/example-custom-instructions/\ndescription: Penfield supports API key exchange and OAuth 2.1 authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Exchange API Key for JWT\n  location: header\n  header: Authorization\n  how_to_obtain: Send a POST request to https://api.penfield.app/api/v2/auth/token with an Authorization header containing your tenant API key.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Penfield uses OAuth 2.1 for authentication, compliant with the MCP 2025-11-25 Authorization Specification .\n  flows:\n  - client_credentials\n  - authorization_code\n \
  \ - device_code\n  token_url: https://auth.penfield.app/oauth/token\n  authorize_url: https://auth.penfield.app/oauth/authorize\n  scopes:\n  - read\n  - write\n  - delete\n  - profile\n  - offline_access\n  how_to_obtain: Discover endpoints via https://api.penfield.app/.well-known/oauth-authorization-server and follow the appropriate OAuth flow.\ndocs: https://docs.penfield.app/api/endpoints/authentication/\n"
source_yaml_url: https://artifacts.apis.io/penfield-app/authentication/penfield-app-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Memory
- Platform
- MCP
- Persistent
- Developers
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Howwe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Howwe declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Howwe
provider_slug: howwe-io
scheme_count: 1
schemes:
- applies_to: https://api.howwe.io/v1/mcp
  authorization_endpoint: https://login.howwe.io/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence: 'Authentication: OAuth 2.1 through Howwe login (login.howwe.io), with your own Howwe account or your organisation''s single sign-on'
  identity_provider: Auth0 (Okta) per the sub-processor list
  issuer: https://login.howwe.io/
  name: HowweOAuth
  pkce:
  - S256
  - plain
  sso: Single sign-on with Microsoft, Google or your own SAML identity provider; email and password
  token_endpoint: https://login.howwe.io/oauth/token
  type: oauth2
  version: OAuth 2.1
slug: howwe-io-authentication
source_filename: howwe-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.howwe.io/mcp\n- https://login.howwe.io/.well-known/oauth-authorization-server\n- https://api.howwe.io/.well-known/oauth-protected-resource/v1/mcp\ndocs: https://www.howwe.io/mcp\nschemes:\n- name: HowweOAuth\n  type: oauth2\n  version: OAuth 2.1\n  applies_to: https://api.howwe.io/v1/mcp\n  issuer: https://login.howwe.io/\n  authorization_endpoint: https://login.howwe.io/authorize\n  token_endpoint: https://login.howwe.io/oauth/token\n  pkce:\n  - S256\n  - plain\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  identity_provider: Auth0 (Okta) per the sub-processor list\n  sso: Single sign-on with Microsoft, Google or your own SAML identity provider; email and password\n  evidence: 'Authentication: OAuth 2.1 through Howwe login (login.howwe.io), with your own Howwe account or your\n    organisation''s single sign-on'\nnote: Endpoint values read from the published authorization-server\
  \ and protected-resource metadata (GET only). The\n  assistant acts as the signed-in user with that user's Howwe permissions.\n"
source_yaml_url: https://artifacts.apis.io/howwe-io/authentication/howwe-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Strategy Execution
- OKRs
- Goal Management
- Performance Management
- MCP
- Artificial Intelligence
- Software-as-a-Service
---

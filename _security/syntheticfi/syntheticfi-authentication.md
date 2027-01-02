---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: SyntheticFi Authentication
name_suffix: Authentication
oauth_flows: []
overview: SyntheticFi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SyntheticFi
provider_slug: syntheticfi
scheme_count: 1
schemes:
- applies_to: https://app.syntheticfi-ria.com/api/mcp
  authorization_endpoint: https://clerk.syntheticfi-ria.com/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_endpoint: https://clerk.syntheticfi-ria.com/oauth/device_authorization
  flows:
  - authorization_code
  - refresh_token
  - device_code
  name: oauth2
  pkce: S256
  revocation_endpoint: https://clerk.syntheticfi-ria.com/oauth/token/revoke
  scopes:
  - openid
  - profile
  - email
  token_endpoint: https://clerk.syntheticfi-ria.com/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: syntheticfi-authentication
source_filename: syntheticfi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.syntheticfi-ria.com/.well-known/oauth-protected-resource/api/mcp\n- https://app.syntheticfi-ria.com/.well-known/oauth-authorization-server\n- https://github.com/syntheticfi/plugins/blob/main/syntheticfi/README.md\nsummary: The SyntheticFi MCP connector is an OAuth 2.0 protected resource (RFC 9728) whose authorization server\n  is a Clerk tenant on clerk.syntheticfi-ria.com; advisors sign in with their SyntheticFi advisor account (password,\n  magic link, SSO or two-factor) and grant consent. Bearer tokens are sent in the Authorization header.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.syntheticfi-ria.com/api/mcp\n  bearer_methods:\n  - header\n  authorization_endpoint: https://clerk.syntheticfi-ria.com/oauth/authorize\n  token_endpoint: https://clerk.syntheticfi-ria.com/oauth/token\n  device_authorization_endpoint: https://clerk.syntheticfi-ria.com/oauth/device_authorization\n  revocation_endpoint:\
  \ https://clerk.syntheticfi-ria.com/oauth/token/revoke\n  flows:\n  - authorization_code\n  - refresh_token\n  - device_code\n  pkce: S256\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - none\n  - client_secret_post\n  scopes:\n  - openid\n  - profile\n  - email\ndocs: https://github.com/syntheticfi/plugins/blob/main/syntheticfi/README.md\n"
source_yaml_url: https://artifacts.apis.io/syntheticfi/authentication/syntheticfi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Lending
- Securities-Based Lending
- Box Spreads
- Wealth Management
- RIA
- MCP
---

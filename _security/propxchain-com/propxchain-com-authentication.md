---
anonymous_access: false
api_key_in: []
auth_types: []
description: PropXchain uses OAuth 2.1 authorization code grant with PKCE. Access tokens are sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PropXchain Authentication
name_suffix: Authentication
oauth_flows: []
overview: PropXchain declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PropXchain
provider_slug: propxchain-com
scheme_count: 2
schemes:
- authorize_url: https://auth.propxchain.com/authorize
  evidence: The user approves at https://auth.propxchain.com/authorize with their PropXchain email and a 6-digit code sent to it.
  flows:
  - authorization_code
  how_to_obtain: User approves at https://auth.propxchain.com/authorize with their PropXchain email and a 6‑digit code sent to it.
  name: OAuth 2.1
  scopes:
  - chain:read
  - tx:read
  - panel:read
  - quote:read
  - aml:write
  - conveyancer:instruct
  - exchange:confirm
  - completion:funds
  type: oauth2
- evidence: 'Send it as `Authorization: Bearer <access_token>` on every call.'
  header: Authorization
  how_to_obtain: Access token obtained via the OAuth 2.1 authorization code flow.
  location: header
  name: Bearer token
  type: http-bearer
slug: propxchain-com-authentication
source_filename: propxchain-com-authentication.yml
source_heading: Authentication Profile
source_url: https://propxchain.com/auth.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://propxchain.com/auth.md\nsources:\n- https://propxchain.com/auth.md\n- https://propxchain.com/agent\n- https://propxchain.com/resources/getting-started\n- https://propxchain.com/resources/getting-started/how-to-sign-in\ndescription: PropXchain uses OAuth 2.1 authorization code grant with PKCE. Access tokens are sent as a Bearer token in the Authorization header.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: The user approves at https://auth.propxchain.com/authorize with their PropXchain email and a 6-digit code sent to it.\n  flows:\n  - authorization_code\n  authorize_url: https://auth.propxchain.com/authorize\n  scopes:\n  - chain:read\n  - tx:read\n  - panel:read\n  - quote:read\n  - aml:write\n  - conveyancer:instruct\n  - exchange:confirm\n  - completion:funds\n  how_to_obtain: User approves at https://auth.propxchain.com/authorize with their PropXchain email\
  \ and a 6‑digit code sent to it.\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send it as `Authorization: Bearer <access_token>` on every call.'\n  location: header\n  header: Authorization\n  how_to_obtain: Access token obtained via the OAuth 2.1 authorization code flow.\ndocs: https://propxchain.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/propxchain-com/authentication/propxchain-com-authentication.yml
summary_line: 2 schemes
tags:
- Conveyancing
- Real Estate
- Property Transactions
- Blockchain
---

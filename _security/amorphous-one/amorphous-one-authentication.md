---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Amorphous Authentication
name_suffix: Authentication
oauth_flows: []
overview: Amorphous declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Amorphous
provider_slug: amorphous-one
scheme_count: 1
schemes:
- applies_to: https://amorphous.one/mcp
  authorization_url: https://amorphous.one/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  name: oauth2
  pkce: S256
  registration_url: https://amorphous.one/oauth/register
  scopes:
  - amorphous
  - openid
  - email
  token_endpoint_auth_methods:
  - none
  token_url: https://amorphous.one/oauth/token
  type: oauth2
slug: amorphous-one-authentication
source_filename: amorphous-one-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://amorphous.one/.well-known/oauth-authorization-server\n- https://amorphous.one/.well-known/oauth-protected-resource\n- https://amorphous.one/security\ndocs: https://amorphous.one/docs\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  authorization_url: https://amorphous.one/oauth/authorize\n  token_url: https://amorphous.one/oauth/token\n  registration_url: https://amorphous.one/oauth/register\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - amorphous\n  - openid\n  - email\n  bearer_methods:\n  - header\n  applies_to: https://amorphous.one/mcp\nend_user_sign_in: People sign in with an email code, Google, GitHub or their company’s own system. Amorphous has no passwords. A sign-in ends after 30 days at most, and a company can make that shorter.\n"
source_yaml_url: https://artifacts.apis.io/amorphous-one/authentication/amorphous-one-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- MCP
- App Hosting
- No-Code
- Collaboration
- Developer Tools
- OAuth
---

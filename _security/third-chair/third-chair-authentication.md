---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Third Chair Authentication
name_suffix: Authentication
oauth_flows: []
overview: Third Chair declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Third Chair
provider_slug: third-chair
scheme_count: 1
schemes:
- applies_to: https://mcp.usethirdchair.com/api/mcp
  authorization_url: https://clerk.usethirdchair.com/oauth/authorize
  bearer_methods:
  - header
  client_registration: 'client ID metadata documents supported (client_id_metadata_document_supported: true)'
  device_authorization_url: https://clerk.usethirdchair.com/oauth/device_authorization
  flows:
  - authorization_code
  - refresh_token
  - device_code
  name: Third Chair OAuth (Clerk)
  pkce: S256
  revocation_url: https://clerk.usethirdchair.com/oauth/token/revoke
  scopes:
  - openid
  - profile
  - email
  - user:org:read
  - offline_access
  token_url: https://clerk.usethirdchair.com/oauth/token
  type: oauth2
  user_flow: '"Click Connect, sign in to Third Chair and choose your organization." (https://usethirdchair.com/claude)'
slug: third-chair-authentication
source_filename: third-chair-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.usethirdchair.com/.well-known/oauth-protected-resource\n- https://clerk.usethirdchair.com/.well-known/oauth-authorization-server\n- https://usethirdchair.com/claude\nschemes:\n- name: Third Chair OAuth (Clerk)\n  type: oauth2\n  applies_to: https://mcp.usethirdchair.com/api/mcp\n  authorization_url: https://clerk.usethirdchair.com/oauth/authorize\n  token_url: https://clerk.usethirdchair.com/oauth/token\n  device_authorization_url: https://clerk.usethirdchair.com/oauth/device_authorization\n  revocation_url: https://clerk.usethirdchair.com/oauth/token/revoke\n  flows:\n  - authorization_code\n  - refresh_token\n  - device_code\n  pkce: S256\n  bearer_methods:\n  - header\n  scopes:\n  - openid\n  - profile\n  - email\n  - user:org:read\n  - offline_access\n  client_registration: 'client ID metadata documents supported (client_id_metadata_document_supported: true)'\n  user_flow: '\"Click Connect, sign in to Third\
  \ Chair and choose your organization.\" (https://usethirdchair.com/claude)'\nsummary:\n  style: OAuth 2.0 bearer tokens issued by Clerk, discovered via RFC 9728 protected-resource metadata\n  api_keys: none documented\ndocs: https://usethirdchair.com/claude\n"
source_yaml_url: https://artifacts.apis.io/third-chair/authentication/third-chair-authentication.yml
summary_line: 1 scheme
tags:
- Music IP Monitoring
- Copyright Enforcement
- Licensing
- Record Labels
- Music Publishers
- Investment Funds
- Distributor
- Artists
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: DataTorch Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataTorch declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DataTorch
provider_slug: datatorch-io
scheme_count: 3
schemes:
- applies_to:
  - GraphQL API
  - MCP server
  - file upload/download routes
  env: DATATORCH_API_KEY
  header: datatorch-api-key
  in: header
  issued_at: https://datatorch.io/settings/access-tokens
  name: datatorch-api-key
  type: apiKey
- name: bearer
  note: 'API keys are accepted in either the datatorch-api-key header or an Authorization: Bearer header, as used by most MCP clients.'
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  evidence: https://datatorch.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://datatorch.io/api/oauth/authorize
      refreshUrl: https://datatorch.io/api/oauth/token
      scopes:
        mcp:read: read
        mcp:write: write
        offline_access: refresh tokens
      tokenUrl: https://datatorch.io/api/oauth/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://datatorch.io/api/oauth/register
  revocation_endpoint: https://datatorch.io/api/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: datatorch-io-authentication
source_filename: datatorch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://datatorch.io/resources/connect-an-assistant\n- https://github.com/datatorch/documentation/blob/master/docs/dev/cli/environment-variables.md\n- https://datatorch.io/.well-known/oauth-authorization-server\ndocs: https://datatorch.io/resources/connect-an-assistant\nsummary: 'API keys (account-wide, or scoped to one project and/or read only) sent in the datatorch-api-key header or as Authorization:\n  Bearer, issued at settings/access-tokens; OAuth 2.0 authorization code + PKCE (S256) with dynamic client registration advertised\n  for the MCP server.'\nschemes:\n- name: datatorch-api-key\n  type: apiKey\n  in: header\n  header: datatorch-api-key\n  env: DATATORCH_API_KEY\n  issued_at: https://datatorch.io/settings/access-tokens\n  applies_to:\n  - GraphQL API\n  - MCP server\n  - file upload/download routes\n- name: bearer\n  type: http\n  scheme: bearer\n  note: 'API keys are accepted in either the datatorch-api-key\
  \ header or an Authorization: Bearer header, as used by most\n    MCP clients.'\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://datatorch.io/api/oauth/authorize\n      tokenUrl: https://datatorch.io/api/oauth/token\n      refreshUrl: https://datatorch.io/api/oauth/token\n      scopes:\n        mcp:read: read\n        mcp:write: write\n        offline_access: refresh tokens\n  pkce: S256\n  registration_endpoint: https://datatorch.io/api/oauth/register\n  revocation_endpoint: https://datatorch.io/api/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  applies_to:\n  - MCP server\n  evidence: https://datatorch.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/datatorch-io/authentication/datatorch-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Image Annotation
- Computer Vision
- Machine Learning
- Datasets
- Microscopy
- GraphQL
- MCP
- Pipelines
---

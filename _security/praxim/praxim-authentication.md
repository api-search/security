---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Praxim Authentication
name_suffix: Authentication
oauth_flows: []
overview: Praxim declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Praxim
provider_slug: praxim
scheme_count: 1
schemes:
- applies_to: https://app.praxim.ai/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://app.praxim.ai/mcp/oauth/authorize
      refreshUrl: https://app.praxim.ai/mcp/oauth/token
      scopes:
      - praxim
      tokenUrl: https://app.praxim.ai/mcp/oauth/token
  name: praxim-mcp-oauth
  pkce:
  - S256
  registration_endpoint: https://app.praxim.ai/mcp/oauth/register
  resource_indicators: true
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: praxim-authentication
source_filename: praxim-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://app.praxim.ai/.well-known/oauth-authorization-server\n- https://app.praxim.ai/.well-known/oauth-protected-resource\ndocs: null\nschemes:\n- name: praxim-mcp-oauth\n  type: oauth2\n  applies_to: https://app.praxim.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.praxim.ai/mcp/oauth/authorize\n      tokenUrl: https://app.praxim.ai/mcp/oauth/token\n      refreshUrl: https://app.praxim.ai/mcp/oauth/token\n      scopes: [praxim]\n  pkce: [S256]\n  registration_endpoint: https://app.praxim.ai/mcp/oauth/register\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  resource_indicators: true\n  client_id_metadata_document_supported: true\nsummary: >-\n  OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration, public clients\n  (token_endpoint_auth_method none), bearer token in the Authorization header; read from the\n  provider's RFC 8414 and RFC 9728 metadata\
  \ documents. No human-readable auth documentation is published.\n"
source_yaml_url: https://artifacts.apis.io/praxim/authentication/praxim-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Document Editing
- Legal Tech
- Microsoft Word
- MCP
- Productivity
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Image Translator Authentication
name_suffix: Authentication
oauth_flows: []
overview: Image Translator declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Image Translator
provider_slug: image-translator-org
scheme_count: 2
schemes:
- client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://image-translator.org/api/auth/mcp/authorize
      refreshUrl: https://image-translator.org/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://image-translator.org/api/auth/mcp/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://image-translator.org/api/auth/mcp/register
  resource: https://image-translator.org/mcp
  revocation_endpoint: https://image-translator.org/api/auth/mcp/revoke
  source: https://image-translator.org/.well-known/oauth-authorization-server
  type: oauth2
- description: For scripts or agents with no browser, create a key under Settings → API keys and send it as a bearer token. Keys come with every plan.
  header: Authorization
  in: header
  name: apiKey
  scheme: bearer
  source: https://image-translator.org/mcp-server
  type: http
slug: image-translator-org-authentication
source_filename: image-translator-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://image-translator.org/mcp-server\n- https://image-translator.org/.well-known/oauth-authorization-server\n- https://image-translator.org/.well-known/oauth-protected-resource\ndocs: https://image-translator.org/mcp-server\nsummary: The MCP server (and the API keys that also work against the documented batch endpoint) is authenticated with an OAuth 2.1 bearer token (authorization code + PKCE, dynamic client registration or a Client ID Metadata Document) or with an API key from Settings -> API keys sent as a bearer token. Anonymous calls get a 401 with a WWW-Authenticate header naming the protected-resource metadata.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://image-translator.org/api/auth/mcp/authorize\n      tokenUrl: https://image-translator.org/api/auth/mcp/token\n      refreshUrl: https://image-translator.org/api/auth/mcp/token\n      scopes: [openid,\
  \ profile, email, offline_access]\n  pkce: S256\n  registration_endpoint: https://image-translator.org/api/auth/mcp/register\n  revocation_endpoint: https://image-translator.org/api/auth/mcp/revoke\n  client_id_metadata_document_supported: true\n  resource: https://image-translator.org/mcp\n  source: https://image-translator.org/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'For scripts or agents with no browser, create a key under Settings → API keys and send it as a bearer token. Keys come with every plan.'\n  source: https://image-translator.org/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/image-translator-org/authentication/image-translator-org-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Translation
- Image Translation
- OCR
- Travel
- Artificial Intelligence
- MCP
---

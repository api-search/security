---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CreonAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: CreonAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CreonAI
provider_slug: creonai-io
scheme_count: 1
schemes:
- applies_to: https://www.creonai.io/mcp
  authorization_url: https://www.creonai.io/api/v1/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: creonos_oauth
  pkce: S256 only
  registration_url: https://www.creonai.io/api/v1/oauth/register
  revocation_url: https://www.creonai.io/api/v1/oauth/revoke
  scopes:
  - creon
  spec: OAuth 2.1
  token_endpoint_auth_methods:
  - none
  token_url: https://www.creonai.io/api/v1/oauth/token
  type: oauth2
slug: creonai-io-authentication
source_filename: creonai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.creonai.io/.well-known/oauth-authorization-server\ndocs: https://www.creonai.io/website-builder-mcp\nname: CreonAI authentication\nschemes:\n- name: creonos_oauth\n  type: oauth2\n  spec: OAuth 2.1\n  flows:\n  - authorization_code\n  pkce: S256 only\n  authorization_url: https://www.creonai.io/api/v1/oauth/authorize\n  token_url: https://www.creonai.io/api/v1/oauth/token\n  revocation_url: https://www.creonai.io/api/v1/oauth/revoke\n  registration_url: https://www.creonai.io/api/v1/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - creon\n  bearer_methods:\n  - header\n  applies_to: https://www.creonai.io/mcp\nnote: Values read from the provider-served RFC 8414 and RFC 9728 metadata documents (HTTP 200). The token, authorize and register endpoints were NOT called.\n"
source_yaml_url: https://artifacts.apis.io/creonai-io/authentication/creonai-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Website Builder
- No-Code
- MCP
- App Builder
- SEO
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tuncdoc-com-docs-api-openapi.yml
  format: yaml
  label: Tunc Doc Docs API
  slug: tuncdoc-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-docs-api-openapi.yml
- filename: tuncdoc-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Doc Storage API
  slug: tuncdoc-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-storage-api-openapi.yml
- filename: tuncdoc-com-tool-api-openapi.yml
  format: yaml
  label: Tunc Doc Tool API
  slug: tuncdoc-com-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-tool-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tunc Doc Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- deviceAuthorization
overview: Tunc Doc secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and deviceAuthorization flow(s).
provider_name: Tunc Doc
provider_slug: tuncdoc-com
scheme_count: 2
schemes:
- description: A Tunc API key, made by a person at https://tunchub.com/account/keys/new?product=doc.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/tuncdoc-com-openapi.yml
  type: http
- description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).
  flows:
  - authorizationUrl: https://core.tunc.ai/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://core.tunc.ai/oauth/token
  - flow: deviceAuthorization
    scopes: 3
    tokenUrl: https://core.tunc.ai/oauth/token
  name: oauth
  sources:
  - openapi/tuncdoc-com-openapi.yml
  type: oauth2
slug: tuncdoc-com-authentication
source_filename: tuncdoc-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tuncdoc.com/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - deviceAuthorization\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A Tunc API key, made by a person at https://tunchub.com/account/keys/new?product=doc.\n  sources:\n  - openapi/tuncdoc-com-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://core.tunc.ai/oauth/authorize\n    tokenUrl: https://core.tunc.ai/oauth/token\n    scopes: 3\n  - flow: deviceAuthorization\n    tokenUrl: https://core.tunc.ai/oauth/token\n    scopes: 3\n  description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).\n  sources:\n  - openapi/tuncdoc-com-openapi.yml\ndocs: https://tuncdoc.com/auth.md\nnotes:\n- Tunc Core (https://core.tunc.ai) is the OAuth 2.1 authorization server for every Tunc product; PKCE S256 required (auth.md).\n- RFC 7591\
  \ dynamic client registration at https://core.tunc.ai/oauth/register, or a client ID metadata document; no approval needed (auth.md).\n- Device authorization grant for agents without a browser; person approves a short code at https://tuncdoc.com/connect (llms.txt).\n- 'Tokens are audience-bound via resource=: MCP tokens (resource=https://mcp.tuncdoc.com/mcp) are refused by the A2A endpoint, which wants resource=https://a2a.tuncdoc.com (agent card).'\n- 'API keys are created by a person at https://tunchub.com/account/keys/new?product=doc and sent as Authorization: Bearer; keys and sign-ins can be narrowed (read-only) or disconnected at https://tunchub.com/account\n  (llms.txt).'\n- Protected resource metadata served at https://tuncdoc.com/.well-known/oauth-protected-resource and https://mcp.tuncdoc.com/.well-known/oauth-protected-resource/mcp.\ndocs_reference: https://tuncdoc.com/docs\n"
source_yaml_url: https://artifacts.apis.io/tuncdoc-com/authentication/tuncdoc-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Documents
- Spreadsheets
- Presentations
- AI Agents
- MCP
- A2A
- Office Formats
---

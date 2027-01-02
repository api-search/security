---
anonymous_access: false
api_key_in: []
api_specs:
- filename: duediligencemcp-com-openapi.yml
  format: yaml
  label: Due Diligence MCP API
  slug: duediligencemcp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duediligencemcp-com/openapi/duediligencemcp-com-openapi.yml
auth_types: []
description: The REST API takes an API key as a bearer token. The MCP server takes the same key or an OAuth sign-in. An agent with no account can pay per call through an HTTP 402 challenge.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Due Diligence MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Due Diligence MCP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Due Diligence MCP
provider_slug: duediligencemcp-com
scheme_count: 2
schemes:
- applies_to:
  - REST
  - MCP
  header: Authorization
  how_to_obtain: Sign in at https://duediligencemcp.com/login, or have an agent request a key that the user approves in the browser (steps at https://duediligencemcp.com/agent-setup.md).
  key_prefix: ddg_
  location: header
  name: apiKey
  scheme: bearer
  type: http
- applies_to:
  - MCP
  authorization_endpoint: https://duediligencemcp.com/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  metadata: https://duediligencemcp.com/.well-known/oauth-authorization-server
  name: oauth
  note: The published metadata names no scopes.
  pkce:
  - S256
  registration_endpoint: https://duediligencemcp.com/oauth/register
  token_endpoint: https://duediligencemcp.com/oauth/token
  type: oauth2
slug: duediligencemcp-com-authentication
source_filename: duediligencemcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://duediligencemcp.com/connect.md\n- https://duediligencemcp.com/agent-setup.md\n- openapi/duediligencemcp-com-openapi.yml\n- https://duediligencemcp.com/.well-known/oauth-authorization-server\ndocs: https://duediligencemcp.com/connect\ndescription: The REST API takes an API key as a bearer token. The MCP server takes the same key or an OAuth sign-in. An agent with no account\n  can pay per call through an HTTP 402 challenge.\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  location: header\n  header: Authorization\n  key_prefix: ddg_\n  applies_to:\n  - REST\n  - MCP\n  how_to_obtain: Sign in at https://duediligencemcp.com/login, or have an agent request a key that the user approves in the browser (steps at\n    https://duediligencemcp.com/agent-setup.md).\n- name: oauth\n  type: oauth2\n  applies_to:\n  - MCP\n  flow: authorizationCode\n  authorization_endpoint: https://duediligencemcp.com/authorize\n\
  \  token_endpoint: https://duediligencemcp.com/oauth/token\n  registration_endpoint: https://duediligencemcp.com/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  metadata: https://duediligencemcp.com/.well-known/oauth-authorization-server\n  note: The published metadata names no scopes.\nkeyless:\n  mechanism: HTTP 402, Machine Payments Protocol\n  docs: https://duediligencemcp.com/agent-setup.md\n  offers:\n  - stablecoin per call\n  - card top-up\nobserved:\n  request: GET https://duediligencemcp.com/api/registry_search without a key\n  status: 401\n  www_authenticate: Bearer realm=\"duediligencemcp.com\"\n  checked: '2026-12-25'\n"
source_yaml_url: https://artifacts.apis.io/duediligencemcp-com/authentication/duediligencemcp-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Due Diligence
- Compliance
- KYC
- AI Agents
- Sanctions Screening
- Company Registry
- SEC Filings
- Government Contracts
- MCP
---

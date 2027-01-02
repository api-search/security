---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lotsagent-com-openapi-generated.yml
  format: yaml
  label: LotsAgent API
  slug: lotsagent-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotsagent-com/openapi/_ae-authored/lotsagent-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LotsAgent Authentication
name_suffix: Authentication
oauth_flows: []
overview: LotsAgent declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LotsAgent
provider_slug: lotsagent-com
scheme_count: 2
schemes:
- description: 'Send a workspace API key as a Bearer token (Authorization: Bearer YOUR_API_KEY).'
  name: Workspace / agent API key
  scheme: bearer
  type: http
- dynamic_client_registration: https://api.lotsagent.com/api/oauth/register
  evidence: https://api.lotsagent.com/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://api.lotsagent.com/api/oauth/authorize
      pkce: S256
      tokenUrl: https://api.lotsagent.com/api/oauth/token
  name: LotsAgent OAuth 2.1
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: lotsagent-com-authentication
source_filename: lotsagent-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: LotsAgent authentication\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://api.lotsagent.com/docs\ndocs: https://lotsagent.com/docs/api\nschemes:\n- type: http\n  scheme: bearer\n  name: Workspace / agent API key\n  description: 'Send a workspace API key as a Bearer token (Authorization: Bearer YOUR_API_KEY).'\n- type: oauth2\n  name: LotsAgent OAuth 2.1\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.lotsagent.com/api/oauth/authorize\n      tokenUrl: https://api.lotsagent.com/api/oauth/token\n      pkce: S256\n  dynamic_client_registration: https://api.lotsagent.com/api/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  evidence: https://api.lotsagent.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/lotsagent-com/authentication/lotsagent-com-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Agent Builder
- MCP
- Chatbots
- Knowledge Base
- Automation
- Company
---

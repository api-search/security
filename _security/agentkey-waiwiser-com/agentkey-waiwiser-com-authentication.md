---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AgentKey Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentKey declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AgentKey
provider_slug: agentkey-waiwiser-com
scheme_count: 3
schemes:
- description: 'Agent token from the OAuth connect flow or the owner pairing code (POST /api/public/agents/register). Sent as Authorization: Bearer <token>.'
  name: agentToken
  scheme: bearer
  type: http
- description: API runtime session sealed to its key by POST /v1/executor/redeem; refreshed with POST /v1/executor/session/refresh. Used on /v1/executor/* routes.
  name: runtimeSession
  scheme: bearer
  type: http
- flows:
    authorizationCode:
      authorizationUrl: https://agentkey.waiwiser.com/api/agent-connectors/oauth/authorize
      pkce: S256
      tokenUrl: https://agentkey.waiwiser.com/api/agent-connectors/oauth/token
  name: oauth2
  registration_endpoint: https://agentkey.waiwiser.com/api/agent-connectors/oauth/register
  source: https://agentkey.waiwiser.com/.well-known/oauth-authorization-server
  type: oauth2
slug: agentkey-waiwiser-com-authentication
source_filename: agentkey-waiwiser-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AgentKey authentication\ngenerated: '2026-11-27'\nmethod: searched\nsource: https://agentkey.waiwiser.com/api/public/agentkey-api/v1\ndocs: https://agentkey.waiwiser.com/llms.txt\nschemes:\n- name: agentToken\n  type: http\n  scheme: bearer\n  description: 'Agent token from the OAuth connect flow or the owner pairing code (POST /api/public/agents/register). Sent as Authorization: Bearer <token>.'\n- name: runtimeSession\n  type: http\n  scheme: bearer\n  description: API runtime session sealed to its key by POST /v1/executor/redeem; refreshed with POST /v1/executor/session/refresh. Used on /v1/executor/* routes.\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://agentkey.waiwiser.com/api/agent-connectors/oauth/authorize\n      tokenUrl: https://agentkey.waiwiser.com/api/agent-connectors/oauth/token\n      pkce: S256\n  registration_endpoint: https://agentkey.waiwiser.com/api/agent-connectors/oauth/register\n  source: https://agentkey.waiwiser.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/agentkey-waiwiser-com/authentication/agentkey-waiwiser-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Credentials
- Password Management
- Authentication
- Browser Automation
- MCP
- Security
---

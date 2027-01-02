---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Pump Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pump declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Pump
provider_slug: pumpco
scheme_count: 4
schemes:
- applies_to: Pump Router API (OpenAI format)
  description: 'A Pump-issued Virtual Key (PUMP_API_KEY) created under Integrations -> Virtual Keys; the secret is shown once. Sent as Authorization: Bearer.'
  header: Authorization
  in: header
  name: Pump Virtual Key (Bearer)
  scheme: bearer
  type: http
- applies_to: Pump Router API (Anthropic format)
  description: The same Virtual Key sent as x-api-key with anthropic-version, as the Anthropic SDK does.
  header: x-api-key
  in: header
  name: Pump Virtual Key (x-api-key)
  type: apiKey
- applies_to: Pump Router API
  description: 'Third accepted header, named in the Monitor troubleshooting table ("No Authorization: Bearer, x-api-key, or x-pump-llm-key header was sent").'
  header: x-pump-llm-key
  in: header
  name: Pump Virtual Key (x-pump-llm-key)
  source: https://help.pump.co/pump-router/guides/monitor
  type: apiKey
- applies_to: Pump MCP Server (https://api.pump.co/api/v1/mcp)
  authorization_server: https://auth.pump.co/
  flows:
    authorizationCode:
      authorizationUrl: https://auth.pump.co/authorize
      tokenUrl: https://auth.pump.co/oauth/token
  metadata: https://auth.pump.co/.well-known/oauth-authorization-server
  name: OAuth 2.0 (auth.pump.co)
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - costs:read
  source: https://api.pump.co/.well-known/oauth-protected-resource
  type: oauth2
  verified: probed
slug: pumpco-authentication
source_filename: pumpco-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Pump authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://help.pump.co/pump-router/get-started/quickstart\ndocs: https://help.pump.co/pump-router/get-started/quickstart\nschemes:\n- name: Pump Virtual Key (Bearer)\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Pump Router API (OpenAI format)\n  description: 'A Pump-issued Virtual Key (PUMP_API_KEY) created under Integrations -> Virtual Keys; the secret is shown once. Sent as Authorization: Bearer.'\n- name: Pump Virtual Key (x-api-key)\n  type: apiKey\n  in: header\n  header: x-api-key\n  applies_to: Pump Router API (Anthropic format)\n  description: The same Virtual Key sent as x-api-key with anthropic-version, as the Anthropic SDK does.\n- name: Pump Virtual Key (x-pump-llm-key)\n  type: apiKey\n  in: header\n  header: x-pump-llm-key\n  applies_to: Pump Router API\n  description: 'Third accepted header, named in the Monitor troubleshooting table (\"No Authorization:\
  \ Bearer, x-api-key, or x-pump-llm-key header was sent\").'\n  source: https://help.pump.co/pump-router/guides/monitor\n- name: OAuth 2.0 (auth.pump.co)\n  type: oauth2\n  applies_to: Pump MCP Server (https://api.pump.co/api/v1/mcp)\n  authorization_server: https://auth.pump.co/\n  metadata: https://auth.pump.co/.well-known/oauth-authorization-server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://auth.pump.co/authorize\n      tokenUrl: https://auth.pump.co/oauth/token\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - costs:read\n  source: https://api.pump.co/.well-known/oauth-protected-resource\n  verified: probed\nkey_types:\n- name: Pump key (Prepaid Credits)\n  description: Virtual Key billed against a prepaid Pump credit balance; Pump supplies provider credentials.\n- name: BYOK\n  description: Virtual Key associated with the customer's own OpenAI (sk-...), Anthropic (sk-ant-..., not an admin key), Google Vertex service-account JSON or Amazon\
  \ Bedrock access-key credential; stored encrypted and decrypted only inside the gateway.\nerrors:\n- status: 401\n  message: missing pump key\n- status: 401\n  message: invalid pump key\n- status: 403\n  message: key disabled\n"
source_yaml_url: https://artifacts.apis.io/pumpco/authentication/pumpco-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Cloud Cost Optimization
- FinOps
- LLM Gateway
- Inference
- Amazon Web Services
- Model Routing
- MCP
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zarklab-ai-openapi-generated.yml
  format: yaml
  label: Zark API
  slug: zarklab-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zarklab-ai/openapi/_ae-authored/zarklab-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zark Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zark declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zark
provider_slug: zarklab-ai
scheme_count: 2
schemes:
- alternate_header: 'Authorization: Bearer <key>'
  billing: Requests authenticated with an API key are paid from a prepaid API wallet; subscription credits are never used.
  description: 'One API key per Zark account, created in the Zark app under Settings > Developer (account email must be verified). "Send the key as the `X-API-Key` header (`Authorization: Bearer <key>` also works)." Keys in the web address (`?api_key=`) are not accepted. Same header for MCP (https://mcp.zarklab.ai/v1/mcp) and REST (https://mcp.zarklab.ai).'
  header: X-API-Key
  in: header
  name: apiKey
  type: apiKey
- description: Account sign-in through OAuth for clients that support remote OAuth connections to https://mcp.zarklab.ai/v1/mcp. Discovery documents probed 2026-12-24 (HTTP 200).
  discovery:
    authorization_server_metadata: https://mcp.zarklab.ai/.well-known/oauth-authorization-server
    protected_resource_metadata: https://mcp.zarklab.ai/.well-known/oauth-protected-resource/v1/mcp
  dynamic_client_registration: https://mcp.zarklab.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.zarklab.ai/mcp/oauth/authorize
      refreshUrl: https://mcp.zarklab.ai/oauth/token
      scopes:
        zark.media: Zark media creation (only scope advertised in scopes_supported)
      tokenUrl: https://mcp.zarklab.ai/oauth/token
  name: oauth2
  pkce:
  - S256
  - plain
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: zarklab-ai-authentication
source_filename: zarklab-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.zarklab.ai/authentication\ndocs: https://docs.zarklab.ai/authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: >-\n    One API key per Zark account, created in the Zark app under Settings > Developer (account email must be verified). \"Send the key as the `X-API-Key` header (`Authorization: Bearer <key>` also works).\" Keys in the web address (`?api_key=`) are not accepted. Same header for MCP (https://mcp.zarklab.ai/v1/mcp) and REST (https://mcp.zarklab.ai).\n  alternate_header: 'Authorization: Bearer <key>'\n  billing: >-\n    Requests authenticated with an API key are paid from a prepaid API wallet; subscription credits are never used.\n- name: oauth2\n  type: oauth2\n  description: Account sign-in through OAuth for clients that support remote OAuth connections to https://mcp.zarklab.ai/v1/mcp. Discovery documents probed 2026-12-24 (HTTP 200).\n  flows:\n\
  \    authorizationCode:\n      authorizationUrl: https://www.zarklab.ai/mcp/oauth/authorize\n      tokenUrl: https://mcp.zarklab.ai/oauth/token\n      refreshUrl: https://mcp.zarklab.ai/oauth/token\n      scopes:\n        zark.media: Zark media creation (only scope advertised in scopes_supported)\n  pkce: [S256, plain]\n  dynamic_client_registration: https://mcp.zarklab.ai/oauth/register\n  token_endpoint_auth_methods: [none]\n  discovery:\n    authorization_server_metadata: https://mcp.zarklab.ai/.well-known/oauth-authorization-server\n    protected_resource_metadata: https://mcp.zarklab.ai/.well-known/oauth-protected-resource/v1/mcp\nerrors:\n- status: 401\n  error: invalid_api_key\n  when: wrong or switched-off key (MCP and REST)\n- status: 401\n  error: authorization_required\n  when: no key (MCP)\n- status: 401\n  error: unauthorized\n  when: no key (REST)\n"
source_yaml_url: https://artifacts.apis.io/zarklab-ai/authentication/zarklab-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Education
- Generative Media
- Animation
- Video
- MCP
- AI Agents
---

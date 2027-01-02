---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dawnwood-ai-contents-api-openapi.yml
  format: yaml
  label: Dawnwood Contents API
  slug: dawnwood-ai-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-contents-api-openapi.yml
- filename: dawnwood-ai-models-api-openapi.yml
  format: yaml
  label: Dawnwood Models API
  slug: dawnwood-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-models-api-openapi.yml
- filename: dawnwood-ai-video-api-openapi.yml
  format: yaml
  label: Dawnwood Video API
  slug: dawnwood-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-video-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dawnwood Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dawnwood secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Dawnwood
provider_slug: dawnwood-ai
scheme_count: 2
schemes:
- applies_to:
  - https://models.dawnwood.ai/v1
  - https://console.dawnwood.ai/api
  - npx @dawnwood/cli mcp (local stdio MCP)
  bearerFormat: dw_pat_v1_…
  description: A Dawnwood personal access token with the model_api scope (console > Developers).
  env_var: DAWNWOOD_TOKEN
  expiry: 90 days by default from the console; the API accepts 1 to 365 days on POST /v1/tokens.
  issuance: Minted in the console (avatar menu > API tokens), shown once; minting requires a signed-in browser session, a token can never mint another token.
  limits:
  - It can never manage users or team members.
  - It can never mint another token.
  name: bearer
  revocation: Revoke in the console; takes effect within 60 seconds.
  scheme: bearer
  sources:
  - openapi/dawnwood-ai-models-openapi.yml
  - https://dawnwood.ai/docs/api-tokens/
  type: http
- authorization_endpoint: https://console.dawnwood.ai/oauth/authorize
  description: OAuth sign-in for the remote MCP server https://mcp.dawnwood.ai/mcp. Personal access tokens do not work on the remote server, and remote sign-ins do not work with the CLI.
  flow: authorizationCode
  name: mcp-oauth
  registration_endpoint: https://mcp.dawnwood.ai/oauth/register
  scopes:
  - pipeline
  sources:
  - https://mcp.dawnwood.ai/.well-known/oauth-authorization-server
  - https://mcp.dawnwood.ai/.well-known/oauth-protected-resource/mcp
  token_endpoint: https://mcp.dawnwood.ai/oauth/token
  type: oauth2
slug: dawnwood-ai-authentication
source_filename: dawnwood-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dawnwood.ai/docs/api-tokens/\ndocs: https://dawnwood.ai/docs/api-tokens/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: dw_pat_v1_…\n  description: A Dawnwood personal access token with the model_api scope (console > Developers).\n  applies_to:\n  - https://models.dawnwood.ai/v1\n  - https://console.dawnwood.ai/api\n  - npx @dawnwood/cli mcp (local stdio MCP)\n  issuance: Minted in the console (avatar menu > API tokens), shown once; minting requires a signed-in browser session,\n    a token can never mint another token.\n  expiry: 90 days by default from the console; the API accepts 1 to 365 days on POST /v1/tokens.\n  revocation: Revoke in the console; takes effect within 60 seconds.\n  limits:\n  - It can never manage users or team members.\n  - It can never mint another token.\n  env_var: DAWNWOOD_TOKEN\n  sources:\n  - openapi/dawnwood-ai-models-openapi.yml\n\
  \  - https://dawnwood.ai/docs/api-tokens/\n- name: mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  description: OAuth sign-in for the remote MCP server https://mcp.dawnwood.ai/mcp. Personal access tokens do not\n    work on the remote server, and remote sign-ins do not work with the CLI.\n  authorization_endpoint: https://console.dawnwood.ai/oauth/authorize\n  token_endpoint: https://mcp.dawnwood.ai/oauth/token\n  registration_endpoint: https://mcp.dawnwood.ai/oauth/register\n  scopes:\n  - pipeline\n  sources:\n  - https://mcp.dawnwood.ai/.well-known/oauth-authorization-server\n  - https://mcp.dawnwood.ai/.well-known/oauth-protected-resource/mcp\nsee_also:\n- https://dawnwood.ai/docs/connect-your-agent-over-mcp/\n- https://dawnwood.ai/docs/dawnwood-models-api/\n- https://dawnwood.ai/docs/use-dawnwood-in-chatgpt/\n"
source_yaml_url: https://artifacts.apis.io/dawnwood-ai/authentication/dawnwood-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- AI Video
- Video Generation
- Generative AI
- Short Drama
- MCP
- Media Production
- Social publishing
---

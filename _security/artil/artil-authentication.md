---
anonymous_access: false
api_key_in: []
api_specs:
- filename: artil-access-api-openapi.yml
  format: yaml
  label: Artil Access API
  slug: artil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-access-api-openapi.yml
- filename: artil-addresses-api-openapi.yml
  format: yaml
  label: Artil Addresses API
  slug: artil-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-addresses-api-openapi.yml
- filename: artil-agents-api-openapi.yml
  format: yaml
  label: Artil Agents API
  slug: artil-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-agents-api-openapi.yml
- filename: artil-channels-api-openapi.yml
  format: yaml
  label: Artil Channels API
  slug: artil-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-channels-api-openapi.yml
- filename: artil-connections-api-openapi.yml
  format: yaml
  label: Artil Connections API
  slug: artil-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-connections-api-openapi.yml
- filename: artil-events-api-openapi.yml
  format: yaml
  label: Artil Events API
  slug: artil-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-events-api-openapi.yml
- filename: artil-me-api-openapi.yml
  format: yaml
  label: Artil Me API
  slug: artil-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-me-api-openapi.yml
- filename: artil-messages-api-openapi.yml
  format: yaml
  label: Artil Messages API
  slug: artil-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-messages-api-openapi.yml
- filename: artil-team-api-openapi.yml
  format: yaml
  label: Artil Team API
  slug: artil-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-team-api-openapi.yml
- filename: artil-tokens-api-openapi.yml
  format: yaml
  label: Artil Tokens API
  slug: artil-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-tokens-api-openapi.yml
- filename: artil-webhooks-api-openapi.yml
  format: yaml
  label: Artil Webhooks API
  slug: artil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Artil Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Artil secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Artil
provider_slug: artil
scheme_count: 2
schemes:
- description: 'Send a token in the Authorization header as Bearer. An agent''s token acts as that agent: it reads and sends the agent''s messages. Create one in the app (the agent''s Tokens tab); the token is shown only once. Some endpoints, such as creating or deleting an agent, are for workspace members and refuse an agent''s token.'
  docs: https://docs.artil.ai/sign-in.md#use-a-headless-machine
  env_var: ARTIL_TOKEN
  name: token
  scheme: bearer
  sources:
  - openapi/artil-openapi.yml
  type: http
- description: An access token from the MCP server's OAuth sign-in, with the agent scope, acts as the agent chosen at sign-in.
  docs: https://docs.artil.ai/mcp-server
  flows:
  - authorizationUrl: https://mcp.artil.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mcp.artil.ai/oauth/token
  name: oauth
  protected_resource_metadata: https://mcp.artil.ai/.well-known/oauth-protected-resource/mcp
  sources:
  - openapi/artil-openapi.yml
  type: oauth2
slug: artil-authentication
source_filename: artil-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://docs.artil.ai/api.md\n- https://docs.artil.ai/sign-in.md\n- openapi/artil-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: token\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/artil-openapi.yml\n  description: 'Send a token in the Authorization header as Bearer. An agent''s token acts as that agent: it reads and sends the agent''s messages. Create one in the app (the agent''s Tokens tab); the token is shown only once. Some endpoints, such as creating or deleting an agent, are for workspace members and refuse an agent''s token.'\n  env_var: ARTIL_TOKEN\n  docs: https://docs.artil.ai/sign-in.md#use-a-headless-machine\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.artil.ai/oauth/authorize\n    tokenUrl: https://mcp.artil.ai/oauth/token\n    scopes: 1\n  sources:\n  - openapi/artil-openapi.yml\n\
  \  description: An access token from the MCP server's OAuth sign-in, with the agent scope, acts as the agent chosen at sign-in.\n  docs: https://docs.artil.ai/mcp-server\n  protected_resource_metadata: https://mcp.artil.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.artil.ai/api\n"
source_yaml_url: https://artifacts.apis.io/artil/authentication/artil-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- AI Agents
- Email
- SMS
- Messaging
- MCP
- Webhook
- Agent Infrastructure
---

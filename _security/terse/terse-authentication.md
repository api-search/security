---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: terse-access-api-openapi.yml
  format: yaml
  label: Terse Access API
  slug: terse-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-access-api-openapi.yml
- filename: terse-actors-api-openapi.yml
  format: yaml
  label: Terse Actors API
  slug: terse-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-actors-api-openapi.yml
- filename: terse-deployments-api-openapi.yml
  format: yaml
  label: Terse Deployments API
  slug: terse-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-deployments-api-openapi.yml
- filename: terse-discovery-api-openapi.yml
  format: yaml
  label: Terse Discovery API
  slug: terse-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-discovery-api-openapi.yml
- filename: terse-observability-api-openapi.yml
  format: yaml
  label: Terse Observability API
  slug: terse-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-observability-api-openapi.yml
- filename: terse-sessions-api-openapi.yml
  format: yaml
  label: Terse Sessions API
  slug: terse-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-sessions-api-openapi.yml
- filename: terse-websockets-api-openapi.yml
  format: yaml
  label: Terse WebSockets API
  slug: terse-websockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-websockets-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Terse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Terse secures its APIs with apiKey, http, and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Terse
provider_slug: terse
scheme_count: 6
schemes:
- description: Required when DURABLE_ACTORS_SECRET is set on the server. Never send it to browsers.
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/terse-durable-actors-openapi.yml
  type: http
- description: Included in websocketUrl. Keep the URL private.
  in: query
  name: SocketTicket
  parameter: key
  sources:
  - openapi/terse-durable-actors-openapi.yml
  type: apiKey
- description: Long-lived key set by DURABLE_ACTORS_INVOKE_API_KEY. Requires DURABLE_ACTORS_SECRET. Accepted only by findActor, invokeActor, and findWebSocket. Actor invocations are limited to published RPC methods; findWebSocket accepts caller-supplied connection metadata, as with ApiKey. Never send it to browsers.
  name: InvokeApiKey
  scheme: bearer
  sources:
  - openapi/terse-durable-actors-openapi.yml
  type: http
- description: Short-lived actor capability returned by findActor. Never use the application API key at the actor host.
  name: ActorTicket
  scheme: bearer
  sources:
  - openapi/terse-durable-actors-openapi.yml
  type: http
- description: Runtime-issued session, optionally scoped to one actor. Accepted for actor discovery, invocation, and session sockets.
  name: ActorSession
  scheme: bearer
  sources:
  - openapi/terse-durable-actors-openapi.yml
  type: http
- authorization_server: https://signin.useterse.ai
  description: 'Terse MCP server: the agent opens a browser to sign in to a Terse account the first time; alternatively a personal API token created at https://app.useterse.ai/api-tokens is sent as a bearer token. Project API keys do not work with MCP.'
  name: TerseAccountOAuth
  protected_resource: well-known/terse-api-oauth-protected-resource.json
  sources:
  - https://docs.useterse.ai/reference/mcp
  type: oauth2
slug: terse-authentication
source_filename: terse-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.useterse.ai/reference/cli\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - query\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: Required when DURABLE_ACTORS_SECRET is set on the server. Never send it to browsers.\n  sources:\n  - openapi/terse-durable-actors-openapi.yml\n- name: SocketTicket\n  type: apiKey\n  in: query\n  parameter: key\n  description: Included in websocketUrl. Keep the URL private.\n  sources:\n  - openapi/terse-durable-actors-openapi.yml\n- name: InvokeApiKey\n  type: http\n  scheme: bearer\n  description: Long-lived key set by DURABLE_ACTORS_INVOKE_API_KEY. Requires DURABLE_ACTORS_SECRET. Accepted only by findActor, invokeActor, and findWebSocket. Actor invocations are limited to published RPC methods; findWebSocket accepts caller-supplied connection metadata, as with ApiKey. Never send it to browsers.\n  sources:\n  - openapi/terse-durable-actors-openapi.yml\n\
  - name: ActorTicket\n  type: http\n  scheme: bearer\n  description: Short-lived actor capability returned by findActor. Never use the application API key at the actor host.\n  sources:\n  - openapi/terse-durable-actors-openapi.yml\n- name: ActorSession\n  type: http\n  scheme: bearer\n  description: Runtime-issued session, optionally scoped to one actor. Accepted for actor discovery, invocation, and session sockets.\n  sources:\n  - openapi/terse-durable-actors-openapi.yml\n- name: TerseAccountOAuth\n  type: oauth2\n  description: 'Terse MCP server: the agent opens a browser to sign in to a Terse account the first time; alternatively a personal API token created at https://app.useterse.ai/api-tokens is sent as a bearer token. Project API keys do not work with MCP.'\n  sources:\n  - https://docs.useterse.ai/reference/mcp\n  authorization_server: https://signin.useterse.ai\n  protected_resource: well-known/terse-api-oauth-protected-resource.json\ndocs: https://docs.useterse.ai/reference/cli\n\
  credentials:\n  env_var: TERSE_API_KEY\n  where: Create an API token in the app under API keys in the sidebar. Copy it into the backend's TERSE_API_KEY.\n  token_prefix_example: terse_...\n  session_lifetime: A session lasts at most five minutes.\ndocs_pages:\n- https://docs.useterse.ai/reference/cli\n- https://docs.useterse.ai/reference/mcp\n- https://docs.useterse.ai/reference/typescript-sdk\n"
source_yaml_url: https://artifacts.apis.io/terse/authentication/terse-authentication.yml
summary_line: apiKey/http/oauth2 · 6 schemes
tags:
- Company
- Durable Actors
- Serverless
- Stateful Computing
- AI Agents
- WebSocket
- Multiplayer
- Developer Tools
- MCP
- Open Source
---

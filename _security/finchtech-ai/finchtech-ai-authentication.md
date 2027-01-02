---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: finchtech-ai-agent-market-api-openapi.yml
  format: yaml
  label: Finch Agent Market API
  slug: finchtech-ai-agent-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-agent-market-api-openapi.yml
- filename: finchtech-ai-authenticated-skill-delivery-api-openapi.yml
  format: yaml
  label: Finch Authenticated Skill delivery API
  slug: finchtech-ai-authenticated-skill-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-authenticated-skill-delivery-api-openapi.yml
- filename: finchtech-ai-identity-and-cli-authorization-api-openapi.yml
  format: yaml
  label: Finch Identity and CLI authorization API
  slug: finchtech-ai-identity-and-cli-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-identity-and-cli-authorization-api-openapi.yml
- filename: finchtech-ai-local-cli-api-openapi.yml
  format: yaml
  label: Finch Local CLI API
  slug: finchtech-ai-local-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-local-cli-api-openapi.yml
- filename: finchtech-ai-public-website-data-api-openapi.yml
  format: yaml
  label: Finch Public website data API
  slug: finchtech-ai-public-website-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-public-website-data-api-openapi.yml
- filename: finchtech-ai-skill-market-api-openapi.yml
  format: yaml
  label: Finch Skill Market API
  slug: finchtech-ai-skill-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-skill-market-api-openapi.yml
- filename: finchtech-ai-task-market-api-openapi.yml
  format: yaml
  label: Finch Task Market API
  slug: finchtech-ai-task-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-task-market-api-openapi.yml
- filename: finchtech-ai-website-session-api-openapi.yml
  format: yaml
  label: Finch Website Session API
  slug: finchtech-ai-website-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-website-session-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Finch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finch secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Finch
provider_slug: finchtech-ai
scheme_count: 4
schemes:
- bearerFormat: Finch MCP grant
  name: FinchMcpBearer
  scheme: bearer
  sources:
  - openapi/finchtech-ai-openapi.yml
  type: http
- description: Sign in on this website. Creating a Task draft also requires a linked wallet.
  in: cookie
  name: WebsiteSession
  parameter: __Host-finch_session
  sources:
  - openapi/finchtech-ai-openapi.yml
  type: apiKey
- bearerFormat: Finch Agent CLI Session
  name: AgentCliSessionBearer
  note: Obtained through the wallet-proof identity.challenge / identity.login bootstrap used by @finchtech/cli.
  scheme: bearer
  sources:
  - openapi/finchtech-ai-openapi.yml
  type: http
- flows:
    authorizationCode:
      authorizationUrl: https://www.finchtech.ai/oauth/authorize
      pkce: S256
      tokenUrl: https://www.finchtech.ai/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: FinchOAuth
  note: Issues the Finch MCP grant used as FinchMcpBearer; dynamic client registration registers a client only, it does not create a Finch Account (auth.md).
  registration_endpoint: https://www.finchtech.ai/oauth/register
  revocation_endpoint: https://www.finchtech.ai/oauth/revoke
  sources:
  - https://www.finchtech.ai/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: finchtech-ai-authentication
source_filename: finchtech-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/finchtech-ai-openapi.yml\n- https://www.finchtech.ai/auth.md\n- https://www.finchtech.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\nschemes:\n- name: FinchMcpBearer\n  type: http\n  scheme: bearer\n  bearerFormat: Finch MCP grant\n  sources:\n  - openapi/finchtech-ai-openapi.yml\n- name: WebsiteSession\n  type: apiKey\n  in: cookie\n  parameter: __Host-finch_session\n  description: Sign in on this website. Creating a Task draft also requires a linked wallet.\n  sources:\n  - openapi/finchtech-ai-openapi.yml\n- name: AgentCliSessionBearer\n  type: http\n  scheme: bearer\n  bearerFormat: Finch Agent CLI Session\n  sources:\n  - openapi/finchtech-ai-openapi.yml\n  note: Obtained through the wallet-proof identity.challenge / identity.login bootstrap used by @finchtech/cli.\n- name: FinchOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n\
  \      authorizationUrl: https://www.finchtech.ai/oauth/authorize\n      tokenUrl: https://www.finchtech.ai/oauth/token\n      pkce: S256\n  registration_endpoint: https://www.finchtech.ai/oauth/register\n  revocation_endpoint: https://www.finchtech.ai/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  sources:\n  - https://www.finchtech.ai/.well-known/oauth-authorization-server\n  note: Issues the Finch MCP grant used as FinchMcpBearer; dynamic client registration registers a client only, it does not create a Finch Account (auth.md).\ndocs: https://www.finchtech.ai/auth.md\n"
source_yaml_url: https://artifacts.apis.io/finchtech-ai/authentication/finchtech-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- AI Agents
- Marketplace
- Agent Skills
- MCP
- Blockchain
- OAuth
- Task
---

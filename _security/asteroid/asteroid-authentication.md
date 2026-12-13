---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: asteroid-agent-profile-pools-api-openapi.yml
  format: yaml
  label: Asteroid Agent Profile Pools API
  slug: asteroid-agent-profile-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agent-profile-pools-api-openapi.yml
- filename: asteroid-agent-profiles-api-openapi.yml
  format: yaml
  label: Asteroid Agent Profiles API
  slug: asteroid-agent-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agent-profiles-api-openapi.yml
- filename: asteroid-agents-api-openapi.yml
  format: yaml
  label: Asteroid Agents API
  slug: asteroid-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agents-api-openapi.yml
- filename: asteroid-context-api-openapi.yml
  format: yaml
  label: Asteroid Context API
  slug: asteroid-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-context-api-openapi.yml
- filename: asteroid-documentation-api-openapi.yml
  format: yaml
  label: Asteroid Documentation API
  slug: asteroid-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-documentation-api-openapi.yml
- filename: asteroid-execution-api-openapi.yml
  format: yaml
  label: Asteroid Execution API
  slug: asteroid-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-execution-api-openapi.yml
- filename: asteroid-files-api-openapi.yml
  format: yaml
  label: Asteroid Files API
  slug: asteroid-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-files-api-openapi.yml
- filename: asteroid-profile-groups-api-openapi.yml
  format: yaml
  label: Asteroid Profile Groups API
  slug: asteroid-profile-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-profile-groups-api-openapi.yml
- filename: asteroid-profiles-api-openapi.yml
  format: yaml
  label: Asteroid Profiles API
  slug: asteroid-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-profiles-api-openapi.yml
- filename: asteroid-schema-api-openapi.yml
  format: yaml
  label: Asteroid Schema API
  slug: asteroid-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-schema-api-openapi.yml
- filename: asteroid-secrets-api-openapi.yml
  format: yaml
  label: Asteroid Secrets API
  slug: asteroid-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-secrets-api-openapi.yml
- filename: asteroid-vault-api-openapi.yml
  format: yaml
  label: Asteroid Vault API
  slug: asteroid-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-vault-api-openapi.yml
- filename: asteroid-webhooks-api-openapi.yml
  format: yaml
  label: Asteroid Webhooks API
  slug: asteroid-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-webhooks-api-openapi.yml
- filename: asteroid-workflow-versions-api-openapi.yml
  format: yaml
  label: Asteroid Workflow Versions API
  slug: asteroid-workflow-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-workflow-versions-api-openapi.yml
- filename: asteroid-workflows-api-openapi.yml
  format: yaml
  label: Asteroid Workflows API
  slug: asteroid-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-workflows-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Asteroid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Asteroid secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Asteroid
provider_slug: asteroid
scheme_count: 3
schemes:
- description: Send your API key in the X-Api-Key header. A key belongs to one organization; every request it makes acts in that organization. Any member of the organization can create and revoke keys at platform.asteroid.ai/keys.
  env_var: ASTEROID_API_KEY
  in: header
  key_prefix_example: sk_...
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/asteroid-agents-openapi.yml
  type: apiKey
- authorization_endpoint: https://login.asteroid.ai/oauth2/authorize
  authorization_server: https://login.asteroid.ai
  description: The MCP server signs you in through the browser. It does not take an API key.
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: MCP OAuth
  pkce:
  - S256
  protected_resource_metadata: https://mcp.asteroid.ai/.well-known/oauth-protected-resource
  scopes:
  - email
  - offline_access
  - openid
  - profile
  sources:
  - https://mcp.asteroid.ai/.well-known/oauth-authorization-server
  - https://docs.asteroid.ai/mcp/install
  surface: https://mcp.asteroid.ai/mcp
  type: oauth2
- description: asteroid login prints a code and opens your browser; ASTEROID_API_KEY can be set instead for non-interactive use.
  name: CLI device sign-in
  sources:
  - https://docs.asteroid.ai/cli/install
  surface: asteroid CLI
  type: oauth2-device
slug: asteroid-authentication
source_filename: asteroid-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.asteroid.ai/api-reference/overview\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/asteroid-agents-openapi.yml\n  description: Send your API key in the X-Api-Key header. A key belongs to one organization; every request it makes acts in that organization. Any member of the organization can create and revoke keys at\n    platform.asteroid.ai/keys.\n  key_prefix_example: sk_...\n  env_var: ASTEROID_API_KEY\n- name: MCP OAuth\n  type: oauth2\n  surface: https://mcp.asteroid.ai/mcp\n  description: The MCP server signs you in through the browser. It does not take an API key.\n  protected_resource_metadata: https://mcp.asteroid.ai/.well-known/oauth-protected-resource\n  authorization_server: https://login.asteroid.ai\n  authorization_endpoint: https://login.asteroid.ai/oauth2/authorize\n\
  \  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce:\n  - S256\n  dynamic_client_registration: true\n  scopes:\n  - email\n  - offline_access\n  - openid\n  - profile\n  sources:\n  - https://mcp.asteroid.ai/.well-known/oauth-authorization-server\n  - https://docs.asteroid.ai/mcp/install\n- name: CLI device sign-in\n  type: oauth2-device\n  surface: asteroid CLI\n  description: asteroid login prints a code and opens your browser; ASTEROID_API_KEY can be set instead for non-interactive use.\n  sources:\n  - https://docs.asteroid.ai/cli/install\ndocs: https://docs.asteroid.ai/api-reference/overview\nderived_from: openapi/asteroid-agents-openapi.yml\ndocs_pages:\n- https://docs.asteroid.ai/api-reference/overview\n- https://docs.asteroid.ai/sdks/setup\n- https://docs.asteroid.ai/mcp/install\n- https://docs.asteroid.ai/cli/install\n"
source_yaml_url: https://artifacts.apis.io/asteroid/authentication/asteroid-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Browser Automation
- Computer Use
- AI Agents
- Healthcare
- Workflow Automation
- Prior Authorization
- MCP
---

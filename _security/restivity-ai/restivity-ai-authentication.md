---
anonymous_access: false
api_key_in: []
api_specs:
- filename: restivity-ai-comments-api-openapi.yml
  format: yaml
  label: Restivity Comments API
  slug: restivity-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-comments-api-openapi.yml
- filename: restivity-ai-focus-api-openapi.yml
  format: yaml
  label: Restivity Focus API
  slug: restivity-ai-focus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-focus-api-openapi.yml
- filename: restivity-ai-pomodoro-api-openapi.yml
  format: yaml
  label: Restivity Pomodoro API
  slug: restivity-ai-pomodoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-pomodoro-api-openapi.yml
- filename: restivity-ai-profile-api-openapi.yml
  format: yaml
  label: Restivity Profile API
  slug: restivity-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-profile-api-openapi.yml
- filename: restivity-ai-projects-api-openapi.yml
  format: yaml
  label: Restivity Projects API
  slug: restivity-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-projects-api-openapi.yml
- filename: restivity-ai-public-api-openapi.yml
  format: yaml
  label: Restivity Public API
  slug: restivity-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-public-api-openapi.yml
- filename: restivity-ai-tags-api-openapi.yml
  format: yaml
  label: Restivity Tags API
  slug: restivity-ai-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-tags-api-openapi.yml
- filename: restivity-ai-tasks-api-openapi.yml
  format: yaml
  label: Restivity Tasks API
  slug: restivity-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-tasks-api-openapi.yml
- filename: restivity-ai-teams-api-openapi.yml
  format: yaml
  label: Restivity Teams API
  slug: restivity-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-teams-api-openapi.yml
- filename: restivity-ai-work-sessions-api-openapi.yml
  format: yaml
  label: Restivity Work Sessions API
  slug: restivity-ai-work-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-work-sessions-api-openapi.yml
- filename: restivity-ai-workspaces-api-openapi.yml
  format: yaml
  label: Restivity Workspaces API
  slug: restivity-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-workspaces-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Restivity Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Restivity secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Restivity
provider_slug: restivity-ai
scheme_count: 1
schemes:
- description: 'OAuth 2.1 authorization code with PKCE (S256). Use Dynamic Client Registration (RFC 7591) via POST /api/oauth/register, then drive the user through /oauth/authorize → /api/oauth/token. profile:delete is intentionally not offered: account removal is human-only.'
  flows:
  - authorizationUrl: https://restivity.ai/oauth/authorize
    flow: authorizationCode
    scopes: 18
    tokenUrl: https://restivity.ai/api/oauth/token
  name: oauth2
  sources:
  - openapi/restivity-ai-openapi.json
  type: oauth2
slug: restivity-ai-authentication
source_filename: restivity-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/restivity-ai-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://restivity.ai/oauth/authorize\n    tokenUrl: https://restivity.ai/api/oauth/token\n    scopes: 18\n  description: 'OAuth 2.1 authorization code with PKCE (S256). Use Dynamic Client Registration\n    (RFC 7591) via POST /api/oauth/register, then drive the user through /oauth/authorize →\n    /api/oauth/token. profile:delete is intentionally not offered: account removal is human-only.'\n  sources:\n  - openapi/restivity-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/restivity-ai/authentication/restivity-ai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Productivity
- Artificial Intelligence
- Task Management
- Time Tracking
- Invoicing
---

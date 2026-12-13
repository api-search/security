---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trytaskin-ai-discovery-api-openapi.yml
  format: yaml
  label: Taskin Discovery API
  slug: trytaskin-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-discovery-api-openapi.yml
- filename: trytaskin-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskin Tasks API
  slug: trytaskin-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-tasks-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Taskin Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Taskin secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Taskin
provider_slug: trytaskin-ai
scheme_count: 1
schemes:
- description: Optional OAuth 2.1 with PKCE for account-scoped access. See https://trytaskin.ai/auth.md
  flows:
  - authorizationUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/token
  name: oauth2
  sources:
  - openapi/trytaskin-ai-openapi.json
  type: oauth2
slug: trytaskin-ai-authentication
source_filename: trytaskin-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/trytaskin-ai-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/token\n    scopes: 3\n  description: Optional OAuth 2.1 with PKCE for account-scoped access. See https://trytaskin.ai/auth.md\n  sources:\n  - openapi/trytaskin-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/trytaskin-ai/authentication/trytaskin-ai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Marketplace
- Artificial Intelligence
- Human-in-the-loop
- Automation
- Task Management
---

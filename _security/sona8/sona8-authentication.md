---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sona8-analysis-runs-api-openapi.yml
  format: yaml
  label: Sona8 Analysis Runs API
  slug: sona8-analysis-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-analysis-runs-api-openapi.yml
- filename: sona8-employees-api-openapi.yml
  format: yaml
  label: Sona8 Employees API
  slug: sona8-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-employees-api-openapi.yml
- filename: sona8-interviews-api-openapi.yml
  format: yaml
  label: Sona8 Interviews API
  slug: sona8-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-interviews-api-openapi.yml
- filename: sona8-me-api-openapi.yml
  format: yaml
  label: Sona8 Me API
  slug: sona8-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-me-api-openapi.yml
- filename: sona8-observations-api-openapi.yml
  format: yaml
  label: Sona8 Observations API
  slug: sona8-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-observations-api-openapi.yml
- filename: sona8-opt-outs-api-openapi.yml
  format: yaml
  label: Sona8 Opt Outs API
  slug: sona8-opt-outs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-opt-outs-api-openapi.yml
- filename: sona8-organizations-api-openapi.yml
  format: yaml
  label: Sona8 Organizations API
  slug: sona8-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-organizations-api-openapi.yml
- filename: sona8-participants-api-openapi.yml
  format: yaml
  label: Sona8 Participants API
  slug: sona8-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-participants-api-openapi.yml
- filename: sona8-projects-api-openapi.yml
  format: yaml
  label: Sona8 Projects API
  slug: sona8-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-projects-api-openapi.yml
- filename: sona8-rehearsal-chats-api-openapi.yml
  format: yaml
  label: Sona8 Rehearsal Chats API
  slug: sona8-rehearsal-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-rehearsal-chats-api-openapi.yml
- filename: sona8-reports-api-openapi.yml
  format: yaml
  label: Sona8 Reports API
  slug: sona8-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-reports-api-openapi.yml
- filename: sona8-setup-chats-api-openapi.yml
  format: yaml
  label: Sona8 Setup Chats API
  slug: sona8-setup-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona8/openapi/sona8-setup-chats-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sona8 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sona8 secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sona8
provider_slug: sona8
scheme_count: 1
schemes:
- description: 'The person''s Supabase access token: the one the MCP server''s OAuth flow hands out, or a signed-in session''s. Machines may instead send an API key (sona8_k_...) created under Settings > Organisation > API keys. Keys run as their service member under RLS. Read permissions and membership-only reads require read scope; other capabilities require write scope, whatever the HTTP method. Scope limits the '
  name: bearer
  scheme: bearer
  sources:
  - openapi/sona8-openapi.yml
  type: http
slug: sona8-authentication
source_filename: sona8-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/sona8-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'The person''s Supabase access token: the one the MCP server''s OAuth flow hands\n    out, or a signed-in session''s. Machines may instead send an API key (sona8_k_...) created\n    under Settings > Organisation > API keys. Keys run as their service member under RLS. Read\n    permissions and membership-only reads require read scope; other capabilities require write\n    scope, whatever the HTTP method. Scope limits the '\n  sources:\n  - openapi/sona8-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sona8/authentication/sona8-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Voice Interviews
- Employee Listening
- Organisational Research
- Process Mining
- Change Management
- HR Technology
- MCP
- Y Combinator
---

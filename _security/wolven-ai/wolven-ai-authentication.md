---
anonymous_access: true
api_key_in: []
api_specs:
- filename: wolven-ai-applications-api-openapi.yml
  format: yaml
  label: Wolven Applications API
  slug: wolven-ai-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-applications-api-openapi.yml
- filename: wolven-ai-candidates-api-openapi.yml
  format: yaml
  label: Wolven Candidates API
  slug: wolven-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-candidates-api-openapi.yml
- filename: wolven-ai-company-api-openapi.yml
  format: yaml
  label: Wolven Company API
  slug: wolven-ai-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-company-api-openapi.yml
- filename: wolven-ai-dashboard-api-openapi.yml
  format: yaml
  label: Wolven Dashboard API
  slug: wolven-ai-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-dashboard-api-openapi.yml
- filename: wolven-ai-interviews-api-openapi.yml
  format: yaml
  label: Wolven Interviews API
  slug: wolven-ai-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-interviews-api-openapi.yml
- filename: wolven-ai-offers-and-feedback-api-openapi.yml
  format: yaml
  label: Wolven Offers and feedback API
  slug: wolven-ai-offers-and-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-offers-and-feedback-api-openapi.yml
- filename: wolven-ai-offices-api-openapi.yml
  format: yaml
  label: Wolven Offices API
  slug: wolven-ai-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-offices-api-openapi.yml
- filename: wolven-ai-profile-api-openapi.yml
  format: yaml
  label: Wolven Profile API
  slug: wolven-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-profile-api-openapi.yml
- filename: wolven-ai-public-jobs-api-openapi.yml
  format: yaml
  label: Wolven Public jobs API
  slug: wolven-ai-public-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-public-jobs-api-openapi.yml
- filename: wolven-ai-reports-api-openapi.yml
  format: yaml
  label: Wolven Reports API
  slug: wolven-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-reports-api-openapi.yml
- filename: wolven-ai-role-team-api-openapi.yml
  format: yaml
  label: Wolven Role team API
  slug: wolven-ai-role-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-role-team-api-openapi.yml
- filename: wolven-ai-roles-api-openapi.yml
  format: yaml
  label: Wolven Roles API
  slug: wolven-ai-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-roles-api-openapi.yml
- filename: wolven-ai-scheduling-api-openapi.yml
  format: yaml
  label: Wolven Scheduling API
  slug: wolven-ai-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-scheduling-api-openapi.yml
- filename: wolven-ai-scorecards-api-openapi.yml
  format: yaml
  label: Wolven Scorecards API
  slug: wolven-ai-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-scorecards-api-openapi.yml
- filename: wolven-ai-team-api-openapi.yml
  format: yaml
  label: Wolven Team API
  slug: wolven-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-team-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wolven Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wolven declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Wolven
provider_slug: wolven-ai
scheme_count: 3
schemes:
- detail: Personal API key from Your profile → API keys, shown once, up to 20 per team member; acts with its owner’s current permissions; revocable at once.
  key_prefix: wlv_
  name: apiKey
  public_exception: GET /jobs/{company} needs no key
  scheme: bearer
  surface: REST API https://wolven.ai/api/v1
  type: http
- authorization_server: https://wolven.ai/api/auth
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  name: mcp-employers-oauth
  pkce:
  - S256
  registration:
  - Client ID Metadata Documents
  - dynamic client registration (https://wolven.ai/api/auth/oauth2/register)
  scopes:
  - openid
  - profile
  - email
  - offline_access
  surface: MCP https://wolven.ai/mcp/employers
  type: oauth2
- detail: No sign-in.
  name: mcp-candidates-none
  surface: MCP https://wolven.ai/mcp/candidates
  type: none
slug: wolven-ai-authentication
source_filename: wolven-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://wolven.ai/help/api\n- https://wolven.ai/developers/api\n- https://wolven.ai/.well-known/oauth-authorization-server\n- https://wolven.ai/.well-known/oauth-protected-resource/mcp/employers\ndocs: https://wolven.ai/help/api\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  surface: REST API https://wolven.ai/api/v1\n  key_prefix: wlv_\n  detail: Personal API key from Your profile → API keys, shown once, up to 20 per team member; acts with its owner’s\n    current permissions; revocable at once.\n  public_exception: GET /jobs/{company} needs no key\n- name: mcp-employers-oauth\n  type: oauth2\n  surface: MCP https://wolven.ai/mcp/employers\n  authorization_server: https://wolven.ai/api/auth\n  registration:\n  - Client ID Metadata Documents\n  - dynamic client registration (https://wolven.ai/api/auth/oauth2/register)\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n\
  \  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n- name: mcp-candidates-none\n  type: none\n  surface: MCP https://wolven.ai/mcp/candidates\n  detail: No sign-in.\n"
source_yaml_url: https://artifacts.apis.io/wolven-ai/authentication/wolven-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Applicant Tracking
- Recruiting
- Hiring
- Human Resources
- MCP
- Webhook
---

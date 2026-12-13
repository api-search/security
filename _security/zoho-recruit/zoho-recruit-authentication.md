---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zoho-recruit-candidates-api-openapi.yml
  format: yaml
  label: Zoho Recruit Candidates API
  slug: zoho-recruit-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-recruit/openapi/zoho-recruit-candidates-api-openapi.yml
- filename: zoho-recruit-job-openings-api-openapi.yml
  format: yaml
  label: Zoho Recruit Job Openings API
  slug: zoho-recruit-job-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-recruit/openapi/zoho-recruit-job-openings-api-openapi.yml
- filename: zoho-recruit-zoho-recruit-api-api-openapi.yml
  format: yaml
  label: Zoho Recruit Zoho Recruit API
  slug: zoho-recruit-zoho-recruit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-recruit/openapi/zoho-recruit-zoho-recruit-api-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zoho Recruit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoho Recruit secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zoho Recruit
provider_slug: zoho-recruit
scheme_count: 2
schemes:
- description: 'OAuth 2.0 access token sent as ''Authorization: Zoho-oauthtoken {access_token}''.'
  in: header
  name: ZohoOAuth
  parameter: Authorization
  sources:
  - openapi/zoho-recruit-candidates-api-openapi.yml
  - openapi/zoho-recruit-job-openings-api-openapi.yml
  - openapi/zoho-recruit-zoho-recruit-api-api-openapi.yml
  type: apiKey
- authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
  description: Each access token will be valid only for an hour. Refresh tokens have an unlimited lifetime until revoked. Accounts server is data-center specific (.com, .eu, .in, .com.cn, .jp, .com.au).
  flows:
  - authorization_code
  - refresh_token
  name: Zoho OAuth 2.0
  type: oauth2
slug: zoho-recruit-authentication
source_filename: zoho-recruit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.zoho.com/recruit/developer-guide/apiv2/oauth-overview.html\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ZohoOAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'OAuth 2.0 access token sent as ''Authorization: Zoho-oauthtoken {access_token}''.'\n  sources:\n  - openapi/zoho-recruit-candidates-api-openapi.yml\n  - openapi/zoho-recruit-job-openings-api-openapi.yml\n  - openapi/zoho-recruit-zoho-recruit-api-api-openapi.yml\n- name: Zoho OAuth 2.0\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n  description: Each access token will be valid only for an hour. Refresh tokens have an unlimited lifetime until\n    revoked. Accounts server is data-center specific (.com, .eu, .in, .com.cn, .jp, .com.au).\ndocs: https://www.zoho.com/recruit/developer-guide/apiv2/oauth-overview.html\n"
source_yaml_url: https://artifacts.apis.io/zoho-recruit/authentication/zoho-recruit-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Applicant Tracking
- Recruiting
- Recruitment CRM
- Human Resources
- Zoho
---

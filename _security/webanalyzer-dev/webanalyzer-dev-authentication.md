---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webanalyzer-dev-analyses-api-openapi.yml
  format: yaml
  label: WebAnalyzer Analyses API
  slug: webanalyzer-dev-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-analyses-api-openapi.yml
- filename: webanalyzer-dev-analyze-api-openapi.yml
  format: yaml
  label: WebAnalyzer Analyze API
  slug: webanalyzer-dev-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-analyze-api-openapi.yml
- filename: webanalyzer-dev-leaderboard-api-openapi.yml
  format: yaml
  label: WebAnalyzer Leaderboard API
  slug: webanalyzer-dev-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-leaderboard-api-openapi.yml
- filename: webanalyzer-dev-sandbox-api-openapi.yml
  format: yaml
  label: WebAnalyzer Sandbox API
  slug: webanalyzer-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-sandbox-api-openapi.yml
- filename: webanalyzer-dev-webanalyzer-api-api-openapi.yml
  format: yaml
  label: WebAnalyzer WebAnalyzer API
  slug: webanalyzer-dev-webanalyzer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-webanalyzer-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WebAnalyzer Authentication
name_suffix: Authentication
oauth_flows: []
overview: WebAnalyzer secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WebAnalyzer
provider_slug: webanalyzer-dev
scheme_count: 1
schemes:
- description: OPTIONAL. Every endpoint works with no credential at all. For agent stacks that require an OAuth flow, register at /api/v1/oauth/register (RFC 7591) and exchange client credentials for a token at /api/v1/oauth/token — discovery at /.well-known/oauth-authorization-server (RFC 8414). Tokens grant no extra privilege.
  name: optionalBearer
  scheme: bearer
  sources:
  - openapi/webanalyzer-dev-openapi.json
  type: http
slug: webanalyzer-dev-authentication
source_filename: webanalyzer-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/webanalyzer-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: optionalBearer\n  type: http\n  scheme: bearer\n  description: OPTIONAL. Every endpoint works with no credential at all. For agent stacks that\n    require an OAuth flow, register at /api/v1/oauth/register (RFC 7591) and exchange client\n    credentials for a token at /api/v1/oauth/token — discovery at /.well-known/oauth-authorization-server\n    (RFC 8414). Tokens grant no extra privilege.\n  sources:\n  - openapi/webanalyzer-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webanalyzer-dev/authentication/webanalyzer-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Web Analytics
- SEO
- Performance
- Accessibility
- AI Readiness
---

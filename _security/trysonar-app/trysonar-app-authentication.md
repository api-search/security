---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trysonar-app-ad-spy-api-openapi.yml
  format: yaml
  label: Sonar Ad Spy API
  slug: trysonar-app-ad-spy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-ad-spy-api-openapi.yml
- filename: trysonar-app-apps-api-openapi.yml
  format: yaml
  label: Sonar Apps API
  slug: trysonar-app-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-apps-api-openapi.yml
- filename: trysonar-app-charts-api-openapi.yml
  format: yaml
  label: Sonar Charts API
  slug: trysonar-app-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-charts-api-openapi.yml
- filename: trysonar-app-keywords-api-openapi.yml
  format: yaml
  label: Sonar Keywords API
  slug: trysonar-app-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-keywords-api-openapi.yml
- filename: trysonar-app-screenshots-api-openapi.yml
  format: yaml
  label: Sonar Screenshots API
  slug: trysonar-app-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-screenshots-api-openapi.yml
- filename: trysonar-app-workspace-api-openapi.yml
  format: yaml
  label: Sonar Workspace API
  slug: trysonar-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-workspace-api-openapi.yml
- filename: trysonar-app-write-api-openapi.yml
  format: yaml
  label: Sonar Write API
  slug: trysonar-app-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-write-api-openapi.yml
auth_types: []
description: Authentication methods for Sonar API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sonar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sonar declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sonar
provider_slug: trysonar-app
scheme_count: 2
schemes:
- evidence: 'Pass your key as a bearer token on every request: curl "https://api.trysonar.app/api/v1/apps/search?q=meditation&store=ios" \ -H "Authorization: Bearer aso_your_api_key_here"'
  header: Authorization
  how_to_obtain: Keys are created at /developers in the dashboard and use the prefix aso_ followed by 64 hex characters.
  location: header
  name: API Key
  scopes:
  - read
  - write
  type: http-bearer
- authorize_url: https://clerk.trysonar.app/oauth/authorize
  evidence: Sonar supports OAuth 2.0 bearer authentication for the hosted MCP endpoint and direct /api/v1 calls.
  flows:
  - authorization_code
  how_to_obtain: OAuth‑capable MCP clients discover the authorization server via a 401 response, register via dynamic client registration, and complete the authorization‑code + PKCE flow in the browser.
  name: OAuth 2.0
  scopes:
  - read
  - write
  type: oauth2
slug: trysonar-app-authentication
source_filename: trysonar-app-authentication.yml
source_heading: Authentication Profile
source_url: https://trysonar.app/docs/api/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trysonar.app/docs/api/authentication\nsources:\n- https://trysonar.app/docs/api/authentication\n- https://trysonar.app/.well-known/oauth-authorization-server\n- https://trysonar.app/docs/mcp\n- https://trysonar.app/blog/app-onboarding-that-protects-day-1-retention\ndescription: Authentication methods for Sonar API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Pass your key as a bearer token on every request: curl \"https://api.trysonar.app/api/v1/apps/search?q=meditation&store=ios\" \\ -H\n    \"Authorization: Bearer aso_your_api_key_here\"'\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - write\n  how_to_obtain: Keys are created at /developers in the dashboard and use the prefix aso_ followed by 64 hex characters.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Sonar supports OAuth 2.0 bearer authentication for the hosted MCP endpoint\
  \ and direct /api/v1 calls.\n  flows:\n  - authorization_code\n  authorize_url: https://clerk.trysonar.app/oauth/authorize\n  scopes:\n  - read\n  - write\n  how_to_obtain: OAuth‑capable MCP clients discover the authorization server via a 401 response, register via dynamic client registration, and\n    complete the authorization‑code + PKCE flow in the browser.\ndocs: https://trysonar.app/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/trysonar-app/authentication/trysonar-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- ASO
- Mobile
- SEO
- Analytics
- Artificial Intelligence
---

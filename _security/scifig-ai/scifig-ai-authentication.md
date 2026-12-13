---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scifig-ai-capabilities-api-openapi.yml
  format: yaml
  label: SciFig Capabilities API
  slug: scifig-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-capabilities-api-openapi.yml
- filename: scifig-ai-charts-api-openapi.yml
  format: yaml
  label: SciFig Charts API
  slug: scifig-ai-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-charts-api-openapi.yml
- filename: scifig-ai-credits-api-openapi.yml
  format: yaml
  label: SciFig Credits API
  slug: scifig-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-credits-api-openapi.yml
- filename: scifig-ai-files-api-openapi.yml
  format: yaml
  label: SciFig Files API
  slug: scifig-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-files-api-openapi.yml
- filename: scifig-ai-flowcharts-api-openapi.yml
  format: yaml
  label: SciFig Flowcharts API
  slug: scifig-ai-flowcharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-flowcharts-api-openapi.yml
- filename: scifig-ai-images-api-openapi.yml
  format: yaml
  label: SciFig Images API
  slug: scifig-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-images-api-openapi.yml
- filename: scifig-ai-jobs-api-openapi.yml
  format: yaml
  label: SciFig Jobs API
  slug: scifig-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-jobs-api-openapi.yml
- filename: scifig-ai-openapi-json-api-openapi.yml
  format: yaml
  label: SciFig Openapi.json API
  slug: scifig-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-json-api-openapi.yml
- filename: scifig-ai-openapi-yaml-api-openapi.yml
  format: yaml
  label: SciFig Openapi.yaml API
  slug: scifig-ai-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-yaml-api-openapi.yml
- filename: scifig-ai-pricing-api-openapi.yml
  format: yaml
  label: SciFig Pricing API
  slug: scifig-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-pricing-api-openapi.yml
auth_types: []
description: Authentication methods for SciFig API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SciFig Authentication
name_suffix: Authentication
oauth_flows: []
overview: SciFig declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SciFig
provider_slug: scifig-ai
scheme_count: 2
schemes:
- evidence: 'Send `Authorization: Bearer <credential>` on every request except `GET /pricing`, `GET /openapi.json` and `GET /openapi.yaml`.'
  header: Authorization
  how_to_obtain: Create API keys under Settings → API Keys (keys start with `sk_live_`) or obtain OAuth access tokens after approving a client (tokens start with `sf_at_`).
  location: header
  name: Bearer authentication
  scopes:
  - images:generate
  - images:edit
  - images:convert
  - charts:generate
  - flowcharts:generate
  - files:write
  - jobs:read
  - credits:read
  type: http-bearer
- evidence: MCP clients use OAuth 2.1 with PKCE. Access tokens (`sf_at_…`) are valid for 1 hour.
  flows:
  - authorization_code
  how_to_obtain: Register a client (dynamic registration) and perform an authorization request with PKCE; token endpoint authentication is `none` (public clients) or `client_secret_basic`.
  name: MCP OAuth 2.1 with PKCE
  scopes:
  - offline_access
  type: oauth2
slug: scifig-ai-authentication
source_filename: scifig-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://scifig.ai/docs/api/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scifig.ai/docs/api/authentication\nsources:\n- https://scifig.ai/docs/api/authentication\n- https://scifig.ai/docs/api/authentication.md\ndescription: Authentication methods for SciFig API\nschemes:\n- type: http-bearer\n  name: Bearer authentication\n  evidence: 'Send `Authorization: Bearer <credential>` on every request except `GET /pricing`, `GET /openapi.json` and `GET /openapi.yaml`.'\n  location: header\n  header: Authorization\n  scopes:\n  - images:generate\n  - images:edit\n  - images:convert\n  - charts:generate\n  - flowcharts:generate\n  - files:write\n  - jobs:read\n  - credits:read\n  how_to_obtain: Create API keys under Settings → API Keys (keys start with `sk_live_`) or obtain OAuth access tokens after approving a client\n    (tokens start with `sf_at_`).\n- type: oauth2\n  name: MCP OAuth 2.1 with PKCE\n  evidence: MCP clients use OAuth 2.1 with PKCE. Access\
  \ tokens (`sf_at_…`) are valid for 1 hour.\n  flows:\n  - authorization_code\n  scopes:\n  - offline_access\n  how_to_obtain: Register a client (dynamic registration) and perform an authorization request with PKCE; token endpoint authentication is `none`\n    (public clients) or `client_secret_basic`.\ndocs: https://scifig.ai/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/scifig-ai/authentication/scifig-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Scientific Figures
- Image Generation
- Software-as-a-Service
- Company
---

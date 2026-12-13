---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shiply-now-auth-api-openapi.yml
  format: yaml
  label: Shiply Auth API
  slug: shiply-now-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-auth-api-openapi.yml
- filename: shiply-now-custom-domains-api-openapi.yml
  format: yaml
  label: Shiply Custom Domains API
  slug: shiply-now-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-custom-domains-api-openapi.yml
- filename: shiply-now-domains-api-openapi.yml
  format: yaml
  label: Shiply Domains API
  slug: shiply-now-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-domains-api-openapi.yml
- filename: shiply-now-publish-api-openapi.yml
  format: yaml
  label: Shiply Publish API
  slug: shiply-now-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-publish-api-openapi.yml
- filename: shiply-now-publishes-api-openapi.yml
  format: yaml
  label: Shiply Publishes API
  slug: shiply-now-publishes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-publishes-api-openapi.yml
- filename: shiply-now-sites-api-openapi.yml
  format: yaml
  label: Shiply Sites API
  slug: shiply-now-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-sites-api-openapi.yml
- filename: shiply-now-variables-api-openapi.yml
  format: yaml
  label: Shiply Variables API
  slug: shiply-now-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiply-now/openapi/shiply-now-variables-api-openapi.yml
auth_types: []
description: Authentication is performed by passing an API key as a Bearer token in the Authorization header. API keys are created in the dashboard or obtained via the agent email‑code onboarding flow.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shiply Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shiply declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Shiply
provider_slug: shiply-now
scheme_count: 1
schemes:
- evidence: 'Pass your key as a Bearer token: curl -X POST https://shiply.now/api/v1/publish \ -H "Authorization: Bearer shp_…"'
  header: Authorization
  how_to_obtain: Keys are created in the dashboard (sign in → API keys → Create key) or obtained via the agent email‑code onboarding flow.
  location: header
  name: API Key
  type: http-bearer
slug: shiply-now-authentication
source_filename: shiply-now-authentication.yml
source_heading: Authentication Profile
source_url: https://shiply.now/docs/auth
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shiply.now/docs/auth\nsources:\n- https://shiply.now/docs/auth\n- https://shiply.now/docs/getting-started/authentication\n- https://shiply.now/docs/mcp\n- https://shiply.now/docs/getting-started\ndescription: Authentication is performed by passing an API key as a Bearer token in the Authorization header. API keys are created in the dashboard\n  or obtained via the agent email‑code onboarding flow.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Pass your key as a Bearer token: curl -X POST https://shiply.now/api/v1/publish \\ -H \"Authorization: Bearer shp_…\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are created in the dashboard (sign in → API keys → Create key) or obtained via the agent email‑code onboarding flow.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://shiply.now/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/shiply-now/authentication/shiply-now-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Hosting
- Static Sites
- Anonymous Publishing
- Serverless
---

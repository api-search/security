---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ensights-authentication-api-openapi.yml
  format: yaml
  label: enSights Authentication API
  slug: ensights-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-authentication-api-openapi.yml
- filename: ensights-fleets-management-api-openapi.yml
  format: yaml
  label: enSights Fleets Management API
  slug: ensights-fleets-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-fleets-management-api-openapi.yml
- filename: ensights-insights-alerts-api-openapi.yml
  format: yaml
  label: enSights Insights & Alerts API
  slug: ensights-insights-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-insights-alerts-api-openapi.yml
- filename: ensights-maintenance-api-openapi.yml
  format: yaml
  label: enSights Maintenance API
  slug: ensights-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-maintenance-api-openapi.yml
- filename: ensights-solar-api-openapi.yml
  format: yaml
  label: enSights Solar API
  slug: ensights-solar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-solar-api-openapi.yml
- filename: ensights-storage-api-openapi.yml
  format: yaml
  label: enSights Storage API
  slug: ensights-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-storage-api-openapi.yml
auth_types: []
description: Authentication schemes for enSights
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: enSights Authentication
name_suffix: Authentication
oauth_flows: []
overview: enSights declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: enSights
provider_slug: ensights
scheme_count: 1
schemes:
- evidence: Authenticates a third‑party application using its app key and secret, returning an access token for subsequent API calls.
  header: accesstoken
  how_to_obtain: Obtain by POST to https://external-api.ensights.ai/app/auth with JSON body containing appKey and appSecret.
  location: header
  name: accesstoken
  type: apiKey
slug: ensights-authentication
source_filename: ensights-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.ensights.ai/reference/post_app-auth
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.ensights.ai/reference/post_app-auth\nsources:\n- https://docs.ensights.ai/reference/post_app-auth\n- https://docs.ensights.ai/reference/post_app-auth\n- https://docs.ensights.ai/reference/post_app-auth.md\ndescription: Authentication schemes for enSights\nschemes:\n- type: apiKey\n  name: accesstoken\n  evidence: Authenticates a third‑party application using its app key and secret, returning an access token for subsequent API calls.\n  location: header\n  header: accesstoken\n  how_to_obtain: Obtain by POST to https://external-api.ensights.ai/app/auth with JSON body containing appKey and appSecret.\nnote: No OAuth2, HTTP Bearer, or other authentication schemes are documented.\ndocs: https://docs.ensights.ai/reference/post_app-auth\n"
source_yaml_url: https://artifacts.apis.io/ensights/authentication/ensights-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Analytics
- Artificial Intelligence
- Energy Management
- Business Intelligence
---

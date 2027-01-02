---
anonymous_access: false
api_key_in: []
api_specs:
- filename: loice-campaigns-api-openapi.yml
  format: yaml
  label: Loice Campaigns API
  slug: loice-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-campaigns-api-openapi.yml
- filename: loice-employee-search-api-openapi.yml
  format: yaml
  label: Loice Employee Search API
  slug: loice-employee-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-employee-search-api-openapi.yml
- filename: loice-enrich-api-openapi.yml
  format: yaml
  label: Loice Enrich API
  slug: loice-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-enrich-api-openapi.yml
- filename: loice-find-api-openapi.yml
  format: yaml
  label: Loice Find API
  slug: loice-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-find-api-openapi.yml
- filename: loice-icp-api-openapi.yml
  format: yaml
  label: Loice Icp API
  slug: loice-icp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-icp-api-openapi.yml
- filename: loice-lead-lists-api-openapi.yml
  format: yaml
  label: Loice Lead Lists API
  slug: loice-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-lead-lists-api-openapi.yml
- filename: loice-lead-search-api-openapi.yml
  format: yaml
  label: Loice Lead Search API
  slug: loice-lead-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-lead-search-api-openapi.yml
- filename: loice-linkedin-search-api-openapi.yml
  format: yaml
  label: Loice Linkedin Search API
  slug: loice-linkedin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-linkedin-search-api-openapi.yml
- filename: loice-openapi-json-api-openapi.yml
  format: yaml
  label: Loice Openapi.json API
  slug: loice-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-openapi-json-api-openapi.yml
- filename: loice-points-api-openapi.yml
  format: yaml
  label: Loice Points API
  slug: loice-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loice/openapi/loice-points-api-openapi.yml
auth_types: []
description: Loice uses a workspace API key sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Loice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loice declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Loice
provider_slug: loice
scheme_count: 1
schemes:
- evidence: Every request carries a workspace API key as a bearer token.
  header: Authorization
  how_to_obtain: Create a key in the app under Settings → API Keys; the key is shown once when created.
  location: header
  name: Bearer
  type: http-bearer
slug: loice-authentication
source_filename: loice-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.loice.ai/authentication.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.loice.ai/authentication.md\nsources:\n- https://docs.loice.ai/authentication.md\n- https://docs.loice.ai/quickstart.md\ndescription: Loice uses a workspace API key sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request carries a workspace API key as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the app under Settings → API Keys; the key is shown once when created.\nnote: No other authentication methods (apiKey, oauth2, etc.) are documented.\ndocs: https://docs.loice.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/loice/authentication/loice-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Lead Generation
- Marketing
- Sales Automation
- Data Enrichment
---

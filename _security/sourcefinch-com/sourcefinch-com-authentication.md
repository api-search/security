---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sourcefinch-com-catalog-api-openapi.yml
  format: yaml
  label: SourceFinch Catalog API
  slug: sourcefinch-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-catalog-api-openapi.yml
- filename: sourcefinch-com-delivery-api-openapi.yml
  format: yaml
  label: SourceFinch Delivery API
  slug: sourcefinch-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-delivery-api-openapi.yml
- filename: sourcefinch-com-evidence-api-openapi.yml
  format: yaml
  label: SourceFinch Evidence API
  slug: sourcefinch-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-evidence-api-openapi.yml
- filename: sourcefinch-com-meta-api-openapi.yml
  format: yaml
  label: SourceFinch Meta API
  slug: sourcefinch-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-meta-api-openapi.yml
- filename: sourcefinch-com-records-api-openapi.yml
  format: yaml
  label: SourceFinch Records API
  slug: sourcefinch-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-records-api-openapi.yml
- filename: sourcefinch-com-runs-api-openapi.yml
  format: yaml
  label: SourceFinch Runs API
  slug: sourcefinch-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-runs-api-openapi.yml
- filename: sourcefinch-com-sources-api-openapi.yml
  format: yaml
  label: SourceFinch Sources API
  slug: sourcefinch-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-sources-api-openapi.yml
- filename: sourcefinch-com-workspace-api-openapi.yml
  format: yaml
  label: SourceFinch Workspace API
  slug: sourcefinch-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-workspace-api-openapi.yml
auth_types: []
description: Authentication methods as published on SourceFinch documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SourceFinch Authentication
name_suffix: Authentication
oauth_flows: []
overview: SourceFinch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SourceFinch
provider_slug: sourcefinch-com
scheme_count: 2
schemes:
- evidence: Create a project API key in Console → API & access (a write key, to create sources) and keep it in an environment variable.
  header: Authorization
  how_to_obtain: Create a project API key in Console → API & access (a write key, to create sources).
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Sign-in uses OAuth in your browser; no key is pasted into the assistant.
  how_to_obtain: Sign‑in uses OAuth in your browser.
  name: OAuth
  type: oauth2
slug: sourcefinch-com-authentication
source_filename: sourcefinch-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sourcefinch.com/docs/quickstart
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sourcefinch.com/docs/quickstart\nsources:\n- https://sourcefinch.com/docs/quickstart\n- https://sourcefinch.com/docs\ndescription: Authentication methods as published on SourceFinch documentation.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Create a project API key in Console → API & access (a write key, to create sources) and keep it in an environment variable.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a project API key in Console → API & access (a write key, to create sources).\n- type: oauth2\n  name: OAuth\n  evidence: Sign-in uses OAuth in your browser; no key is pasted into the assistant.\n  how_to_obtain: Sign‑in uses OAuth in your browser.\ndocs: https://sourcefinch.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/sourcefinch-com/authentication/sourcefinch-com-authentication.yml
summary_line: 2 schemes
tags:
- Data
- Monitoring
- Automation
- Company
---

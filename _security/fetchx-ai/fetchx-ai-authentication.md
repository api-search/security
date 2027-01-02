---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fetchx-ai-batches-api-openapi.yml
  format: yaml
  label: FetchX Batches API
  slug: fetchx-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-batches-api-openapi.yml
- filename: fetchx-ai-browser-sessions-api-openapi.yml
  format: yaml
  label: FetchX Browser sessions API
  slug: fetchx-ai-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-browser-sessions-api-openapi.yml
- filename: fetchx-ai-captchas-api-openapi.yml
  format: yaml
  label: FetchX Captchas API
  slug: fetchx-ai-captchas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-captchas-api-openapi.yml
- filename: fetchx-ai-feedback-api-openapi.yml
  format: yaml
  label: FetchX Feedback API
  slug: fetchx-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-feedback-api-openapi.yml
- filename: fetchx-ai-fetch-api-openapi.yml
  format: yaml
  label: FetchX Fetch API
  slug: fetchx-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-fetch-api-openapi.yml
- filename: fetchx-ai-logins-api-openapi.yml
  format: yaml
  label: FetchX Logins API
  slug: fetchx-ai-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-logins-api-openapi.yml
- filename: fetchx-ai-service-api-openapi.yml
  format: yaml
  label: FetchX Service API
  slug: fetchx-ai-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-service-api-openapi.yml
- filename: fetchx-ai-usage-api-openapi.yml
  format: yaml
  label: FetchX Usage API
  slug: fetchx-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-usage-api-openapi.yml
auth_types: []
description: Authentication and keys
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FetchX Authentication
name_suffix: Authentication
oauth_flows: []
overview: FetchX declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FetchX
provider_slug: fetchx-ai
scheme_count: 1
schemes:
- evidence: 'Every API call sends `Authorization: Bearer fxk_...`.'
  header: Authorization
  how_to_obtain: Keys are created in the console under API keys and shown once; they can also be obtained via the Connect flow for agents and CLIs.
  location: header
  name: API Key
  type: apiKey
slug: fetchx-ai-authentication
source_filename: fetchx-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://fetchx.ai/docs/authentication.md
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://fetchx.ai/docs/authentication.md\nsources:\n- https://fetchx.ai/docs/authentication.md\n- https://fetchx.ai/docs/authentication\n- https://fetchx.ai/docs/quickstart.md\n- https://fetchx.ai/docs\ndescription: Authentication and keys\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Every API call sends `Authorization: Bearer fxk_...`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are created in the console under API keys and shown once; they can also be obtained via the Connect flow for agents and\n    CLIs.\nnote: No OAuth2, http‑basic, http‑bearer, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://fetchx.ai/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/fetchx-ai/authentication/fetchx-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Web Scraping
- Artificial Intelligence
- Data
---

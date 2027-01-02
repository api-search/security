---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plexe-auth-api-openapi.yml
  format: yaml
  label: Plexe Auth API
  slug: plexe-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-auth-api-openapi.yml
- filename: plexe-autosuggest-api-openapi.yml
  format: yaml
  label: Plexe Autosuggest API
  slug: plexe-autosuggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-autosuggest-api-openapi.yml
- filename: plexe-batches-api-openapi.yml
  format: yaml
  label: Plexe Batches API
  slug: plexe-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-batches-api-openapi.yml
- filename: plexe-catalogue-search-api-openapi.yml
  format: yaml
  label: Plexe Catalogue search API
  slug: plexe-catalogue-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-catalogue-search-api-openapi.yml
- filename: plexe-data-api-openapi.yml
  format: yaml
  label: Plexe Data API
  slug: plexe-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-data-api-openapi.yml
- filename: plexe-database-api-openapi.yml
  format: yaml
  label: Plexe Database API
  slug: plexe-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-database-api-openapi.yml
- filename: plexe-feedback-api-openapi.yml
  format: yaml
  label: Plexe Feedback API
  slug: plexe-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-feedback-api-openapi.yml
- filename: plexe-health-api-openapi.yml
  format: yaml
  label: Plexe Health API
  slug: plexe-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-health-api-openapi.yml
- filename: plexe-hotel-mapping-api-openapi.yml
  format: yaml
  label: Plexe Hotel mapping API
  slug: plexe-hotel-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-hotel-mapping-api-openapi.yml
- filename: plexe-models-api-openapi.yml
  format: yaml
  label: Plexe Models API
  slug: plexe-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-models-api-openapi.yml
- filename: plexe-plexerestapi-api-openapi.yml
  format: yaml
  label: Plexe Plexe Rest API
  slug: plexe-plexerestapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-plexerestapi-api-openapi.yml
- filename: plexe-room-mapping-api-openapi.yml
  format: yaml
  label: Plexe Room mapping API
  slug: plexe-room-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-room-mapping-api-openapi.yml
- filename: plexe-system-api-openapi.yml
  format: yaml
  label: Plexe System API
  slug: plexe-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-system-api-openapi.yml
- filename: plexe-uploads-api-openapi.yml
  format: yaml
  label: Plexe Uploads API
  slug: plexe-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-uploads-api-openapi.yml
- filename: plexe-usage-api-openapi.yml
  format: yaml
  label: Plexe Usage API
  slug: plexe-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-usage-api-openapi.yml
- filename: plexe-vision-api-openapi.yml
  format: yaml
  label: Plexe Vision API
  slug: plexe-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-vision-api-openapi.yml
auth_types: []
description: Authentication schemes for the Plexe Platform API (api.plexe.ai) and the Plexe Models API (model.plexe.ai)
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Plexe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plexe declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Plexe
provider_slug: plexe
scheme_count: 3
schemes:
- api: plexe:plexe-platform-api
  evidence: Must be included in the `x-api-key` header of all API requests
  header: x-api-key
  how_to_obtain: Create via the Console (Settings → API Keys) or programmatically via the API
  location: header
  name: API Key
  type: apiKey
- api: plexe:plexe-platform-api
  evidence: 'Option 1: Include your key in the `Authorization` header as a Bearer token'
  name: API key as Bearer token (Platform)
  scheme: bearer
  source: https://docs.plexe.ai/pages/platform/reference/introduction.md
  type: http
- api: plexe:plexe-models-api
  bearerFormat: rms_...
  evidence: 'Your API key, sent as `Authorization: Bearer <key>`. The same key signs you in to the portal.'
  how_to_obtain: 'Sign up at https://sandbox.plexe.ai/signup (Free plan: API key straight away, no card)'
  name: bearerAuth (Models API)
  scheme: bearer
  source: https://sandbox.plexe.ai/openapi.json
  type: http
slug: plexe-authentication
source_filename: plexe-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.plexe.ai/pages/platform/explanation/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.plexe.ai/pages/platform/explanation/authentication.md\nsources:\n- https://docs.plexe.ai/pages/platform/explanation/authentication.md\n- https://docs.plexe.ai/pages/platform/reference/endpoints/auth.md\n- https://docs.plexe.ai/pages/platform/reference/introduction.md\n- https://sandbox.plexe.ai/openapi.json\ndescription: Authentication schemes for the Plexe Platform API (api.plexe.ai) and the Plexe Models API (model.plexe.ai)\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Must be included in the `x-api-key` header of all API requests\n  location: header\n  header: x-api-key\n  how_to_obtain: Create via the Console (Settings → API Keys) or programmatically via the API\n  api: plexe:plexe-platform-api\n- type: http\n  scheme: bearer\n  name: API key as Bearer token (Platform)\n  api: plexe:plexe-platform-api\n  evidence: 'Option 1: Include your key in the `Authorization`\
  \ header as a Bearer token'\n  source: https://docs.plexe.ai/pages/platform/reference/introduction.md\n- type: http\n  scheme: bearer\n  name: bearerAuth (Models API)\n  api: plexe:plexe-models-api\n  bearerFormat: rms_...\n  evidence: 'Your API key, sent as `Authorization: Bearer <key>`. The same key signs you in to the portal.'\n  source: https://sandbox.plexe.ai/openapi.json\n  how_to_obtain: 'Sign up at https://sandbox.plexe.ai/signup (Free plan: API key straight away, no card)'\ndocs: https://docs.plexe.ai/pages/platform/explanation/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/plexe/authentication/plexe-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Machine Learning
- AI Agents
- Travel
- Hotels
- Room Mapping
---

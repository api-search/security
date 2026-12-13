---
anonymous_access: false
api_key_in: []
api_specs:
- filename: varg-ai-account-api-openapi.yml
  format: yaml
  label: varg.ai Account API
  slug: varg-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-account-api-openapi.yml
- filename: varg-ai-analytics-api-openapi.yml
  format: yaml
  label: varg.ai Analytics API
  slug: varg-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-analytics-api-openapi.yml
- filename: varg-ai-billing-api-openapi.yml
  format: yaml
  label: varg.ai Billing API
  slug: varg-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-billing-api-openapi.yml
- filename: varg-ai-files-api-openapi.yml
  format: yaml
  label: varg.ai Files API
  slug: varg-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-files-api-openapi.yml
- filename: varg-ai-folders-api-openapi.yml
  format: yaml
  label: varg.ai Folders API
  slug: varg-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-folders-api-openapi.yml
- filename: varg-ai-generation-api-openapi.yml
  format: yaml
  label: varg.ai Generation API
  slug: varg-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-generation-api-openapi.yml
- filename: varg-ai-jobs-api-openapi.yml
  format: yaml
  label: varg.ai Jobs API
  slug: varg-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-jobs-api-openapi.yml
- filename: varg-ai-lineage-api-openapi.yml
  format: yaml
  label: varg.ai Lineage API
  slug: varg-ai-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-lineage-api-openapi.yml
- filename: varg-ai-presets-api-openapi.yml
  format: yaml
  label: varg.ai Presets API
  slug: varg-ai-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-presets-api-openapi.yml
- filename: varg-ai-pricing-api-openapi.yml
  format: yaml
  label: varg.ai Pricing API
  slug: varg-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-pricing-api-openapi.yml
- filename: varg-ai-skills-api-openapi.yml
  format: yaml
  label: varg.ai Skills API
  slug: varg-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-skills-api-openapi.yml
- filename: varg-ai-templates-api-openapi.yml
  format: yaml
  label: varg.ai Templates API
  slug: varg-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-templates-api-openapi.yml
- filename: varg-ai-tools-api-openapi.yml
  format: yaml
  label: varg.ai Tools API
  slug: varg-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-tools-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: varg.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: varg.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: varg.ai
provider_slug: varg-ai
scheme_count: 1
schemes:
- evidence: varg uses a single API key (`VARG_API_KEY`) for all AI generation. This key authenticates you with the varg API, which routes requests to the right AI provider ...
  header: Authorization
  how_to_obtain: Get an API key at https://app.varg.ai or run `bunx vargai login`.
  location: header
  name: Bearer token
  type: http-bearer
slug: varg-ai-authentication
source_filename: varg-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.varg.ai/authentication.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.varg.ai/authentication.md\nsources:\n- https://docs.varg.ai/authentication.md\n- https://docs.varg.ai/api-reference/account/list-api-keys.md\n- https://docs.varg.ai/api-reference/account/create-an-api-key.md\n- https://docs.varg.ai/api-reference/account/rename-an-api-key.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: varg uses a single API key (`VARG_API_KEY`) for all AI generation. This key authenticates you with the varg API, which routes requests\n    to the right AI provider ...\n  location: header\n  header: Authorization\n  how_to_obtain: Get an API key at https://app.varg.ai or run `bunx vargai login`.\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://docs.varg.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/varg-ai/authentication/varg-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Platform
- Collaboration
---

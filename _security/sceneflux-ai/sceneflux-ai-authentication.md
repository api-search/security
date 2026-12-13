---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sceneflux-ai-assets-api-openapi.yml
  format: yaml
  label: SceneFlux AI Assets API
  slug: sceneflux-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-assets-api-openapi.yml
- filename: sceneflux-ai-billing-api-openapi.yml
  format: yaml
  label: SceneFlux AI Billing API
  slug: sceneflux-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-billing-api-openapi.yml
- filename: sceneflux-ai-catalog-api-openapi.yml
  format: yaml
  label: SceneFlux AI Catalog API
  slug: sceneflux-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-catalog-api-openapi.yml
- filename: sceneflux-ai-coupons-api-openapi.yml
  format: yaml
  label: SceneFlux AI Coupons API
  slug: sceneflux-ai-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-coupons-api-openapi.yml
- filename: sceneflux-ai-credits-api-openapi.yml
  format: yaml
  label: SceneFlux AI Credits API
  slug: sceneflux-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-credits-api-openapi.yml
- filename: sceneflux-ai-jobs-api-openapi.yml
  format: yaml
  label: SceneFlux AI Jobs API
  slug: sceneflux-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-jobs-api-openapi.yml
- filename: sceneflux-ai-media-api-openapi.yml
  format: yaml
  label: SceneFlux AI Media API
  slug: sceneflux-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-media-api-openapi.yml
- filename: sceneflux-ai-project-history-api-openapi.yml
  format: yaml
  label: SceneFlux AI Project History API
  slug: sceneflux-ai-project-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-project-history-api-openapi.yml
- filename: sceneflux-ai-projects-api-openapi.yml
  format: yaml
  label: SceneFlux AI Projects API
  slug: sceneflux-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-projects-api-openapi.yml
- filename: sceneflux-ai-queue-api-openapi.yml
  format: yaml
  label: SceneFlux AI Queue API
  slug: sceneflux-ai-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-queue-api-openapi.yml
- filename: sceneflux-ai-quotes-api-openapi.yml
  format: yaml
  label: SceneFlux AI Quotes API
  slug: sceneflux-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-quotes-api-openapi.yml
- filename: sceneflux-ai-references-api-openapi.yml
  format: yaml
  label: SceneFlux AI References API
  slug: sceneflux-ai-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-references-api-openapi.yml
- filename: sceneflux-ai-scripts-api-openapi.yml
  format: yaml
  label: SceneFlux AI Scripts API
  slug: sceneflux-ai-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-scripts-api-openapi.yml
- filename: sceneflux-ai-session-api-openapi.yml
  format: yaml
  label: SceneFlux AI Session API
  slug: sceneflux-ai-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-session-api-openapi.yml
- filename: sceneflux-ai-usage-api-openapi.yml
  format: yaml
  label: SceneFlux AI Usage API
  slug: sceneflux-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SceneFlux AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SceneFlux AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SceneFlux AI
provider_slug: sceneflux-ai
scheme_count: 1
schemes:
- description: '`sf_<prefix>_<secret>` API key (keys issued before 2026-12 start with `gmp_` and keep working)'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/sceneflux-ai-openapi.yml
  type: http
slug: sceneflux-ai-authentication
source_filename: sceneflux-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/sceneflux-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: '`sf_<prefix>_<secret>` API key (keys issued before 2026-12 start with `gmp_`\n    and keep working)'\n  sources:\n  - openapi/sceneflux-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sceneflux-ai/authentication/sceneflux-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Video Generation
- Artificial Intelligence
- Automation
- Education
---

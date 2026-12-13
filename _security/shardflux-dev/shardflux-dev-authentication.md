---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shardflux-dev-billing-api-openapi.yml
  format: yaml
  label: Shardflux Billing API
  slug: shardflux-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-billing-api-openapi.yml
- filename: shardflux-dev-browser-profiles-api-openapi.yml
  format: yaml
  label: Shardflux Browser profiles API
  slug: shardflux-dev-browser-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-browser-profiles-api-openapi.yml
- filename: shardflux-dev-client-versions-api-openapi.yml
  format: yaml
  label: Shardflux Client versions API
  slug: shardflux-dev-client-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-client-versions-api-openapi.yml
- filename: shardflux-dev-egress-policy-api-openapi.yml
  format: yaml
  label: Shardflux Egress policy API
  slug: shardflux-dev-egress-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-egress-policy-api-openapi.yml
- filename: shardflux-dev-entitlements-api-openapi.yml
  format: yaml
  label: Shardflux Entitlements API
  slug: shardflux-dev-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-entitlements-api-openapi.yml
- filename: shardflux-dev-feedback-api-openapi.yml
  format: yaml
  label: Shardflux Feedback API
  slug: shardflux-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-feedback-api-openapi.yml
- filename: shardflux-dev-operations-api-openapi.yml
  format: yaml
  label: Shardflux Operations API
  slug: shardflux-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-operations-api-openapi.yml
- filename: shardflux-dev-organizations-api-openapi.yml
  format: yaml
  label: Shardflux Organizations API
  slug: shardflux-dev-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-organizations-api-openapi.yml
- filename: shardflux-dev-principal-api-openapi.yml
  format: yaml
  label: Shardflux Principal API
  slug: shardflux-dev-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-principal-api-openapi.yml
- filename: shardflux-dev-projects-api-openapi.yml
  format: yaml
  label: Shardflux Projects API
  slug: shardflux-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-projects-api-openapi.yml
- filename: shardflux-dev-secrets-api-openapi.yml
  format: yaml
  label: Shardflux Secrets API
  slug: shardflux-dev-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-secrets-api-openapi.yml
- filename: shardflux-dev-template-builds-api-openapi.yml
  format: yaml
  label: Shardflux Template builds API
  slug: shardflux-dev-template-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-template-builds-api-openapi.yml
- filename: shardflux-dev-template-drafts-api-openapi.yml
  format: yaml
  label: Shardflux Template drafts API
  slug: shardflux-dev-template-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-template-drafts-api-openapi.yml
- filename: shardflux-dev-templates-api-openapi.yml
  format: yaml
  label: Shardflux Templates API
  slug: shardflux-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-templates-api-openapi.yml
- filename: shardflux-dev-tool-tokens-api-openapi.yml
  format: yaml
  label: Shardflux Tool tokens API
  slug: shardflux-dev-tool-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-tool-tokens-api-openapi.yml
- filename: shardflux-dev-usage-and-spend-api-openapi.yml
  format: yaml
  label: Shardflux Usage and spend API
  slug: shardflux-dev-usage-and-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-usage-and-spend-api-openapi.yml
- filename: shardflux-dev-volumes-api-openapi.yml
  format: yaml
  label: Shardflux Volumes API
  slug: shardflux-dev-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-volumes-api-openapi.yml
- filename: shardflux-dev-workspaces-api-openapi.yml
  format: yaml
  label: Shardflux Workspaces API
  slug: shardflux-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shardflux-dev/openapi/shardflux-dev-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Shardflux Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shardflux secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Shardflux
provider_slug: shardflux-dev
scheme_count: 1
schemes:
- bearerFormat: sfk_<key_id>_<secret>
  name: apiKey
  scheme: bearer
  sources:
  - openapi/shardflux-dev-openapi.json
  type: http
slug: shardflux-dev-authentication
source_filename: shardflux-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shardflux-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: sfk_<key_id>_<secret>\n  sources:\n  - openapi/shardflux-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shardflux-dev/authentication/shardflux-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Serverless Compute
- AI Agents
- GPU Rendering
- Developer Tools
- Cloud Infrastructure
---

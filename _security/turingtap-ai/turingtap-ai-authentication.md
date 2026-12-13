---
anonymous_access: false
api_key_in: []
api_specs:
- filename: turingtap-ai-billing-api-openapi.yml
  format: yaml
  label: TuringTap Billing API
  slug: turingtap-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-billing-api-openapi.yml
- filename: turingtap-ai-handoffs-api-openapi.yml
  format: yaml
  label: TuringTap Handoffs API
  slug: turingtap-ai-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-handoffs-api-openapi.yml
- filename: turingtap-ai-health-api-openapi.yml
  format: yaml
  label: TuringTap Health API
  slug: turingtap-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-health-api-openapi.yml
- filename: turingtap-ai-keys-api-openapi.yml
  format: yaml
  label: TuringTap Keys API
  slug: turingtap-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-keys-api-openapi.yml
- filename: turingtap-ai-me-api-openapi.yml
  format: yaml
  label: TuringTap Me API
  slug: turingtap-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-me-api-openapi.yml
- filename: turingtap-ai-push-api-openapi.yml
  format: yaml
  label: TuringTap Push API
  slug: turingtap-ai-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-push-api-openapi.yml
- filename: turingtap-ai-sessions-api-openapi.yml
  format: yaml
  label: TuringTap Sessions API
  slug: turingtap-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-sessions-api-openapi.yml
- filename: turingtap-ai-settings-api-openapi.yml
  format: yaml
  label: TuringTap Settings API
  slug: turingtap-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-settings-api-openapi.yml
- filename: turingtap-ai-stripe-api-openapi.yml
  format: yaml
  label: TuringTap Stripe API
  slug: turingtap-ai-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-stripe-api-openapi.yml
- filename: turingtap-ai-tos-api-openapi.yml
  format: yaml
  label: TuringTap Tos API
  slug: turingtap-ai-tos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-tos-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TuringTap Authentication
name_suffix: Authentication
oauth_flows: []
overview: TuringTap secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TuringTap
provider_slug: turingtap-ai
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/turingtap-ai-openapi.json
  type: http
slug: turingtap-ai-authentication
source_filename: turingtap-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/turingtap-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/turingtap-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/turingtap-ai/authentication/turingtap-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Proxy
- Traffic
- Human-in-the-loop
- MITM
---

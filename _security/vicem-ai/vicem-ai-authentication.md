---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vicem-ai-account-api-openapi.yml
  format: yaml
  label: Vicem Account API
  slug: vicem-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-account-api-openapi.yml
- filename: vicem-ai-invites-api-openapi.yml
  format: yaml
  label: Vicem Invites API
  slug: vicem-ai-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-invites-api-openapi.yml
- filename: vicem-ai-onboarding-api-openapi.yml
  format: yaml
  label: Vicem Onboarding API
  slug: vicem-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-onboarding-api-openapi.yml
- filename: vicem-ai-owner-api-openapi.yml
  format: yaml
  label: Vicem Owner API
  slug: vicem-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-owner-api-openapi.yml
- filename: vicem-ai-receipts-api-openapi.yml
  format: yaml
  label: Vicem Receipts API
  slug: vicem-ai-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-receipts-api-openapi.yml
- filename: vicem-ai-settings-api-openapi.yml
  format: yaml
  label: Vicem Settings API
  slug: vicem-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-settings-api-openapi.yml
- filename: vicem-ai-status-api-openapi.yml
  format: yaml
  label: Vicem Status API
  slug: vicem-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-status-api-openapi.yml
- filename: vicem-ai-today-api-openapi.yml
  format: yaml
  label: Vicem Today API
  slug: vicem-ai-today-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-today-api-openapi.yml
- filename: vicem-ai-upgrade-api-openapi.yml
  format: yaml
  label: Vicem Upgrade API
  slug: vicem-ai-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-upgrade-api-openapi.yml
- filename: vicem-ai-voiceprints-api-openapi.yml
  format: yaml
  label: Vicem Voiceprints API
  slug: vicem-ai-voiceprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-voiceprints-api-openapi.yml
- filename: vicem-ai-waitlist-api-openapi.yml
  format: yaml
  label: Vicem Waitlist API
  slug: vicem-ai-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-waitlist-api-openapi.yml
- filename: vicem-ai-webhooks-api-openapi.yml
  format: yaml
  label: Vicem Webhooks API
  slug: vicem-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vicem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vicem secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vicem
provider_slug: vicem-ai
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Identity Platform (Firebase Auth) ID token of the signed-in owner.
  name: ownerBearer
  scheme: bearer
  sources:
  - openapi/vicem-ai-openapi.json
  type: http
slug: vicem-ai-authentication
source_filename: vicem-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vicem-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ownerBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Identity Platform (Firebase Auth) ID token of the signed-in owner.\n  sources:\n  - openapi/vicem-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vicem-ai/authentication/vicem-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Receptionist
- Call Answering
- Phone forwarding
---

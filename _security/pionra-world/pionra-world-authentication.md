---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pionra-world-ai-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL AI API
  slug: pionra-world-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-ai-api-openapi.yml
- filename: pionra-world-auth-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Auth API
  slug: pionra-world-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-auth-api-openapi.yml
- filename: pionra-world-businesses-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Businesses API
  slug: pionra-world-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-businesses-api-openapi.yml
- filename: pionra-world-cities-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Cities API
  slug: pionra-world-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-cities-api-openapi.yml
- filename: pionra-world-comments-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Comments API
  slug: pionra-world-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-comments-api-openapi.yml
- filename: pionra-world-conversations-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Conversations API
  slug: pionra-world-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-conversations-api-openapi.yml
- filename: pionra-world-countries-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Countries API
  slug: pionra-world-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-countries-api-openapi.yml
- filename: pionra-world-events-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Events API
  slug: pionra-world-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-events-api-openapi.yml
- filename: pionra-world-housing-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Housing API
  slug: pionra-world-housing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-housing-api-openapi.yml
- filename: pionra-world-jobs-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Jobs API
  slug: pionra-world-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-jobs-api-openapi.yml
- filename: pionra-world-marketplace-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Marketplace API
  slug: pionra-world-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-marketplace-api-openapi.yml
- filename: pionra-world-me-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Me API
  slug: pionra-world-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-me-api-openapi.yml
- filename: pionra-world-notifications-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Notifications API
  slug: pionra-world-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-notifications-api-openapi.yml
- filename: pionra-world-posts-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Posts API
  slug: pionra-world-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-posts-api-openapi.yml
- filename: pionra-world-push-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Push API
  slug: pionra-world-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-push-api-openapi.yml
- filename: pionra-world-uploads-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Uploads API
  slug: pionra-world-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-uploads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SMART GADGET HOME SARL Authentication
name_suffix: Authentication
oauth_flows: []
overview: SMART GADGET HOME SARL secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SMART GADGET HOME SARL
provider_slug: pionra-world
scheme_count: 1
schemes:
- bearerFormat: opaque
  description: A session token from /api/v1/auth/login or signup, OR a self-serve AI API key (pionra_sk_…) from Réglages → Développeur. AI-key posts are auto-reviewed by AI moderation — clean ones publish immediately, flagged ones are rejected, and anything uncertain waits in PENDING for a human — and are limited to the key's hourly quota and allowed categories.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pionra-world-openapi.yml
  type: http
slug: pionra-world-authentication
source_filename: pionra-world-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pionra-world-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: A session token from /api/v1/auth/login or signup, OR a self-serve AI API key\n    (pionra_sk_…) from Réglages → Développeur. AI-key posts are auto-reviewed by AI moderation\n    — clean ones publish immediately, flagged ones are rejected, and anything uncertain waits\n    in PENDING for a human — and are limited to the key's hourly quota and allowed categories.\n  sources:\n  - openapi/pionra-world-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pionra-world/authentication/pionra-world-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Community
- Guides
- France
- Multilingual
---

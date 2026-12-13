---
anonymous_access: false
api_key_in: []
api_specs:
- filename: preflight-social-accounts-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Accounts API
  slug: preflight-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-accounts-api-openapi.yml
- filename: preflight-social-ai-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. AI API
  slug: preflight-social-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-ai-api-openapi.yml
- filename: preflight-social-media-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Media API
  slug: preflight-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-media-api-openapi.yml
- filename: preflight-social-posts-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Posts API
  slug: preflight-social-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-posts-api-openapi.yml
- filename: preflight-social-tags-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Tags API
  slug: preflight-social-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-tags-api-openapi.yml
- filename: preflight-social-targets-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Targets API
  slug: preflight-social-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-targets-api-openapi.yml
- filename: preflight-social-validation-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Validation API
  slug: preflight-social-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-validation-api-openapi.yml
- filename: preflight-social-webhooks-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Webhooks API
  slug: preflight-social-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-webhooks-api-openapi.yml
auth_types: []
description: The Preflight API authenticates every request with an API key sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ADMI ENTERPRISES s.r.o. Authentication
name_suffix: Authentication
oauth_flows: []
overview: ADMI ENTERPRISES s.r.o. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ADMI ENTERPRISES s.r.o.
provider_slug: preflight-social
scheme_count: 1
schemes:
- evidence: The Preflight API authenticates every request with an API key sent as a bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create one under Settings → API keys; the key is shown once and stored only as a hash.
  location: header
  name: Bearer
  scopes:
  - posts:read
  - posts:write
  - posts:publish
  - media:read
  - media:write
  - webhooks:read
  - webhooks:write
  - '*'
  type: http-bearer
slug: preflight-social-authentication
source_filename: preflight-social-authentication.yml
source_heading: Authentication Profile
source_url: https://preflight.social/docs/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://preflight.social/docs/authentication\nsources:\n- https://preflight.social/docs/authentication\ndescription: The Preflight API authenticates every request with an API key sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The Preflight API authenticates every request with an API key sent as a bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  scopes:\n  - posts:read\n  - posts:write\n  - posts:publish\n  - media:read\n  - media:write\n  - webhooks:read\n  - webhooks:write\n  - '*'\n  how_to_obtain: Create one under Settings → API keys; the key is shown once and stored only as a hash.\ndocs: https://preflight.social/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/preflight-social/authentication/preflight-social-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Scheduler
- Marketing
- Automation
---

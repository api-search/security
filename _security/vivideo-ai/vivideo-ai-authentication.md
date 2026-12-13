---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vivideo-ai-account-api-openapi.yml
  format: yaml
  label: Vivideo Account API
  slug: vivideo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-account-api-openapi.yml
- filename: vivideo-ai-assets-api-openapi.yml
  format: yaml
  label: Vivideo Assets API
  slug: vivideo-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-assets-api-openapi.yml
- filename: vivideo-ai-avatars-api-openapi.yml
  format: yaml
  label: Vivideo Avatars API
  slug: vivideo-ai-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-avatars-api-openapi.yml
- filename: vivideo-ai-brand-kits-api-openapi.yml
  format: yaml
  label: Vivideo Brand kits API
  slug: vivideo-ai-brand-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-brand-kits-api-openapi.yml
- filename: vivideo-ai-folders-api-openapi.yml
  format: yaml
  label: Vivideo Folders API
  slug: vivideo-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-folders-api-openapi.yml
- filename: vivideo-ai-videos-api-openapi.yml
  format: yaml
  label: Vivideo Videos API
  slug: vivideo-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-videos-api-openapi.yml
- filename: vivideo-ai-voices-api-openapi.yml
  format: yaml
  label: Vivideo Voices API
  slug: vivideo-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-voices-api-openapi.yml
- filename: vivideo-ai-webhooks-api-openapi.yml
  format: yaml
  label: Vivideo Webhooks API
  slug: vivideo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivideo-ai/openapi/vivideo-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Vivideo API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vivideo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vivideo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vivideo
provider_slug: vivideo-ai
scheme_count: 1
schemes:
- evidence: 'An X-API-Key: vv_live_... header works too, if that''s easier for your stack.'
  header: X-API-Key
  how_to_obtain: Create keys in the Vivideo app under Settings → More → API Keys (app.vivideo.ai/account/api-keys).
  location: header
  name: X-API-Key
  type: apiKey
slug: vivideo-ai-authentication
source_filename: vivideo-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.vivideo.ai/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.vivideo.ai/authentication\nsources:\n- https://developers.vivideo.ai/authentication\n- https://developers.vivideo.ai/reference#tag/account/GET/v1\n- https://developers.vivideo.ai/reference\n- https://developers.vivideo.ai/quickstart\ndescription: Authentication schemes for Vivideo API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'An X-API-Key: vv_live_... header works too, if that''s easier for your stack.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create keys in the Vivideo app under Settings → More → API Keys (app.vivideo.ai/account/api-keys).\ndocs: https://developers.vivideo.ai/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vivideo-ai/authentication/vivideo-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Generation
- Free Tier
- Platform
---

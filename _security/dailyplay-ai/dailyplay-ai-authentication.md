---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dailyplay-ai-openapi-generated.yml
  format: yaml
  label: DailyPlay.ai API
  slug: dailyplay-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyplay-ai/openapi/_ae-authored/dailyplay-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for DailyPlay API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DailyPlay.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: DailyPlay.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DailyPlay.ai
provider_slug: dailyplay-ai
scheme_count: 1
schemes:
- evidence: API keys allow your server to authenticate with the DailyPlay API. Keys are created from the dashboard and used in the x-api-key header when making API calls.
  header: x-api-key
  how_to_obtain: Create an API key in the DailyPlay dashboard under Connect → API Keys; the key is shown once and must be stored securely.
  location: header
  name: API Key
  type: apiKey
slug: dailyplay-ai-authentication
source_filename: dailyplay-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.dailyplay.ai/api/api-keys/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.dailyplay.ai/api/api-keys/\nsources:\n- https://docs.dailyplay.ai/api/api-keys/\n- https://docs.dailyplay.ai/api/api-keys\n- https://docs.dailyplay.ai/api/api-keys.md\n- https://docs.dailyplay.ai/api/session-tokens/\ndescription: Authentication schemes for DailyPlay API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: API keys allow your server to authenticate with the DailyPlay API. Keys are created from the dashboard and used in the x-api-key header\n    when making API calls.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an API key in the DailyPlay dashboard under Connect → API Keys; the key is shown once and must be stored securely.\nnote: No OAuth2 or other authentication methods are documented.\ndocs: https://docs.dailyplay.ai/api/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/dailyplay-ai/authentication/dailyplay-ai-authentication.yml
summary_line: 1 scheme
tags:
- Gamification
- Marketing
- No-Code
- Micro-games
- Engagement
---

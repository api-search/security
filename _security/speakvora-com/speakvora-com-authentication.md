---
anonymous_access: false
api_key_in: []
api_specs:
- filename: speakvora-com-feedback-api-openapi.yml
  format: yaml
  label: Speakvora Feedback API
  slug: speakvora-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-feedback-api-openapi.yml
- filename: speakvora-com-listen-api-openapi.yml
  format: yaml
  label: Speakvora Listen API
  slug: speakvora-com-listen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-listen-api-openapi.yml
- filename: speakvora-com-packs-api-openapi.yml
  format: yaml
  label: Speakvora Packs API
  slug: speakvora-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-packs-api-openapi.yml
- filename: speakvora-com-session-api-openapi.yml
  format: yaml
  label: Speakvora Session API
  slug: speakvora-com-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-session-api-openapi.yml
- filename: speakvora-com-speak-api-openapi.yml
  format: yaml
  label: Speakvora Speak API
  slug: speakvora-com-speak-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-speak-api-openapi.yml
- filename: speakvora-com-voices-api-openapi.yml
  format: yaml
  label: Speakvora Voices API
  slug: speakvora-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-voices-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Speakvora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Speakvora declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Speakvora
provider_slug: speakvora-com
scheme_count: 2
schemes:
- evidence: '-H "x-api-key: $SPEAKVORA_KEY" -H "Content-Type: application/json"'
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Send your key as x-api-key or Authorization: Bearer .'
  location: header
  name: Bearer
  type: http-bearer
slug: speakvora-com-authentication
source_filename: speakvora-com-authentication.yml
source_heading: Authentication Profile
source_url: https://speakvora.com/ai-receptionist-cost-and-setup-time-compared
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://speakvora.com/ai-receptionist-cost-and-setup-time-compared\nsources:\n- https://speakvora.com/ai-receptionist-cost-and-setup-time-compared\n- https://speakvora.com/docs\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: '-H \"x-api-key: $SPEAKVORA_KEY\" -H \"Content-Type: application/json\"'\n  location: header\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send your key as x-api-key or Authorization: Bearer .'\n  location: header\ndocs: https://speakvora.com/ai-receptionist-cost-and-setup-time-compared\n"
source_yaml_url: https://artifacts.apis.io/speakvora-com/authentication/speakvora-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Voice
- Automation
- Scheduling
---

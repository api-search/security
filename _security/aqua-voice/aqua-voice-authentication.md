---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aqua-voice-customizations-api-openapi.yml
  format: yaml
  label: Aqua Voice Customizations API
  slug: aqua-voice-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-customizations-api-openapi.yml
- filename: aqua-voice-dictation-api-openapi.yml
  format: yaml
  label: Aqua Voice Dictation API
  slug: aqua-voice-dictation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-dictation-api-openapi.yml
- filename: aqua-voice-principal-api-openapi.yml
  format: yaml
  label: Aqua Voice Principal API
  slug: aqua-voice-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-principal-api-openapi.yml
- filename: aqua-voice-sessions-api-openapi.yml
  format: yaml
  label: Aqua Voice Sessions API
  slug: aqua-voice-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-sessions-api-openapi.yml
- filename: aqua-voice-settings-api-openapi.yml
  format: yaml
  label: Aqua Voice Settings API
  slug: aqua-voice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-settings-api-openapi.yml
- filename: aqua-voice-transcription-api-openapi.yml
  format: yaml
  label: Aqua Voice Transcription API
  slug: aqua-voice-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-transcription-api-openapi.yml
auth_types: []
description: Authentication uses a personal API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aqua Voice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aqua Voice declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aqua Voice
provider_slug: aqua-voice
scheme_count: 1
schemes:
- evidence: 'Shell curl --fail-with-body https://api.aquavoice.com/v1/me \ -H "Authorization: Bearer $AQUA_API_KEY"'
  header: Authorization
  how_to_obtain: Create an API key in the API dashboard.
  location: header
  name: API Key
  type: http-bearer
slug: aqua-voice-authentication
source_filename: aqua-voice-authentication.yml
source_heading: Authentication Profile
source_url: https://aquavoice.com/docs/quickstart
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aquavoice.com/docs/quickstart\nsources:\n- https://aquavoice.com/docs/quickstart\n- https://aquavoice.com/guide\n- https://aquavoice.com/ja/docs/quickstart\n- https://aquavoice.com/docs/quickstart\ndescription: Authentication uses a personal API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Shell curl --fail-with-body https://api.aquavoice.com/v1/me \\ -H \"Authorization: Bearer $AQUA_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the API dashboard.\ndocs: https://aquavoice.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/aqua-voice/authentication/aqua-voice-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Voice
- Dictation
- Speech-to-Text
- Transcription
- Artificial Intelligence
- MCP
- Productivity
---

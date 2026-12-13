---
anonymous_access: false
api_key_in: []
api_specs:
- filename: whispermemos-com-openapi-generated.yml
  format: yaml
  label: Whisper Memos API
  slug: whispermemos-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whispermemos-com/openapi/_ae-authored/whispermemos-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Whisper Memos API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Whisper Memos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Whisper Memos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Whisper Memos
provider_slug: whispermemos-com
scheme_count: 1
schemes:
- evidence: To authenticate with Whisper Memos, use the API Key. You can find your API key in the iOS app, in Settings → Zapier.
  header: X-API-KEY
  how_to_obtain: Find your API key in the iOS app, in Settings → Zapier.
  location: header
  name: API Key
  type: apiKey
slug: whispermemos-com-authentication
source_filename: whispermemos-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.whispermemos.com/02-authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.whispermemos.com/02-authentication\nsources:\n- https://docs.whispermemos.com/02-authentication\n- https://whispermemos.com/kb/getting-started/welcome\ndescription: Authentication schemes for Whisper Memos API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: To authenticate with Whisper Memos, use the API Key. You can find your API key in the iOS app, in Settings → Zapier.\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Find your API key in the iOS app, in Settings → Zapier.\nnote: No OAuth2 or other authentication methods are documented.\ndocs: https://docs.whispermemos.com/02-authentication\n"
source_yaml_url: https://artifacts.apis.io/whispermemos-com/authentication/whispermemos-com-authentication.yml
summary_line: 1 scheme
tags:
- Voice recorder
- Transcription
- iOS App
- Integration
- Meeting Notes
- Audio Journaling
---

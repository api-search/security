---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voicelabs-now-openapi-generated.yml
  format: yaml
  label: VoiceLabs API
  slug: voicelabs-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/_ae-authored/voicelabs-now-openapi-generated.yml
- filename: voicelabs-now-generation-api-openapi.yml
  format: yaml
  label: VoiceLabs Generation API
  slug: voicelabs-now-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-generation-api-openapi.yml
- filename: voicelabs-now-voice-cloning-api-openapi.yml
  format: yaml
  label: VoiceLabs Voice cloning API
  slug: voicelabs-now-voice-cloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voice-cloning-api-openapi.yml
- filename: voicelabs-now-voices-history-api-openapi.yml
  format: yaml
  label: VoiceLabs Voices & history API
  slug: voicelabs-now-voices-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voices-history-api-openapi.yml
auth_types: []
description: Authentication methods as documented on VoiceLabs pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: VoiceLabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: VoiceLabs declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: VoiceLabs
provider_slug: voicelabs-now
scheme_count: 3
schemes:
- evidence: 'Authenticate with the key in an x-api-key header:'
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Send it as Authorization: Bearer instead if your HTTP client only speaks bearer auth.'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: The other is an OAuth 2.1 access token, for software acting on behalf of other people's VoiceLabs accounts rather than your own.
  name: OAuth 2.1
  type: oauth2
slug: voicelabs-now-authentication
source_filename: voicelabs-now-authentication.yml
source_heading: Authentication Profile
source_url: https://voicelabs.now/docs/api
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://voicelabs.now/docs/api\nsources:\n- https://voicelabs.now/docs/api\n- https://voicelabs.now/docs/getting-started\ndescription: Authentication methods as documented on VoiceLabs pages.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Authenticate with the key in an x-api-key header:'\n  location: header\n  header: x-api-key\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send it as Authorization: Bearer instead if your HTTP client only speaks bearer auth.'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth 2.1\n  evidence: The other is an OAuth 2.1 access token, for software acting on behalf of other people's VoiceLabs accounts rather than your own.\ndocs: https://voicelabs.now/docs/api\n"
source_yaml_url: https://artifacts.apis.io/voicelabs-now/authentication/voicelabs-now-authentication.yml
summary_line: 3 schemes
tags:
- Text-to-Speech
- Voice Cloning
- AI Studio
- Browser-Based
- Cloud GPU
- Synthetic Audio
---

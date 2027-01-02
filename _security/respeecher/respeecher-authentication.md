---
anonymous_access: false
api_key_in: []
api_specs:
- filename: respeecher-asyncapi.yml
  format: yaml
  label: Respeecher Space Real-Time TTS API
  slug: respeecher-space-realtime-tts-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/respeecher/asyncapi/respeecher-asyncapi.yml
- filename: respeecher-accents-api-openapi.yml
  format: yaml
  label: Respeecher Accents API
  slug: respeecher-accents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-accents-api-openapi.yml
- filename: respeecher-auth-api-openapi.yml
  format: yaml
  label: Respeecher Auth API
  slug: respeecher-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-auth-api-openapi.yml
- filename: respeecher-calibration-api-openapi.yml
  format: yaml
  label: Respeecher Calibration API
  slug: respeecher-calibration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-calibration-api-openapi.yml
- filename: respeecher-credits-api-openapi.yml
  format: yaml
  label: Respeecher Credits API
  slug: respeecher-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-credits-api-openapi.yml
- filename: respeecher-folders-api-openapi.yml
  format: yaml
  label: Respeecher Folders API
  slug: respeecher-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-folders-api-openapi.yml
- filename: respeecher-healtz-api-openapi.yml
  format: yaml
  label: Respeecher Healtz API
  slug: respeecher-healtz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-healtz-api-openapi.yml
- filename: respeecher-models-api-openapi.yml
  format: yaml
  label: Respeecher Models API
  slug: respeecher-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-models-api-openapi.yml
- filename: respeecher-narration-styles-api-openapi.yml
  format: yaml
  label: Respeecher Narration Styles API
  slug: respeecher-narration-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-narration-styles-api-openapi.yml
- filename: respeecher-notes-api-openapi.yml
  format: yaml
  label: Respeecher Notes API
  slug: respeecher-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-notes-api-openapi.yml
- filename: respeecher-orders-api-openapi.yml
  format: yaml
  label: Respeecher Orders API
  slug: respeecher-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-orders-api-openapi.yml
- filename: respeecher-projects-api-openapi.yml
  format: yaml
  label: Respeecher Projects API
  slug: respeecher-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-projects-api-openapi.yml
- filename: respeecher-recordings-api-openapi.yml
  format: yaml
  label: Respeecher Recordings API
  slug: respeecher-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-recordings-api-openapi.yml
- filename: respeecher-stats-api-openapi.yml
  format: yaml
  label: Respeecher Stats API
  slug: respeecher-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-stats-api-openapi.yml
- filename: respeecher-storage-api-openapi.yml
  format: yaml
  label: Respeecher Storage API
  slug: respeecher-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-storage-api-openapi.yml
- filename: respeecher-tts-api-openapi.yml
  format: yaml
  label: Respeecher Tts API
  slug: respeecher-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-tts-api-openapi.yml
- filename: respeecher-voices-api-openapi.yml
  format: yaml
  label: Respeecher Voices API
  slug: respeecher-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respeecher/openapi/respeecher-voices-api-openapi.yml
auth_types: []
description: Authentication schemes for Respeecher API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Respeecher Authentication
name_suffix: Authentication
oauth_flows: []
overview: Respeecher declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Respeecher
provider_slug: respeecher
scheme_count: 1
schemes:
- evidence: The API key must be included in all subsequent requests in the X-API-Key header, including on the WebSocket handshake.
  header: X-API-Key
  how_to_obtain: Create an API key in the Playground.
  location: header
  name: X-API-Key
  type: apiKey
slug: respeecher-authentication
source_filename: respeecher-authentication.yml
source_heading: Authentication Profile
source_url: https://space.respeecher.com/docs/space/quickstart
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://space.respeecher.com/docs/space/quickstart\nsources:\n- https://space.respeecher.com/docs/space/quickstart\ndescription: Authentication schemes for Respeecher API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: The API key must be included in all subsequent requests in the X-API-Key header, including on the WebSocket handshake.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API key in the Playground.\ndocs: https://space.respeecher.com/docs/space/quickstart\n"
source_yaml_url: https://artifacts.apis.io/respeecher/authentication/respeecher-authentication.yml
summary_line: 1 scheme
tags:
- Voice AI
- Voice Cloning
- Speech to Speech
- Text-to-Speech
- Voice Conversion
- Real-Time
- Media and Entertainment
---

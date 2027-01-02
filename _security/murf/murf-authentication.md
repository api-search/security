---
anonymous_access: false
api_key_in: []
api_specs:
- filename: murf-auth-api-openapi.yml
  format: yaml
  label: Murf Auth API
  slug: murf-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-auth-api-openapi.yml
- filename: murf-jobs-api-openapi.yml
  format: yaml
  label: Murf Jobs API
  slug: murf-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-jobs-api-openapi.yml
- filename: murf-languages-api-openapi.yml
  format: yaml
  label: Murf Languages API
  slug: murf-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-languages-api-openapi.yml
- filename: murf-projects-api-openapi.yml
  format: yaml
  label: Murf Projects API
  slug: murf-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-projects-api-openapi.yml
- filename: murf-text-api-openapi.yml
  format: yaml
  label: Murf Text API
  slug: murf-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-text-api-openapi.yml
- filename: murf-voicechanger-api-openapi.yml
  format: yaml
  label: Murf Voice Changer API
  slug: murf-voicechanger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-voicechanger-api-openapi.yml
- filename: murf-voicecloning-api-openapi.yml
  format: yaml
  label: Murf Voice Cloning API
  slug: murf-voicecloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-voicecloning-api-openapi.yml
- filename: murf-speech-to-text-api-openapi.yml
  format: yaml
  label: Murf Speech To Text API
  slug: murf-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-speech-to-text-api-openapi.yml
- filename: murf-text-to-speech-api-openapi.yml
  format: yaml
  label: Murf Text To Speech API
  slug: murf-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-text-to-speech-api-openapi.yml
auth_types:
- apiKey
description: Murf API authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Murf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Murf secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Murf
provider_slug: murf
scheme_count: 1
schemes:
- evidence: Headers api-key string Required
  header: api-key
  how_to_obtain: Obtain the API key from the Murf dashboard and include it in the request header named "api-key".
  location: header
  name: api-key
  type: apiKey
slug: murf-authentication
source_filename: murf-authentication.yml
source_heading: Authentication Profile
source_url: https://murf.ai/api/docs/api-reference/authentication/generate-token
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://murf.ai/api/docs/api-reference/authentication/generate-token\nsources:\n- https://murf.ai/api/docs/api-reference/authentication/generate-token\n- https://murf.ai/api/docs/resources/api-key-safety\n- https://murf.ai/api/docs/on-premise/operations\ndescription: Murf API authentication\nschemes:\n- type: apiKey\n  name: api-key\n  evidence: Headers api-key string Required\n  location: header\n  header: api-key\n  how_to_obtain: Obtain the API key from the Murf dashboard and include it in the request header named \"api-key\".\ndocs: https://murf.ai/api/docs/api-reference/authentication/generate-token\n"
source_yaml_url: https://artifacts.apis.io/murf/authentication/murf-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Voice
- Text-to-Speech
- Voiceover
- Dubbing
- Audio
- Real-Time
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: elaiio-account-api-tokens-api-openapi.yml
  format: yaml
  label: Elai.io Account & API tokens API
  slug: elaiio-account-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-account-api-tokens-api-openapi.yml
- filename: elaiio-avatars-api-openapi.yml
  format: yaml
  label: Elai.io Avatars API
  slug: elaiio-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-avatars-api-openapi.yml
- filename: elaiio-fonts-api-openapi.yml
  format: yaml
  label: Elai.io Fonts API
  slug: elaiio-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-fonts-api-openapi.yml
- filename: elaiio-llm-api-openapi.yml
  format: yaml
  label: Elai.io LLM API
  slug: elaiio-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-llm-api-openapi.yml
- filename: elaiio-outline-api-openapi.yml
  format: yaml
  label: Elai.io Outline API
  slug: elaiio-outline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-outline-api-openapi.yml
- filename: elaiio-quiz-api-openapi.yml
  format: yaml
  label: Elai.io Quiz API
  slug: elaiio-quiz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-quiz-api-openapi.yml
- filename: elaiio-rendering-api-openapi.yml
  format: yaml
  label: Elai.io Rendering API
  slug: elaiio-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-rendering-api-openapi.yml
- filename: elaiio-story-api-openapi.yml
  format: yaml
  label: Elai.io Story API
  slug: elaiio-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-story-api-openapi.yml
- filename: elaiio-templates-api-openapi.yml
  format: yaml
  label: Elai.io Templates API
  slug: elaiio-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-templates-api-openapi.yml
- filename: elaiio-upload-folders-api-openapi.yml
  format: yaml
  label: Elai.io Upload folders API
  slug: elaiio-upload-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-upload-folders-api-openapi.yml
- filename: elaiio-uploads-api-openapi.yml
  format: yaml
  label: Elai.io Uploads API
  slug: elaiio-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-uploads-api-openapi.yml
- filename: elaiio-users-api-openapi.yml
  format: yaml
  label: Elai.io Users API
  slug: elaiio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-users-api-openapi.yml
- filename: elaiio-videos-api-openapi.yml
  format: yaml
  label: Elai.io Videos API
  slug: elaiio-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-videos-api-openapi.yml
- filename: elaiio-voice-customizations-api-openapi.yml
  format: yaml
  label: Elai.io Voice customizations API
  slug: elaiio-voice-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-voice-customizations-api-openapi.yml
- filename: elaiio-voices-api-openapi.yml
  format: yaml
  label: Elai.io Voices API
  slug: elaiio-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-voices-api-openapi.yml
- filename: elaiio-webhooks-api-openapi.yml
  format: yaml
  label: Elai.io Webhooks API
  slug: elaiio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Elai.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elai.io secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Elai.io
provider_slug: elaiio
scheme_count: 1
schemes:
- in: header
  name: sec0
  parameter: Authorization
  sources:
  - openapi/elaiio-elai-public-api-openapi.yml
  type: apiKey
slug: elaiio-authentication
source_filename: elaiio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/elaiio-elai-public-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: sec0\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/elaiio-elai-public-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/elaiio/authentication/elaiio-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Video Generation
- Automation
- Education
- Sales
---

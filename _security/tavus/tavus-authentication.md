---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tavus-conversations-api-openapi.yml
  format: yaml
  label: Tavus Conversations API
  slug: tavus-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-conversations-api-openapi.yml
- filename: tavus-documents-api-openapi.yml
  format: yaml
  label: Tavus Documents API
  slug: tavus-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-documents-api-openapi.yml
- filename: tavus-guardrails-api-openapi.yml
  format: yaml
  label: Tavus Guardrails API
  slug: tavus-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-guardrails-api-openapi.yml
- filename: tavus-objectives-api-openapi.yml
  format: yaml
  label: Tavus Objectives API
  slug: tavus-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-objectives-api-openapi.yml
- filename: tavus-personas-api-openapi.yml
  format: yaml
  label: Tavus Personas API
  slug: tavus-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-personas-api-openapi.yml
- filename: tavus-pronunciation-dictionaries-api-openapi.yml
  format: yaml
  label: Tavus Pronunciation Dictionaries API
  slug: tavus-pronunciation-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-pronunciation-dictionaries-api-openapi.yml
- filename: tavus-replacements-api-openapi.yml
  format: yaml
  label: Tavus Replacements API
  slug: tavus-replacements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-replacements-api-openapi.yml
- filename: tavus-replicas-api-openapi.yml
  format: yaml
  label: Tavus Replicas API
  slug: tavus-replicas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-replicas-api-openapi.yml
- filename: tavus-transcriptions-api-openapi.yml
  format: yaml
  label: Tavus Transcriptions API
  slug: tavus-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-transcriptions-api-openapi.yml
- filename: tavus-videos-api-openapi.yml
  format: yaml
  label: Tavus Videos API
  slug: tavus-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-videos-api-openapi.yml
- filename: tavus-voices-api-openapi.yml
  format: yaml
  label: Tavus Voices API
  slug: tavus-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-voices-api-openapi.yml
- filename: tavus-connectors-api-openapi.yml
  format: yaml
  label: Tavus Connectors API
  slug: tavus-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-connectors-api-openapi.yml
- filename: tavus-content-verification-api-openapi.yml
  format: yaml
  label: Tavus Content Verification API
  slug: tavus-content-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-content-verification-api-openapi.yml
- filename: tavus-deployments-api-openapi.yml
  format: yaml
  label: Tavus Deployments API
  slug: tavus-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-deployments-api-openapi.yml
- filename: tavus-faces-api-openapi.yml
  format: yaml
  label: Tavus Faces API
  slug: tavus-faces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-faces-api-openapi.yml
- filename: tavus-memory-stores-api-openapi.yml
  format: yaml
  label: Tavus Memory Stores API
  slug: tavus-memory-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-memory-stores-api-openapi.yml
- filename: tavus-pal-tools-api-openapi.yml
  format: yaml
  label: Tavus PAL Tools API
  slug: tavus-pal-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-pal-tools-api-openapi.yml
- filename: tavus-pals-api-openapi.yml
  format: yaml
  label: Tavus PALs API
  slug: tavus-pals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-pals-api-openapi.yml
- filename: tavus-skills-api-openapi.yml
  format: yaml
  label: Tavus Skills API
  slug: tavus-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-skills-api-openapi.yml
- filename: tavus-tools-api-openapi.yml
  format: yaml
  label: Tavus Tools API
  slug: tavus-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-tools-api-openapi.yml
- filename: tavus-lip-sync-api-openapi.yml
  format: yaml
  label: Tavus Lip Sync API
  slug: tavus-lip-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-lip-sync-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tavus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tavus secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tavus
provider_slug: tavus
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/tavus-openapi.yml
  type: apiKey
slug: tavus-authentication
source_filename: tavus-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/tavus-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/tavus-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tavus/authentication/tavus-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Generative AI
- Video
- Conversational AI
- Avatars
- Replicas
- Personalization
- Real-Time
- CVI
- Webhook
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: speakeroo-app-filler-words-api-openapi.yml
  format: yaml
  label: Speakeroo Filler Words API
  slug: speakeroo-app-filler-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-filler-words-api-openapi.yml
- filename: speakeroo-app-me-api-openapi.yml
  format: yaml
  label: Speakeroo Me API
  slug: speakeroo-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-me-api-openapi.yml
- filename: speakeroo-app-pronunciations-api-openapi.yml
  format: yaml
  label: Speakeroo Pronunciations API
  slug: speakeroo-app-pronunciations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-pronunciations-api-openapi.yml
- filename: speakeroo-app-recordings-api-openapi.yml
  format: yaml
  label: Speakeroo Recordings API
  slug: speakeroo-app-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-recordings-api-openapi.yml
- filename: speakeroo-app-rubric-api-openapi.yml
  format: yaml
  label: Speakeroo Rubric API
  slug: speakeroo-app-rubric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-rubric-api-openapi.yml
- filename: speakeroo-app-sessions-api-openapi.yml
  format: yaml
  label: Speakeroo Sessions API
  slug: speakeroo-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-sessions-api-openapi.yml
- filename: speakeroo-app-topics-api-openapi.yml
  format: yaml
  label: Speakeroo Topics API
  slug: speakeroo-app-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-topics-api-openapi.yml
- filename: speakeroo-app-transcripts-api-openapi.yml
  format: yaml
  label: Speakeroo Transcripts API
  slug: speakeroo-app-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-transcripts-api-openapi.yml
auth_types: []
description: Speakeroo authentication schemes
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Speakeroo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Speakeroo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Speakeroo
provider_slug: speakeroo-app
scheme_count: 1
schemes:
- evidence: 'A signed-in learner creates it at https://speakeroo.app/profile and sends it to the REST API as `Authorization: Bearer <key>` (reference: https://speakeroo.app/integrations/api).'
  header: Authorization
  how_to_obtain: A personal API key is created by a signed‑in learner at https://speakeroo.app/profile.
  location: header
  name: Bearer
  type: http-bearer
slug: speakeroo-app-authentication
source_filename: speakeroo-app-authentication.yml
source_heading: Authentication Profile
source_url: https://speakeroo.app/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://speakeroo.app/auth.md\nsources:\n- https://speakeroo.app/auth.md\ndescription: Speakeroo authentication schemes\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'A signed-in learner creates it at https://speakeroo.app/profile and sends it to the REST API as `Authorization: Bearer <key>` (reference:\n    https://speakeroo.app/integrations/api).'\n  location: header\n  header: Authorization\n  how_to_obtain: A personal API key is created by a signed‑in learner at https://speakeroo.app/profile.\ndocs: https://speakeroo.app/auth.md\n"
source_yaml_url: https://artifacts.apis.io/speakeroo-app/authentication/speakeroo-app-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Speaking Coach
- English Learning
- Free
- Web App
---

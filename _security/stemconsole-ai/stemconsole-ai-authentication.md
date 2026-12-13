---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stemconsole-ai-batches-api-openapi.yml
  format: yaml
  label: StemConsole Batches API
  slug: stemconsole-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-batches-api-openapi.yml
- filename: stemconsole-ai-health-api-openapi.yml
  format: yaml
  label: StemConsole Health API
  slug: stemconsole-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-health-api-openapi.yml
- filename: stemconsole-ai-me-api-openapi.yml
  format: yaml
  label: StemConsole Me API
  slug: stemconsole-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-me-api-openapi.yml
- filename: stemconsole-ai-setlists-api-openapi.yml
  format: yaml
  label: StemConsole Setlists API
  slug: stemconsole-ai-setlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-setlists-api-openapi.yml
- filename: stemconsole-ai-splits-api-openapi.yml
  format: yaml
  label: StemConsole Splits API
  slug: stemconsole-ai-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-splits-api-openapi.yml
- filename: stemconsole-ai-uploads-api-openapi.yml
  format: yaml
  label: StemConsole Uploads API
  slug: stemconsole-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-uploads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StemConsole Authentication
name_suffix: Authentication
oauth_flows: []
overview: StemConsole secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StemConsole
provider_slug: stemconsole-ai
scheme_count: 1
schemes:
- description: An API key (sc_live_...) from https://stemconsole.ai/developers/
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/stemconsole-ai-openapi.json
  type: http
slug: stemconsole-ai-authentication
source_filename: stemconsole-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/stemconsole-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: An API key (sc_live_...) from https://stemconsole.ai/developers/\n  sources:\n  - openapi/stemconsole-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stemconsole-ai/authentication/stemconsole-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Audio
- Artificial Intelligence
- Music
- Stem Splitting
- Web App
---

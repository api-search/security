---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nsfwapi-io-balance-api-openapi.yml
  format: yaml
  label: NSFW API Balance API
  slug: nsfwapi-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-balance-api-openapi.yml
- filename: nsfwapi-io-files-api-openapi.yml
  format: yaml
  label: NSFW API Files API
  slug: nsfwapi-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-files-api-openapi.yml
- filename: nsfwapi-io-models-api-openapi.yml
  format: yaml
  label: NSFW API Models API
  slug: nsfwapi-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-models-api-openapi.yml
- filename: nsfwapi-io-tasks-api-openapi.yml
  format: yaml
  label: NSFW API Tasks API
  slug: nsfwapi-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NSFW API Authentication
name_suffix: Authentication
oauth_flows: []
overview: NSFW API secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: NSFW API
provider_slug: nsfwapi-io
scheme_count: 1
schemes:
- description: An active, unexpired API key, `sk-...`. Model restrictions apply to discovery and task creation, including retries.
  name: bearer
  scheme: bearer
  sources:
  - openapi/nsfwapi-io-openapi.yml
  type: http
slug: nsfwapi-io-authentication
source_filename: nsfwapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://nsfwapi.io/docs/authentication.md\n- openapi/nsfwapi-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: An active, unexpired API key, `sk-...`. Model restrictions apply to discovery and task creation, including retries.\n  sources:\n  - openapi/nsfwapi-io-openapi.yml\ndocs: https://nsfwapi.io/docs/authentication\nkey_management:\n  prefix: sk-\n  max_active_keys: 20\n  storage: Only a hash is stored. If you lose the key, replace it.\n  revocation: Revocation takes effect at once.\n  expiration: Keys default to Never expires; an end time can be set in the console.\n  model_scoping: All models or Selected models; out-of-scope lookups, quotes and generation are rejected with model_not_found.\n  spending_limit: Lifetime USD cap per key; does not reset monthly.\n  env_var: NSFWAPI_KEY (REST examples); NSFWAPI_API_KEY (MCP)\nnotes: Every endpoint requires\
  \ the Bearer header, including file uploads. A console session cookie cannot authenticate an API request.\n"
source_yaml_url: https://artifacts.apis.io/nsfwapi-io/authentication/nsfwapi-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Generative AI
- MCP
- Media
---

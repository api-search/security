---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deepswapai-com-batch-photo-api-openapi.yml
  format: yaml
  label: DeepSwapAI Batch photo API
  slug: deepswapai-com-batch-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-batch-photo-api-openapi.yml
- filename: deepswapai-com-gif-api-openapi.yml
  format: yaml
  label: DeepSwapAI GIF API
  slug: deepswapai-com-gif-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-gif-api-openapi.yml
- filename: deepswapai-com-group-photo-api-openapi.yml
  format: yaml
  label: DeepSwapAI Group photo API
  slug: deepswapai-com-group-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-group-photo-api-openapi.yml
- filename: deepswapai-com-photo-api-openapi.yml
  format: yaml
  label: DeepSwapAI Photo API
  slug: deepswapai-com-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-photo-api-openapi.yml
- filename: deepswapai-com-video-api-openapi.yml
  format: yaml
  label: DeepSwapAI Video API
  slug: deepswapai-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-video-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: DeepSwapAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeepSwapAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DeepSwapAI
provider_slug: deepswapai-com
scheme_count: 1
schemes:
- bearerFormat: DeepSwapAI API key
  description: 'Send the key once in Authorization: Bearer YOUR_API_KEY. Creating and using keys requires a verified email and at least one PAID or COMPLETED credit order. Each account can hold at most three keys. Keys are shown once when created and stored by DeepSwapAI only as SHA-256 hashes.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/deepswapai-com-openapi.json
  type: http
slug: deepswapai-com-authentication
source_filename: deepswapai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/deepswapai-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: DeepSwapAI API key\n  description: 'Send the key once in Authorization: Bearer YOUR_API_KEY. Creating and using\n    keys requires a verified email and at least one PAID or COMPLETED credit order. Each account\n    can hold at most three keys. Keys are shown once when created and stored by DeepSwapAI only\n    as SHA-256 hashes.'\n  sources:\n  - openapi/deepswapai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/deepswapai-com/authentication/deepswapai-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Face Swap
- Image Processing
- Synthetic Media
- Deep Learning
---

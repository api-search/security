---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tenstorrent-chat-completions-api-openapi.yml
  format: yaml
  label: Tenstorrent Chat Completions API
  slug: tenstorrent-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-chat-completions-api-openapi.yml
- filename: tenstorrent-embeddings-api-openapi.yml
  format: yaml
  label: Tenstorrent Embeddings API
  slug: tenstorrent-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-embeddings-api-openapi.yml
- filename: tenstorrent-health-api-openapi.yml
  format: yaml
  label: Tenstorrent Health API
  slug: tenstorrent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-health-api-openapi.yml
- filename: tenstorrent-images-api-openapi.yml
  format: yaml
  label: Tenstorrent Images API
  slug: tenstorrent-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-images-api-openapi.yml
- filename: tenstorrent-monitoring-api-openapi.yml
  format: yaml
  label: Tenstorrent Monitoring API
  slug: tenstorrent-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-monitoring-api-openapi.yml
- filename: tenstorrent-text-to-speech-processing-api-openapi.yml
  format: yaml
  label: Tenstorrent Text to speech processing API
  slug: tenstorrent-text-to-speech-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-text-to-speech-processing-api-openapi.yml
- filename: tenstorrent-video-api-openapi.yml
  format: yaml
  label: Tenstorrent Video API
  slug: tenstorrent-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-video-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tenstorrent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tenstorrent secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tenstorrent
provider_slug: tenstorrent
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: Bearer token authentication using OPENAI_API_KEY environment variable. If not set, defaults to 'your-secret-key'.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/tenstorrent-tt-media-server-openapi.yml
  type: http
slug: tenstorrent-authentication
source_filename: tenstorrent-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: searched\nsource:\n- openapi/tenstorrent-tt-media-server-openapi.yml\n- https://docs.tenstorrent.com/getting-started/serve-models.html\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: Bearer token authentication using OPENAI_API_KEY environment variable. If not set, defaults\n    to 'your-secret-key'.\n  sources:\n  - openapi/tenstorrent-tt-media-server-openapi.yml\ndocs: https://docs.tenstorrent.com/getting-started/serve-models.html\ndocs_note: Servers started with the tt CLI speak the OpenAI API on port 20000; the docs say to point the\n  client at http://localhost:20000/v1 with any value for the API key. The OpenAPI's BearerAuth checks\n  the OPENAI_API_KEY set on the server (default 'your-secret-key'). `tt model login` is a Hugging Face\n  login for model weights, not API auth. Tenstorrent Cloud Console sign-in (GitHub or Google) is not documented\n  as an\
  \ API credential.\n"
source_yaml_url: https://artifacts.apis.io/tenstorrent/authentication/tenstorrent-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Hardware
- RISC-V
- Accelerator
- Open Source
- Compilers
- MLIR
- PyTorch
- JAX
- SDK
- Data Center
- Analog
- Signal Processing
- Data Converters
- ASIC
---

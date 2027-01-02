---
anonymous_access: false
api_key_in: []
api_specs:
- filename: foreverlearning-ai-api-key-runtime-api-openapi.yml
  format: yaml
  label: ForeverLearning AI API-key runtime API
  slug: foreverlearning-ai-api-key-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-api-key-runtime-api-openapi.yml
- filename: foreverlearning-ai-attention-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Attention API
  slug: foreverlearning-ai-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-attention-api-openapi.yml
- filename: foreverlearning-ai-chat-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Chat API
  slug: foreverlearning-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-chat-api-openapi.yml
- filename: foreverlearning-ai-console-runtime-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Console runtime API
  slug: foreverlearning-ai-console-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-console-runtime-api-openapi.yml
- filename: foreverlearning-ai-conversation-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Conversation API
  slug: foreverlearning-ai-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-conversation-api-openapi.yml
- filename: foreverlearning-ai-memory-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Memory API
  slug: foreverlearning-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-memory-api-openapi.yml
- filename: foreverlearning-ai-quest-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Quest API
  slug: foreverlearning-ai-quest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-quest-api-openapi.yml
- filename: foreverlearning-ai-safety-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Safety API
  slug: foreverlearning-ai-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-safety-api-openapi.yml
- filename: foreverlearning-ai-sessions-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Sessions API
  slug: foreverlearning-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-sessions-api-openapi.yml
- filename: foreverlearning-ai-data-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Data API
  slug: foreverlearning-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-data-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ForeverLearning AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ForeverLearning AI secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ForeverLearning AI
provider_slug: foreverlearning-ai
scheme_count: 2
schemes:
- description: Scoped server-side developer key. Never put it in a browser bundle.
  name: DeveloperKey
  scheme: bearer
  sources:
  - openapi/foreverlearning-ai-conversations-openapi.yml
  - openapi/foreverlearning-ai-developer-runtime-openapi.yml
  - openapi/foreverlearning-ai-learn-openapi.yml
  - openapi/foreverlearning-ai-memory-openapi.yml
  - openapi/foreverlearning-ai-safety-openapi.yml
  type: http
- bearerFormat: JWT
  description: Clerk session for console routes (/v1/developer/orgs/...); second factor required for all requests, POST requires second-factor age <=10 minutes.
  name: ClerkSession
  scheme: bearer
  source: openapi/foreverlearning-ai-developer-runtime-openapi.yml
  type: http
slug: foreverlearning-ai-authentication
source_filename: foreverlearning-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/foreverlearning-ai-conversations-openapi.yml, openapi/foreverlearning-ai-developer-runtime-openapi.yml, openapi/foreverlearning-ai-learn-openapi.yml, openapi/foreverlearning-ai-memory-openapi.yml, openapi/foreverlearning-ai-safety-openapi.yml\n- https://developers.foreverlearning.ai/security/\n- https://developers.foreverlearning.ai/docs/learn.md\nsummary:\n  types:\n  - http\nschemes:\n- name: DeveloperKey\n  type: http\n  scheme: bearer\n  description: Scoped server-side developer key. Never put it in a browser bundle.\n  sources:\n  - openapi/foreverlearning-ai-conversations-openapi.yml\n  - openapi/foreverlearning-ai-developer-runtime-openapi.yml\n  - openapi/foreverlearning-ai-learn-openapi.yml\n  - openapi/foreverlearning-ai-memory-openapi.yml\n  - openapi/foreverlearning-ai-safety-openapi.yml\n- name: ClerkSession\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Clerk session for console\
  \ routes (/v1/developer/orgs/...); second factor required for all requests, POST requires second-factor age <=10 minutes.\n  source: openapi/foreverlearning-ai-developer-runtime-openapi.yml\ndocs: https://developers.foreverlearning.ai/security/\nkey_scopes:\n- chat\n- sessions:read\n- data:export\n- data:erase\nkey_prefixes:\n  staging: fl_stag_\nnotes:\n- Scoped server-side developer keys created in My APIs in the console; never put them in a browser or mobile bundle.\n- Console access requires a verified second factor; sensitive changes require recent verification.\n- Emergency revoke stops keys.\n"
source_yaml_url: https://artifacts.apis.io/foreverlearning-ai/authentication/foreverlearning-ai-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Education
- Tutoring
- Conversational AI
- AI Safety
- Memory
- MCP
- Learning
---

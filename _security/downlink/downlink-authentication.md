---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Downlink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Downlink secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Downlink
provider_slug: downlink
scheme_count: 1
schemes:
- description: 'The homepage quickstart sends the Downlink API key as "Authorization: Bearer __YOUR_DOWNLINK_API_KEY__" against https://app.downlink.dev/api/v1, or passes it as api_key / apiKey to an existing OpenAI client.'
  evidence: https://downlink.dev/
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  type: http
slug: downlink-authentication
source_filename: downlink-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://downlink.dev/\ndocs: https://downlink.dev/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'The homepage quickstart sends the Downlink API key as \"Authorization: Bearer __YOUR_DOWNLINK_API_KEY__\"\n    against https://app.downlink.dev/api/v1, or passes it as api_key / apiKey to an existing OpenAI client.'\n  evidence: https://downlink.dev/\nnote: No OpenAPI or dedicated auth documentation is published; the footer \"API Docs\" label carries no link. Keys are\n  issued after requesting access (homepage \"REQUEST ACCESS\"). No OAuth or scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/downlink/authentication/downlink-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- LLM
- Large Language Models
- Inference
- Fine-Tuning
- Latency
- OpenAI Compatible
- Y Combinator
---

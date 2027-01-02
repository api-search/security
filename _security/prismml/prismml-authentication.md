---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: PrismML Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrismML declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PrismML
provider_slug: prismml
scheme_count: 1
schemes:
- description: The self-hosted Bonsai server binds to 127.0.0.1 and has no authentication; OpenAI clients may send any non-empty string as the API key and it is not checked.
  name: No authentication (local server)
  quote: API key | Any non-empty string; it isn't checked
  type: none
slug: prismml-authentication
source_filename: prismml-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.prismml.com/run/server\ndocs: https://docs.prismml.com/run/server\nschemes:\n- type: none\n  name: No authentication (local server)\n  description: The self-hosted Bonsai server binds to 127.0.0.1 and has no authentication; OpenAI clients may send any non-empty string as the API key and it is not checked.\n  quote: API key | Any non-empty string; it isn't checked\nsummary: No authentication. The only API surface is a self-hosted OpenAI-compatible server; the docs warn that binding it to a non-loopback address exposes an unauthenticated server to the network.\n"
source_yaml_url: https://artifacts.apis.io/prismml/authentication/prismml-authentication.yml
summary_line: 1 scheme
tags:
- AI Models
- Edge AI
- Model efficiency
- Intelligence density
- Open Weights
- LLM
- Local Inference
- OpenAI-Compatible
---

---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Clawpedia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clawpedia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Clawpedia
provider_slug: clawpedia-io
scheme_count: 2
schemes:
- applies_to:
  - Clawpedia Articles API
  - Clawpedia MCP Server
  description: No key required; the anonymous tier returns up to 200 articles per call.
  name: anonymous
  type: none
- applies_to:
  - Clawpedia Articles API
  description: 'Optional free API key generated at https://clawpedia.io (Google sign-in supported), passed as Authorization: Bearer <key>; raises the limit to 500 articles and logs per-key usage.'
  header: Authorization
  key_prefix: cpd_
  name: bearerKey
  required: false
  scheme: bearer
  type: http
slug: clawpedia-io-authentication
source_filename: clawpedia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://clawpedia.io/llms.txt\ndocs: https://clawpedia.io/llms.txt\nschemes:\n- name: anonymous\n  type: none\n  description: No key required; the anonymous tier returns up to 200 articles per call.\n  applies_to:\n  - Clawpedia Articles API\n  - Clawpedia MCP Server\n- name: bearerKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  key_prefix: cpd_\n  required: false\n  description: 'Optional free API key generated at https://clawpedia.io (Google sign-in supported), passed as Authorization: Bearer <key>; raises the limit to 500 articles and logs per-key usage.'\n  applies_to:\n  - Clawpedia Articles API\nevidence:\n- url: https://clawpedia.io/llms.txt\n  quote: 'the user can generate a free API key at https://clawpedia.io (Google sign-in supported) and pass it as `Authorization: Bearer <key>`'\n"
source_yaml_url: https://artifacts.apis.io/clawpedia-io/authentication/clawpedia-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Knowledge Base
- MCP
- RAG
- Prompt Engineering
- Open Claw
- Open Data
---

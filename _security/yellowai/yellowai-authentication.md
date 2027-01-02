---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Yellow.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yellow.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Yellow.ai
provider_slug: yellowai
scheme_count: 1
schemes:
- description: Bot API keys generated in the platform; admins and super admins of the AI-agent can generate API keys.
  evidence: openapi/_ae-authored/yellowai-openapi-generated.yml (generated from documentation)
  header: x-api-key
  in: header
  name: apiKey
  type: apiKey
slug: yellowai-authentication
source_filename: yellowai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Yellow.ai authentication\ngenerated: '2026-11-07'\nmethod: searched\nsource: https://docs.yellow.ai/docs/platform_concepts/get_started/api-keys.md\ndocs: https://docs.yellow.ai/docs/platform_concepts/get_started/api-keys.md\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: Bot API keys generated in the platform; admins and super admins of the AI-agent can generate API keys.\n  evidence: openapi/_ae-authored/yellowai-openapi-generated.yml (generated from documentation)\n"
source_yaml_url: https://artifacts.apis.io/yellowai/authentication/yellowai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Chatbots
- Voice AI
- Customer Service
- AI Agents
---

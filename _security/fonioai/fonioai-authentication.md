---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fonioai-openapi-generated.yml
  format: yaml
  label: Fonio.ai API
  slug: fonioai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fonioai/openapi/_ae-authored/fonioai-openapi-generated.yml
auth_types: []
description: Authentication uses an API key sent as a Bearer token in the Authorization header or as a dedicated field in the request body.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fonio.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fonio.ai declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fonio.ai
provider_slug: fonioai
scheme_count: 2
schemes:
- evidence: 'To authenticate via the header, use this format: Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  location: header
  name: API Key
  type: apiKey
- evidence: 'For the Outbound API, for example, the key can be in the body: { "apiKey" : "YOUR_API_KEY" , ... }'
  location: body
  name: API Key
  type: apiKey
slug: fonioai-authentication
source_filename: fonioai-authentication.yml
source_heading: Authentication Profile
source_url: https://fonio.info/en/get-started/troubleshooting/api-keys
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://fonio.info/en/get-started/troubleshooting/api-keys\nsources:\n- https://fonio.info/en/get-started/troubleshooting/api-keys\n- https://fonio.info/de/get-started/troubleshooting/api-keys\n- https://fonio.info/es/get-started/troubleshooting/api-keys\n- https://fonio.info/fr/get-started/troubleshooting/api-keys\ndescription: Authentication uses an API key sent as a Bearer token in the Authorization header or as a dedicated field in the request body.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'To authenticate via the header, use this format: Authorization: Bearer YOUR_API_KEY'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: API Key\n  evidence: 'For the Outbound API, for example, the key can be in the body: { \"apiKey\" : \"YOUR_API_KEY\" , ... }'\n  location: body\ndocs: https://fonio.info/en/get-started/troubleshooting/api-keys\n"
source_yaml_url: https://artifacts.apis.io/fonioai/authentication/fonioai-authentication.yml
summary_line: 2 schemes
tags:
- AI Phone Assistant
- AI WhatsApp Bot
- AI Chatbot
- Customer Service
- Appointment Scheduling
- AI Email Assistant
---

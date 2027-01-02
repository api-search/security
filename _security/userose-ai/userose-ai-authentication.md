---
anonymous_access: true
api_key_in: []
api_specs:
- filename: userose-ai-ask-api-openapi.yml
  format: yaml
  label: Rose Ask API
  slug: userose-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userose-ai/openapi/userose-ai-ask-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rose Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rose declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rose
provider_slug: userose-ai
scheme_count: 2
schemes:
- applies_to:
  - Ask Rose API
  - Rose Website Agent MCP Server
  - A2A
  - NLWeb
  description: 'No key, no sign-up: only companies that turned the endpoint on answer; other domains return 404. The OpenAPI declares no securitySchemes.'
  name: none
  type: none
- applies_to:
  - Rose Webhooks
  description: Optional secret key; Rose adds a hex-encoded HMAC-SHA256 of the raw request body, keyed with your secret.
  header: X-Webhook-Signature
  name: webhook-signature
  type: hmac
slug: userose-ai-authentication
source_filename: userose-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://ask.userose.ai/\n- https://ask.userose.ai/openapi.json\n- https://app.userose.ai/documentation/integrations/identified-accounts-webhook\ndocs: https://ask.userose.ai/\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - Ask Rose API\n  - Rose Website Agent MCP Server\n  - A2A\n  - NLWeb\n  description: 'No key, no sign-up: only companies that turned the endpoint on answer; other domains return 404. The OpenAPI\n    declares no securitySchemes.'\n- name: webhook-signature\n  type: hmac\n  applies_to:\n  - Rose Webhooks\n  header: X-Webhook-Signature\n  description: Optional secret key; Rose adds a hex-encoded HMAC-SHA256 of the raw request body, keyed with your secret.\nsummary:\n  public_surface: anonymous\n  customer_mcp_connector: Sign in with your Rose account (Claude/ChatGPT connector); URL not published in public docs.\n"
source_yaml_url: https://artifacts.apis.io/userose-ai/authentication/userose-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Marketing
- Sales
- Lead Qualification
- Conversational AI
- MCP
- B2B
---

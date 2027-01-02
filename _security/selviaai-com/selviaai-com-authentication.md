---
anonymous_access: false
api_key_in: []
api_specs:
- filename: selviaai-com-v1-openapi.json
  format: json
  label: Selvia AI API V1 API
  slug: selvia-ai-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selviaai-com/openapi/_original/selviaai-com-v1-openapi.json
auth_types: []
description: 'Authentication: send Authorization: Bearer sk_live_... from your server, never from a web page.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Selvia AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Selvia AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Selvia AI
provider_slug: selviaai-com
scheme_count: 1
schemes:
- evidence: 'Authentication: send Authorization: Bearer sk_live_... from your server, never from a web page.'
  header: Authorization
  how_to_obtain: Create keys in the console (console.selviaai.com, API keys).
  location: header
  name: Bearer
  type: http-bearer
slug: selviaai-com-authentication
source_filename: selviaai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://selviaai.com/docs/api/authentication
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://selviaai.com/docs/api/authentication\nsources:\n- https://selviaai.com/docs/api/authentication\n- https://talk.selviaai.com/v1/docs#/tools%20and%20hooks/get_v1_agent__agent_id__actions_signing_secret\n- https://talk.selviaai.com/v1/docs#/tools%20and%20hooks/post_v1_agent__agent_id__actions_signing_secret\n- https://talk.selviaai.com/v1/docs#/notifications/get_v1_notifications_destinations_telegram_connect__token_\ndescription: 'Authentication: send Authorization: Bearer sk_live_... from your server, never from a web page.'\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authentication: send Authorization: Bearer sk_live_... from your server, never from a web page.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the console (console.selviaai.com, API keys).\ndocs: https://selviaai.com/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/selviaai-com/authentication/selviaai-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Avatar
- Customer Service
- Sales
- Digital Human
- Real-time Conversation
- Multi-language
---

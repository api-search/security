---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Golpo AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Golpo AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Golpo AI
provider_slug: golpo
scheme_count: 1
schemes:
- description: 'Auth header "x-api-key: YOUR_API_KEY". API key issued per workspace from the dashboard; HTTPS requests only. v1 changelog: "x-api-key header authentication for all endpoints".'
  in: header
  name: x-api-key
  type: apiKey
slug: golpo-authentication
source_filename: golpo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://video.golpoai.com/api-docs/endpoints/v2\ndocs: https://video.golpoai.com/api-docs/endpoints/v2\nschemes:\n- type: apiKey\n  in: header\n  name: x-api-key\n  description: 'Auth header \"x-api-key: YOUR_API_KEY\". API key issued per workspace from the dashboard; HTTPS requests only. v1 changelog: \"x-api-key header authentication for all endpoints\".'\nnotes:\n- Avatar endpoints reject portal session tokens with 403; an API key is required.\n- API keys require a valid API plan (API Only Tier, or enterprise / business plan with the API add-on).\n- The hosted MCP connector (https://mcp.golpoai.com/mcp) signs in through the AI client's connector flow; the guide https://video.golpoai.com/guide/golpo-ai-how-to-get-api-access covers obtaining API access.\n"
source_yaml_url: https://artifacts.apis.io/golpo/authentication/golpo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Video Generation
- Whiteboard Animation
- Explainer Videos
- Generative AI
- Education
---

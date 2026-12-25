---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jsonlink-io-openapi-generated.yml
  format: yaml
  label: JsonLink API
  slug: jsonlink-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonlink-io/openapi/_ae-authored/jsonlink-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: JsonLink Authentication
name_suffix: Authentication
oauth_flows: []
overview: JsonLink declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: JsonLink
provider_slug: jsonlink-io
scheme_count: 1
schemes:
- alternate_locations:
  - JSON body field api_key (POST /api/markdown only)
  description: Pass the key as the api_key query parameter. For the POST endpoint (Markdown) send it in the JSON body, or as a query parameter.
  guidance:
  - Call the API from your server or a serverless function, not from browser code.
  - Store the key in an environment variable, not in your repository.
  in: query
  name: api_key
  obtain: Sign up for a free account (Google sign-in); the key is shown in the dashboard.
  parameter: api_key
  rotation: If a key leaks, regenerate it from the dashboard. The old key stops working immediately.
  type: apiKey
slug: jsonlink-io-authentication
source_filename: jsonlink-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: JsonLink authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://jsonlink.io/docs/authentication\ndocs: https://jsonlink.io/docs/authentication\nschemes:\n- name: api_key\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: 'Pass the key as the api_key query parameter. For the POST endpoint (Markdown) send it in the JSON body, or as a query parameter.'\n  alternate_locations:\n  - JSON body field api_key (POST /api/markdown only)\n  obtain: Sign up for a free account (Google sign-in); the key is shown in the dashboard.\n  rotation: 'If a key leaks, regenerate it from the dashboard. The old key stops working immediately.'\n  guidance:\n  - Call the API from your server or a serverless function, not from browser code.\n  - Store the key in an environment variable, not in your repository.\noauth: false\nerrors:\n- {status: 401, error: Missing API Key., meaning: No api_key was sent.}\n- {status: 401, error: Invalid API Key, meaning: \"The\
  \ key doesn't exist or was regenerated.\"}\n- {status: 401, error: Please verify your account, meaning: Confirm your email address first.}\n- {status: 401, error: \"Your subscription is not active…\", meaning: Renew or change your plan in the dashboard.}\nmcp:\n  env_var: JSONLINK_API_KEY\n  source: https://jsonlink.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/jsonlink-io/authentication/jsonlink-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Web Scraping
- Metadata
- Link Previews
- Markdown
- Screenshots
- AI Agents
- MCP
---

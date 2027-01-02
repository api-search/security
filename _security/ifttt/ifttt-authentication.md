---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ifttt-trigger-api-openapi.yml
  format: yaml
  label: IFTTT Trigger API
  slug: ifttt-trigger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ifttt/openapi/ifttt-trigger-api-openapi.yml
auth_types: []
description: Authentication for IFTTT Connect API uses an API key passed in a custom header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: IFTTT Authentication
name_suffix: Authentication
oauth_flows: []
overview: IFTTT declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: IFTTT
provider_slug: ifttt
scheme_count: 1
schemes:
- evidence: Take note of the connection ID, your user ID, and your IFTTT service key to use in the following requests.
  header: IFTTT-Service-Key
  location: header
  name: IFTTT-Service-Key
  type: apiKey
slug: ifttt-authentication
source_filename: ifttt-authentication.yml
source_heading: Authentication Profile
source_url: https://ifttt.ai/docs/getting_started_connect.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ifttt.ai/docs/getting_started_connect.md\nsources:\n- https://ifttt.ai/docs/getting_started_connect.md\n- https://ifttt.ai/docs/getting_started_connect\ndescription: Authentication for IFTTT Connect API uses an API key passed in a custom header.\nschemes:\n- type: apiKey\n  name: IFTTT-Service-Key\n  evidence: Take note of the connection ID, your user ID, and your IFTTT service key to use in the following requests.\n  location: header\n  header: IFTTT-Service-Key\nnote: The pages reference OAuth 2 providers for services but do not provide token or authorize URLs, flow details, or scopes for client authentication\n  to IFTTT.\ndocs: https://ifttt.ai/docs/getting_started_connect.md\n"
source_yaml_url: https://artifacts.apis.io/ifttt/authentication/ifttt-authentication.yml
summary_line: 1 scheme
tags:
- Automation
- Webhook
- iPaaS
- No-Code
- Smart Home
- IoT
- Workflow Automation
---

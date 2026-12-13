---
anonymous_access: true
api_key_in: []
api_specs:
- filename: autonomous-ai-openapi-generated.yml
  format: yaml
  label: Autonomous Intern 2 HAL API
  slug: intern-2-hal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autonomous-ai/openapi/_ae-authored/autonomous-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Autonomous Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autonomous declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Autonomous
provider_slug: autonomous-ai
scheme_count: 3
schemes:
- applies_to: http://<device-ip>/api/… (os-server, including /api/hardware/… to HAL)
  description: Every settings endpoint is admin-gated. Log in once with the admin password and reuse the session token as a Bearer token. os-server also accepts the device's current llm_api_key as a Bearer token.
  name: os-server admin session token
  scheme: bearer
  type: http
- applies_to: http://127.0.0.1:5001/… (from the device itself)
  description: HAL routes are reached from the device with curl http://127.0.0.1:5001/…; from a laptop the /api/hardware/ path through os-server is admin-gated.
  name: HAL on-device loopback
  source: https://docs.autonomous.ai/intern-2/hal-api/overview
  type: none
- applies_to: Harness CLI / MCP
  description: No account is needed for the harnesses the person starts on this computer; harness login is done by the person in a browser.
  name: Harness account login
  source: https://harness.autonomous.ai/llms.txt
  type: browser-login
slug: autonomous-ai-authentication
source_filename: autonomous-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Autonomous authentication\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://docs.autonomous.ai/intern-2/customize\ndocs: https://docs.autonomous.ai/intern-2/customize\nschemes:\n- name: os-server admin session token\n  type: http\n  scheme: bearer\n  applies_to: http://<device-ip>/api/… (os-server, including /api/hardware/… to HAL)\n  description: Every settings endpoint is admin-gated. Log in once with the admin password and reuse the session token as a Bearer token. os-server also accepts the\n    device's current llm_api_key as a Bearer token.\n- name: HAL on-device loopback\n  type: none\n  applies_to: http://127.0.0.1:5001/… (from the device itself)\n  description: HAL routes are reached from the device with curl http://127.0.0.1:5001/…; from a laptop the /api/hardware/ path through os-server is admin-gated.\n  source: https://docs.autonomous.ai/intern-2/hal-api/overview\n- name: Harness account login\n  type: browser-login\n  applies_to: Harness CLI /\
  \ MCP\n  description: No account is needed for the harnesses the person starts on this computer; harness login is done by the person in a browser.\n  source: https://harness.autonomous.ai/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/autonomous-ai/authentication/autonomous-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Hardware
- AI Devices
- Agents
- MCP
- IoT
- Open Source Hardware
---

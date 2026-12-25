---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Maestro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Maestro declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Maestro
provider_slug: maestro-dev
scheme_count: 3
schemes:
- carriers:
  - --api-key=<key>
  - MAESTRO_CLOUD_API_KEY
  description: The API key used when communicating with Maestro Cloud. It is required for cloud operations. The CLI, GitHub Action and MCP Cloud tools use it. The docs publish no HTTP header name and no public HTTP API.
  in: cli-flag / environment
  name: Maestro Cloud API key
  type: apiKey
- description: '`maestro login` signs in to Maestro Cloud through the browser. Since 2.14.0 it listens for the callback on loopback only and no longer prints the token.'
  name: Interactive login
  type: browser-login
- description: After you add a webhook URL, Maestro generates a Webhook Token. Use this token in your webhook endpoint as a Bearer token to authenticate requests from Maestro.
  direction: outbound
  docs: https://docs.maestro.dev/maestro-cloud/notifications/configure-webhooks.md
  name: Webhook token (outbound)
  scheme: bearer
  type: http
slug: maestro-dev-authentication
source_filename: maestro-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Maestro authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.maestro.dev/maestro-cli/environment-variables.md\ndocs: https://docs.maestro.dev/maestro-cloud/run-tests-on-maestro-cloud.md\nschemes:\n- name: Maestro Cloud API key\n  type: apiKey\n  in: cli-flag / environment\n  carriers: ['--api-key=<key>', MAESTRO_CLOUD_API_KEY]\n  description: The API key used when communicating with Maestro Cloud. It is required for cloud operations. The CLI, GitHub Action and MCP Cloud tools use it. The docs publish no HTTP header name and no public HTTP API.\n- name: Interactive login\n  type: browser-login\n  description: '`maestro login` signs in to Maestro Cloud through the browser. Since 2.14.0 it listens for the callback on loopback only and no longer prints the token.'\n- name: Webhook token (outbound)\n  type: http\n  scheme: bearer\n  direction: outbound\n  description: After you add a webhook URL, Maestro generates a Webhook Token. Use this token\
  \ in your webhook endpoint as a Bearer token to authenticate requests from Maestro.\n  docs: https://docs.maestro.dev/maestro-cloud/notifications/configure-webhooks.md\n"
source_yaml_url: https://artifacts.apis.io/maestro-dev/authentication/maestro-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Testing
- UI Testing
- Mobile
- iOS
- Android
- Test Automation
- Developer Tools
- Open Source
- CLI
---

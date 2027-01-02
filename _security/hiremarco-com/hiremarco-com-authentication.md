---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hiremarco-com-openapi-generated.yml
  format: yaml
  label: HireMarco Public API
  slug: hiremarco-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiremarco-com/openapi/_ae-authored/hiremarco-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HireMarco Authentication
name_suffix: Authentication
oauth_flows: []
overview: HireMarco declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: HireMarco
provider_slug: hiremarco-com
scheme_count: 2
schemes:
- description: Workspace API key.
  in: header
  name: X-API-Key
  type: apiKey
- description: 'The same API key sent as Authorization: Bearer.'
  scheme: bearer
  type: http
slug: hiremarco-com-authentication
source_filename: hiremarco-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: HireMarco authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://hiremarco.com/developers\ndocs: https://hiremarco.com/developers#quickstart\nschemes:\n- type: apiKey\n  in: header\n  name: X-API-Key\n  description: Workspace API key.\n- type: http\n  scheme: bearer\n  description: 'The same API key sent as Authorization: Bearer.'\nkey_management:\n  url: https://hiremarco.com/app/api-keys\n  who: A workspace owner or admin creates a key.\n  shown_once: true\n  scope: A key works across the whole workspace it was created in.\n  guidance: Keep the key on your server. Anyone who has it can act on your workspace, so never put it in a browser or a mobile app.\noauth: false\napplies_to:\n- REST API\n- MCP server\n- TypeScript and Python clients\n"
source_yaml_url: https://artifacts.apis.io/hiremarco-com/authentication/hiremarco-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sales
- Lead Generation
- Email Outreach
- AI Agents
- MCP
- Sales Automation
- CRM Integration
---

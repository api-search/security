---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openinbox-io-openapi-generated.yml
  format: yaml
  label: OpenInbox API
  slug: openinbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinbox-io/openapi/_ae-authored/openinbox-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenInbox Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenInbox declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpenInbox
provider_slug: openinbox-io
scheme_count: 1
schemes:
- description: All API requests require authentication via the X-API-Key header. Keys are generated in Settings on a Pro, Business, Premium or 7-Day Pass plan; Premium accounts can create up to 5 labeled, individually revocable keys.
  in: header
  key_prefix: tmp_
  name: apiKey
  parameter: X-API-Key
  type: apiKey
slug: openinbox-io-authentication
source_filename: openinbox-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://openinbox.io/api-docs\ndocs: https://openinbox.io/api-docs\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  key_prefix: tmp_\n  description: All API requests require authentication via the X-API-Key header. Keys are generated in Settings on a Pro, Business, Premium or 7-Day Pass plan; Premium accounts can create up to 5 labeled, individually revocable keys.\nnote: Webhook routing rules are a dashboard feature authenticated with the dashboard session, not the X-API-Key public API.\n"
source_yaml_url: https://artifacts.apis.io/openinbox-io/authentication/openinbox-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Temporary Email
- Disposable Email
- Email Testing
- QA Automation
- AI Agents
- MCP
- Webhook
- Privacy
---

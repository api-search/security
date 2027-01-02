---
anonymous_access: false
api_key_in: []
api_specs:
- filename: amaryx-com-openapi-generated.yml
  format: yaml
  label: paperpipe API
  slug: paperpipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amaryx-com/openapi/_ae-authored/amaryx-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Amaryx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Amaryx declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Amaryx
provider_slug: amaryx-com
scheme_count: 1
schemes:
- format: Bearer pp_YOUR_KEY
  header: Authorization
  in: header
  key_prefix: pp_
  name: bearerAuth
  notes: Keys start with pp_. Create and delete them on the dashboard, up to 10 per account. A key is shown once and only a hash is kept. Keys can only be created once your email address is confirmed. The same key authenticates the MCP server.
  scheme: bearer
  type: http
slug: amaryx-com-authentication
source_filename: amaryx-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://paperpipe.amaryx.com/docs.html#auth\ndocs: https://paperpipe.amaryx.com/docs.html#auth\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer pp_YOUR_KEY\n  key_prefix: pp_\n  notes: Keys start with pp_. Create and delete them on the dashboard, up to 10 per account. A key is shown once and only a hash is kept. Keys can only be created once your email address is confirmed. The same key authenticates the MCP server.\nother_products:\n- product: Tack MCP\n  scheme: bearer\n  prefix: tack_\n  source: https://tack.amaryx.com/llms.txt\n- product: Subtrail MCP\n  scheme: none\n  source: https://subtrail.amaryx.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/amaryx-com/authentication/amaryx-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- PDF
- Document Conversion
- MCP
- GDPR
- Developer Tools
- AI Agents
- Privacy
---

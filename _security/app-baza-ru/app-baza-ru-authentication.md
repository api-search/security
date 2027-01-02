---
anonymous_access: true
api_key_in: []
api_specs:
- filename: app-baza-ru-public-php-api-openapi.yml
  format: yaml
  label: App-Baza Public.php API
  slug: app-baza-ru-public-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/app-baza-ru/openapi/app-baza-ru-public-php-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: App-Baza Authentication
name_suffix: Authentication
oauth_flows: []
overview: App-Baza declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: App-Baza
provider_slug: app-baza-ru
scheme_count: 1
schemes:
- applies_to:
  - https://app-baza.ru/api/v1/public.php
  - https://crm.app-baza.ru/api/v1/public.php
  - https://app-baza.ru/mcp
  - https://crm.app-baza.ru/mcp
  evidence: 'mcp.json "authentication": {"type": "none"}; both OpenAPI documents declare no securitySchemes; tools/list answered without credentials on 2026-12-24'
  name: anonymous
  type: none
slug: app-baza-ru-authentication
source_filename: app-baza-ru-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app-baza.ru/.well-known/mcp.json\nschemes:\n- type: none\n  name: anonymous\n  applies_to:\n  - https://app-baza.ru/api/v1/public.php\n  - https://crm.app-baza.ru/api/v1/public.php\n  - https://app-baza.ru/mcp\n  - https://crm.app-baza.ru/mcp\n  evidence: 'mcp.json \"authentication\": {\"type\": \"none\"}; both OpenAPI documents declare\n    no securitySchemes; tools/list answered without credentials on 2026-12-24'\ndocs: https://app-baza.ru/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/app-baza-ru/authentication/app-baza-ru-authentication.yml
summary_line: 1 scheme
tags:
- Company
- CRM
- Artificial Intelligence
- MCP
- Chatbots
- CAD
- Video
- Russia
- Booking
---

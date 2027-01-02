---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Doply Authentication
name_suffix: Authentication
oauth_flows: []
overview: Doply declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Doply
provider_slug: doply-io
scheme_count: 1
schemes:
- applies_to: https://www.doply.io/mcp
  description: 'Without a key: FAQ, requirements, service info, contact. With ''Authorization: Bearer <Doply MCP key>'' (get it at https://www.doply.io/en/dashboard/mcp): your apps'' test status, activity, installs, crashes, screenshots, survey.'
  format: Bearer <Doply MCP key>
  header: Authorization
  in: header
  name: DoplyMcpKey
  obtain: Issued on login at https://www.doply.io/en/dashboard/mcp
  required: false
  scheme: bearer
  type: http
slug: doply-io-authentication
source_filename: doply-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.doply.io/.well-known/mcp/server-card.json\ndocs: https://www.doply.io/en/dashboard/mcp\nschemes:\n- name: DoplyMcpKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <Doply MCP key>\n  required: false\n  applies_to: https://www.doply.io/mcp\n  obtain: Issued on login at https://www.doply.io/en/dashboard/mcp\n  description: 'Without a key: FAQ, requirements, service info, contact. With ''Authorization: Bearer <Doply MCP\n    key>'' (get it at https://www.doply.io/en/dashboard/mcp): your apps'' test status, activity, installs, crashes,\n    screenshots, survey.'\nanonymous_access: search_faq, get_requirements, get_service_info, get_contact\n"
source_yaml_url: https://artifacts.apis.io/doply-io/authentication/doply-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Android
- Google Play
- App Testing
- Mobile
- MCP
- Developer Tools
---

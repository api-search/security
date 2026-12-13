---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ADM Authentication
name_suffix: Authentication
oauth_flows: []
overview: ADM declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ADM
provider_slug: adm-cc
scheme_count: 1
schemes:
- applies_to:
  - https://app.adm.cc/mcp
  format: Bearer adm_{key}
  header: Authorization
  in: header
  key_prefix: adm_
  name: ADM API key
  obtain: https://app.adm.cc/apikeys
  scheme: bearer
  type: http
slug: adm-cc-authentication
source_filename: adm-cc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ADM authentication\ngenerated: '2026-12-02'\nmethod: searched\nsource: https://registry.modelcontextprotocol.io/v0/servers?search=cc.adm; probed\n  https://app.adm.cc/mcp (401)\nschemes:\n- name: ADM API key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer adm_{key}\n  key_prefix: adm_\n  obtain: https://app.adm.cc/apikeys\n  applies_to:\n  - https://app.adm.cc/mcp\nevidence:\n- url: https://app.adm.cc/mcp\n  status: 401\n  note: 'WWW-Authenticate: Bearer; error message names the ADM API key'\n"
source_yaml_url: https://artifacts.apis.io/adm-cc/authentication/adm-cc-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Marketing
- Google Ads
- MCP
---

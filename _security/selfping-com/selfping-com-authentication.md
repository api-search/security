---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'SelfPing authenticates API and MCP traffic with a long-lived bearer token: a SelfPing API key.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SelfPing Authentication
name_suffix: Authentication
oauth_flows: []
overview: SelfPing declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SelfPing
provider_slug: selfping-com
scheme_count: 1
schemes:
- evidence: 'SelfPing authenticates API and MCP traffic with a long-lived bearer token: a SelfPing API key.'
  header: Authorization
  how_to_obtain: A person signs in at https://www.selfping.com/login, opens https://www.selfping.com/dashboard and clicks “New API Key”. The key is shown once on that page and can be copied from there at any time.
  location: header
  name: SelfPing API key
  type: http-bearer
slug: selfping-com-authentication
source_filename: selfping-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.selfping.com/auth.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.selfping.com/auth.md\nsources:\n- https://www.selfping.com/auth.md\n- https://www.selfping.com/agents\ndescription: 'SelfPing authenticates API and MCP traffic with a long-lived bearer token: a SelfPing API key.'\nschemes:\n- type: http-bearer\n  name: SelfPing API key\n  evidence: 'SelfPing authenticates API and MCP traffic with a long-lived bearer token: a SelfPing API key.'\n  location: header\n  header: Authorization\n  how_to_obtain: A person signs in at https://www.selfping.com/login, opens https://www.selfping.com/dashboard and clicks “New API Key”. The key\n    is shown once on that page and can be copied from there at any time.\nnote: There is no OAuth authorization server; the token is a static API key provided via the dashboard.\ndocs: https://www.selfping.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/selfping-com/authentication/selfping-com-authentication.yml
summary_line: 1 scheme
tags:
- SMS
- Alerts
---

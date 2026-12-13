---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for ZenSched
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ZenSched Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZenSched declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ZenSched
provider_slug: zensched-com
scheme_count: 1
schemes:
- evidence: 'Put your zsc_ key in as Authorization: Bearer zsc_… .'
  header: Authorization
  how_to_obtain: Call account_create (after zensched_guide) to receive a zsc_ key.
  location: header
  name: zsc_ key
  type: http-bearer
slug: zensched-com-authentication
source_filename: zensched-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.zensched.com/docs/quickstart/
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.zensched.com/docs/quickstart/\nsources:\n- https://www.zensched.com/docs/quickstart/\n- https://www.zensched.com/docs/quickstart/\ndescription: Authentication schemes for ZenSched\nschemes:\n- type: http-bearer\n  name: zsc_ key\n  evidence: 'Put your zsc_ key in as Authorization: Bearer zsc_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Call account_create (after zensched_guide) to receive a zsc_ key.\ndocs: https://www.zensched.com/docs/quickstart/\n"
source_yaml_url: https://artifacts.apis.io/zensched-com/authentication/zensched-com-authentication.yml
summary_line: 1 scheme
tags:
- Scheduling
- Artificial Intelligence
- Workforce
- Field Service Management
- MCP
---

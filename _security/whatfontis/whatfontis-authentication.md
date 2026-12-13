---
anonymous_access: false
api_key_in: []
api_specs:
- filename: whatfontis-openapi-generated.yml
  format: yaml
  label: WhatFontIS API
  slug: whatfontis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfontis/openapi/_ae-authored/whatfontis-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WhatFontIS Authentication
name_suffix: Authentication
oauth_flows: []
overview: WhatFontIS declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WhatFontIS
provider_slug: whatfontis
scheme_count: 1
schemes:
- description: API_KEY (required) - Your API key, sent as a form field in the POST body; shown to logged-in users on the docs page. MCP keys are prefixed wfi_mcp_ and passed to the local server as WFI_API_KEY (https://www.whatfontis.com/mcp.html).
  in: body
  name: API_KEY
  type: apiKey
slug: whatfontis-authentication
source_filename: whatfontis-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://www.whatfontis.com/API-identify-fonts-from-image.html\ndocs: https://www.whatfontis.com/API-identify-fonts-from-image.html\nschemes:\n- name: API_KEY\n  type: apiKey\n  in: body\n  description: \"API_KEY (required) - Your API key, sent as a form field in the POST body; shown to logged-in users on the docs page. MCP keys are prefixed wfi_mcp_ and passed to the local server as WFI_API_KEY (https://www.whatfontis.com/mcp.html).\"\n"
source_yaml_url: https://artifacts.apis.io/whatfontis/authentication/whatfontis-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Font Identification
- Artificial Intelligence
- Design Tools
- Typography
---

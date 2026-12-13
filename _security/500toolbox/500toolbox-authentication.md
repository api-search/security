---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for 500Toolbox API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 500Toolbox Authentication
name_suffix: Authentication
oauth_flows: []
overview: 500Toolbox declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: 500Toolbox
provider_slug: 500toolbox
scheme_count: 2
schemes:
- evidence: 'Send the key as a bearer token on every request: http Copy Authorization: Bearer tb_live_<your_api_key>'
  header: Authorization
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: 'If your client cannot set an Authorization header - some no-code and webhook tools cannot - the same key is accepted in an X-API-Key header instead. http Copy X-API-Key: tb_live_<your_api_key>'
  header: X-API-Key
  location: header
  name: X-API-Key Header
  type: apiKey
slug: 500toolbox-authentication
source_filename: 500toolbox-authentication.yml
source_heading: Authentication Profile
source_url: https://www.500toolbox.com/tools/developer/secret-key-generator
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.500toolbox.com/tools/developer/secret-key-generator\nsources:\n- https://www.500toolbox.com/tools/developer/secret-key-generator\n- https://www.500toolbox.com/api/guides/authentication\n- https://www.500toolbox.com/api?signin=1&next=%2Fapi%2Fdashboard%2Fkeys\n- https://www.500toolbox.com/tools/developer/jwt-decoder\ndescription: Authentication methods for 500Toolbox API\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Send the key as a bearer token on every request: http Copy Authorization: Bearer tb_live_<your_api_key>'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key Header\n  evidence: 'If your client cannot set an Authorization header - some no-code and webhook tools cannot - the same key is accepted in an X-API-Key\n    header instead. http Copy X-API-Key: tb_live_<your_api_key>'\n  location: header\n  header: X-API-Key\n\
  docs: https://www.500toolbox.com/tools/developer/secret-key-generator\n"
source_yaml_url: https://artifacts.apis.io/500toolbox/authentication/500toolbox-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Tools
- Free
- Lahore
---

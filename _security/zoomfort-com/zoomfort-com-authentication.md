---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zoomfort-com-openapi-generated.yml
  format: yaml
  label: Zoomfort API
  slug: zoomfort-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomfort-com/openapi/_ae-authored/zoomfort-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zoomfort Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoomfort declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zoomfort
provider_slug: zoomfort-com
scheme_count: 1
schemes:
- evidence: 'Send the key in the request header Authorization: Bearer $ZOOMFORT_API_KEY.'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API keys; the full key is shown once and has the format zf_live_<id>_<secret>.
  location: header
  name: API Key
  type: http-bearer
slug: zoomfort-com-authentication
source_filename: zoomfort-com-authentication.yml
source_heading: Authentication Profile
source_url: https://zoomfort.com/docs#quick-start
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://zoomfort.com/docs#quick-start\nsources:\n- https://zoomfort.com/docs#quick-start\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send the key in the request header Authorization: Bearer $ZOOMFORT_API_KEY.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API keys; the full key is shown once and has the format zf_live_<id>_<secret>.\ndocs: https://zoomfort.com/docs#quick-start\n"
source_yaml_url: https://artifacts.apis.io/zoomfort-com/authentication/zoomfort-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Artificial Intelligence
- Inbox
- Automation
---

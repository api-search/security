---
anonymous_access: false
api_key_in: []
api_specs:
- filename: payaion-com-aion-api-openapi.yml
  format: yaml
  label: Payaion Aion API
  slug: payaion-com-aion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payaion-com/openapi/payaion-com-aion-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Payaion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Payaion declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Payaion
provider_slug: payaion-com
scheme_count: 1
schemes:
- evidence: 'Every request needs your API key in the X-Aion-Key header: X-Aion-Key: your_api_key_here'
  header: X-Aion-Key
  how_to_obtain: Get your key from the dashboard after connecting your wallet.
  location: header
  name: API Key
  type: apiKey
slug: payaion-com-authentication
source_filename: payaion-com-authentication.yml
source_heading: Authentication Profile
source_url: https://payaion.com/docs/api-overview
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://payaion.com/docs/api-overview\nsources:\n- https://payaion.com/docs/api-overview\n- https://payaion.com/docs/authentication\n- https://payaion.com/docs/quickstart\n- https://payaion.com/docs/mcp-quickstart\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Every request needs your API key in the X-Aion-Key header: X-Aion-Key: your_api_key_here'\n  location: header\n  header: X-Aion-Key\n  how_to_obtain: Get your key from the dashboard after connecting your wallet.\ndocs: https://payaion.com/docs/api-overview\n"
source_yaml_url: https://artifacts.apis.io/payaion-com/authentication/payaion-com-authentication.yml
summary_line: 1 scheme
tags:
- File Sharing
- Privacy
- Encryption
- Marketplace
---

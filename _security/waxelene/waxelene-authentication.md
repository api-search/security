---
anonymous_access: true
api_key_in: []
api_specs:
- filename: waxelene-store-api-openapi.yml
  format: yaml
  label: Waxelene Website (WordPress REST)
  slug: waxelene-com-website-wordpress-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waxelene/openapi/waxelene-store-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Waxelene Authentication
name_suffix: Authentication
oauth_flows: []
overview: Waxelene declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Waxelene
provider_slug: waxelene
scheme_count: 2
schemes:
- description: The store's agent-checkout guide states "No API key needed." Store API calls are anonymous.
  type: none
- description: 'Session token, not a credential. Guide step 2: "Save the Cart-Token response header and send it back as a Cart-Token request header on every later call (no nonce needed then)."'
  in: header
  name: Cart-Token
  type: apiKey
slug: waxelene-authentication
source_filename: waxelene-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://waxelene.com/wp-json/blockonomics-agentic-checkout/v1/agent\nname: Waxelene authentication\nschemes:\n- type: none\n  description: The store's agent-checkout guide states \"No API key needed.\" Store API calls are anonymous.\n- type: apiKey\n  in: header\n  name: Cart-Token\n  description: 'Session token, not a credential. Guide step 2: \"Save the Cart-Token response header and send it back as a Cart-Token request header on every later call (no nonce needed then).\"'\nnotes: The OpenAPI declares no securitySchemes. The WordPress MCP adapter at /wp-json/mcp/mcp-adapter-default-server answers 401 rest_forbidden to anonymous calls (recorded by the contract module) and its auth is not documented.\ndocs: https://developer.woocommerce.com/docs/apis/store-api/\n"
source_yaml_url: https://artifacts.apis.io/waxelene/authentication/waxelene-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Skincare
- Organic
- Consumer Products
- Personal Care
- E-Commerce
- Beauty
---

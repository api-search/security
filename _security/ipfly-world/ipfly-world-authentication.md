---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: ipfly-world-geolocation-api-openapi.yml
  format: yaml
  label: IPFly Geolocation API
  slug: ipfly-world-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipfly-world/openapi/ipfly-world-geolocation-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: IPFly Authentication
name_suffix: Authentication
oauth_flows: []
overview: IPFly secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: IPFly
provider_slug: ipfly-world
scheme_count: 1
schemes:
- description: Your API token, sent as the `token` query parameter (for example `https://ipfly.world/api?token=YOUR_TOKEN&ip=8.8.8.8`). Tokens can be restricted to a set of IPs and domains in the dashboard.
  in: query
  name: tokenAuth
  parameter: token
  sources:
  - openapi/ipfly-world-openapi.json
  type: apiKey
slug: ipfly-world-authentication
source_filename: ipfly-world-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/ipfly-world-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: tokenAuth\n  type: apiKey\n  in: query\n  parameter: token\n  description: Your API token, sent as the `token` query parameter (for example `https://ipfly.world/api?token=YOUR_TOKEN&ip=8.8.8.8`).\n    Tokens can be restricted to a set of IPs and domains in the dashboard.\n  sources:\n  - openapi/ipfly-world-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ipfly-world/authentication/ipfly-world-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- IP Geolocation
- Threat Intelligence
- ASN Data
- Company Lookup
- Developer API
- Fraud Prevention
- Content Localization
---

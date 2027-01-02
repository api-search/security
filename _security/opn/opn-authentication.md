---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opn-openapi-generated.yml
  format: yaml
  label: Opn API
  slug: opn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opn/openapi/_ae-authored/opn-openapi-generated.yml
auth_types: []
description: Authentication schemes for Omise API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Opn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Opn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Opn
provider_slug: opn
scheme_count: 1
schemes:
- evidence: We use HTTP Basic Authentication .
  header: Authorization
  how_to_obtain: Find these keys on your dashboard.
  location: header
  name: Omise API Key
  type: http-basic
slug: opn-authentication
source_filename: opn-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.omise.co/api-authentication
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.omise.co/api-authentication\nsources:\n- https://docs.omise.co/api-authentication\n- https://docs.omise.co/api-authentication\n- https://docs.omise.co/tokens-api\n- https://docs.omise.co/\ndescription: Authentication schemes for Omise API\nschemes:\n- type: http-basic\n  name: Omise API Key\n  evidence: We use HTTP Basic Authentication .\n  location: header\n  header: Authorization\n  how_to_obtain: Find these keys on your dashboard.\ndocs: https://docs.omise.co/api-authentication\n"
source_yaml_url: https://artifacts.apis.io/opn/authentication/opn-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Stocks
- Market Data
- Secondary Market
---

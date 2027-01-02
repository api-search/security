---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zorba-openapi-generated.yml
  format: yaml
  label: Zorba Buyers Marketplace API
  slug: zorba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zorba/openapi/_ae-authored/zorba-openapi-generated.yml
auth_types: []
description: Authentication schemes as published on the page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zorba Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zorba declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zorba
provider_slug: zorba
scheme_count: 1
schemes:
- evidence: The Zorba API uses API keys to authenticate requests.
  header: x-api-key
  how_to_obtain: View and manage your API keys in the Zorba Dashboard.
  key_prefixes:
    live: zk_live_
    test: zk_test_
  location: header
  name: API Key
  restricted_keys: Alternatively, you can use restricted API keys for granular permissions.
  type: apiKey
  value_format: 'Bearer <secret key> (the docs example sends -H "x-api-key: Bearer zk_test_your_api_key")'
slug: zorba-authentication
source_filename: zorba-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getzorba.com/#authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getzorba.com/#authentication\nsources:\n- https://docs.getzorba.com/#authentication\ndescription: Authentication schemes as published on the page.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The Zorba API uses API keys to authenticate requests.\n  location: header\n  header: x-api-key\n  how_to_obtain: View and manage your API keys in the Zorba Dashboard.\n  value_format: 'Bearer <secret key> (the docs example sends -H \"x-api-key: Bearer zk_test_your_api_key\")'\n  key_prefixes:\n    test: zk_test_\n    live: zk_live_\n  restricted_keys: Alternatively, you can use restricted API keys for granular permissions.\ndocs: https://docs.getzorba.com/#authentication\ndashboard: https://buy.getzorba.com/\n"
source_yaml_url: https://artifacts.apis.io/zorba/authentication/zorba-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Real Estate
- Single-Family Rental
- Property Investment
- PropTech
- Deals
- Webhook
---

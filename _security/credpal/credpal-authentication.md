---
anonymous_access: false
api_key_in: []
api_specs:
- filename: credpal-openapi-generated.yml
  format: yaml
  label: CredPal API
  slug: credpal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credpal/openapi/_ae-authored/credpal-openapi-generated.yml
auth_types: []
description: CredPal authentication uses an API key passed in the request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CredPal Authentication
name_suffix: Authentication
oauth_flows: []
overview: CredPal declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CredPal
provider_slug: credpal
scheme_count: 1
schemes:
- evidence: '-H "x-api-key: $CREDPAL_SECRET_KEY "'
  header: x-api-key
  how_to_obtain: Create keys in the merchant dashboard under Developers → Create keys.
  location: header
  name: API Key
  type: apiKey
slug: credpal-authentication
source_filename: credpal-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.credpal.com/quickstart
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.credpal.com/quickstart\nsources:\n- https://docs.credpal.com/quickstart\ndescription: CredPal authentication uses an API key passed in the request header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: '-H \"x-api-key: $CREDPAL_SECRET_KEY \"'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create keys in the merchant dashboard under Developers → Create keys.\ndocs: https://docs.credpal.com/quickstart\n"
source_yaml_url: https://artifacts.apis.io/credpal/authentication/credpal-authentication.yml
summary_line: 1 scheme
tags:
- Buy Now Pay Later
- Credit
- Payments
- Financial Services
- Wealth Platform
- Digital Assets
---

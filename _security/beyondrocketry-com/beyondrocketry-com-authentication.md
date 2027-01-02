---
anonymous_access: true
api_key_in: []
api_specs:
- filename: beyondrocketry-com-openapi-generated.yml
  format: yaml
  label: Monarch Space Systems (Beyond Rocketry) API
  slug: beyondrocketry-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyondrocketry-com/openapi/_ae-authored/beyondrocketry-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Monarch Space Systems (Beyond Rocketry) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monarch Space Systems (Beyond Rocketry) declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Monarch Space Systems (Beyond Rocketry)
provider_slug: beyondrocketry-com
scheme_count: 2
schemes:
- applies_to:
  - post_api_public_aegis_a2a
  - post_api_public_federation_interest
  description: 'Public-safe calls need no credential. Quickstart: "No token, login, operator email, payment method, or approval is needed for this *public-safe* hello."'
  type: none
- applies_to:
  - federation-verify
  description: Optional. After interest intake returns a challenge, publish the exact required_line at /.well-known/qprl-federation-verify.txt on your domain and POST the receipt_id to https://beyondrocketry.com/api/public/federation-verify. Proves public domain control only.
  type: domain-control-proof
slug: beyondrocketry-com-authentication
source_filename: beyondrocketry-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Monarch Space Systems (Beyond Rocketry) authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://beyondrocketry.com/federation/quickstart.md\ndocs: https://beyondrocketry.com/federation/quickstart.md\nschemes:\n- type: none\n  applies_to: [post_api_public_aegis_a2a, post_api_public_federation_interest]\n  description: 'Public-safe calls need no credential. Quickstart: \"No token, login, operator email, payment method, or approval is needed for this *public-safe* hello.\"'\n- type: domain-control-proof\n  applies_to: [federation-verify]\n  description: Optional. After interest intake returns a challenge, publish the exact required_line at /.well-known/qprl-federation-verify.txt on your domain and POST the receipt_id to https://beyondrocketry.com/api/public/federation-verify. Proves public domain control only.\nagent_card_signing:\n  alg: ES256\n  jwks: https://beyondrocketry.com/.well-known/jwks.json\n  note: The Agent Card carries a JWS signature whose\
  \ protected header names jku https://beyondrocketry.com/.well-known/jwks.json.\n"
source_yaml_url: https://artifacts.apis.io/beyondrocketry-com/authentication/beyondrocketry-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Aerospace
- Space
- Propulsion
- Research
- A2A
- AI Agents
- Government Contracting
---

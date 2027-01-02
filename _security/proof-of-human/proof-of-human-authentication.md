---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proof-of-human-sessions-api-openapi.yml
  format: yaml
  label: Proof of Human Sessions API
  slug: proof-of-human-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-sessions-api-openapi.yml
- filename: proof-of-human-tags-api-openapi.yml
  format: yaml
  label: Proof of Human Tags API
  slug: proof-of-human-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-tags-api-openapi.yml
- filename: proof-of-human-users-api-openapi.yml
  format: yaml
  label: Proof of Human Users API
  slug: proof-of-human-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Proof of Human Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proof of Human secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Proof of Human
provider_slug: proof-of-human
scheme_count: 1
schemes:
- description: Use your secret API key as the bearer token
  key_issuance: Generate a secret key on the account page (https://app.poh.org/account); API access requires the Base or Business plan.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/proof-of-human-openapi.yml
  - https://docs.poh.org/accessing-session-data.md
  type: http
slug: proof-of-human-authentication
source_filename: proof-of-human-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.poh.org/accessing-session-data.md\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Use your secret API key as the bearer token\n  sources:\n  - openapi/proof-of-human-openapi.yml\n  - https://docs.poh.org/accessing-session-data.md\n  key_issuance: Generate a secret key on the account page (https://app.poh.org/account); API access requires the Base or Business plan.\ndocs: https://docs.poh.org/accessing-session-data#authentication\nclient_side:\n  type: site-key\n  attribute: data-site-key\n  note: Public site key placed on the tracker script tag (<script src=\"https://cdn.poh.org/v1/poh.js\" data-site-key=\"YOUR_SITE_KEY\">); not an API credential.\n"
source_yaml_url: https://artifacts.apis.io/proof-of-human/authentication/proof-of-human-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Bot Detection
- Fraud Prevention
- Human Verification
- Behavioral Biometrics
- Survey Data Quality
- Security
---

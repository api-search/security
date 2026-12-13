---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wallet-connectors-com-oidc-bridge-api-openapi.yml
  format: yaml
  label: Wallet Connectors OIDC Bridge API
  slug: wallet-connectors-com-oidc-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallet-connectors-com/openapi/wallet-connectors-com-oidc-bridge-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Wallet Connectors Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wallet Connectors secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Wallet Connectors
provider_slug: wallet-connectors-com
scheme_count: 2
schemes:
- name: clientSecretBasic
  scheme: basic
  sources:
  - openapi/bridge-openapi.yaml
  - openapi/wallet-connectors-com-openapi.yml
  type: http
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/bridge-openapi.yaml
  - openapi/wallet-connectors-com-openapi.yml
  type: http
slug: wallet-connectors-com-authentication
source_filename: wallet-connectors-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/bridge-openapi.yaml, openapi/wallet-connectors-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: clientSecretBasic\n  type: http\n  scheme: basic\n  sources:\n  - openapi/bridge-openapi.yaml\n  - openapi/wallet-connectors-com-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/bridge-openapi.yaml\n  - openapi/wallet-connectors-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/wallet-connectors-com/authentication/wallet-connectors-com-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Identity
- Wallets
- Integration
- OpenID
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sideshift-ai-account-api-openapi.yml
  format: yaml
  label: SideShift API Account API
  slug: sideshift-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-account-api-openapi.yml
- filename: sideshift-ai-coins-api-openapi.yml
  format: yaml
  label: SideShift API Coins API
  slug: sideshift-ai-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-coins-api-openapi.yml
- filename: sideshift-ai-create-account-api-openapi.yml
  format: yaml
  label: SideShift API Create Account API
  slug: sideshift-ai-create-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-create-account-api-openapi.yml
- filename: sideshift-ai-orders-api-openapi.yml
  format: yaml
  label: SideShift API Orders API
  slug: sideshift-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-orders-api-openapi.yml
- filename: sideshift-ai-pair-api-openapi.yml
  format: yaml
  label: SideShift API Pair API
  slug: sideshift-ai-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-pair-api-openapi.yml
- filename: sideshift-ai-pairs-api-openapi.yml
  format: yaml
  label: SideShift API Pairs API
  slug: sideshift-ai-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-pairs-api-openapi.yml
- filename: sideshift-ai-permissions-api-openapi.yml
  format: yaml
  label: SideShift API Permissions API
  slug: sideshift-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-permissions-api-openapi.yml
- filename: sideshift-ai-quotes-api-openapi.yml
  format: yaml
  label: SideShift API Quotes API
  slug: sideshift-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-quotes-api-openapi.yml
- filename: sideshift-ai-recent-shifts-api-openapi.yml
  format: yaml
  label: SideShift API Recent Shifts API
  slug: sideshift-ai-recent-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-recent-shifts-api-openapi.yml
- filename: sideshift-ai-shifts-api-openapi.yml
  format: yaml
  label: SideShift API Shifts API
  slug: sideshift-ai-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-shifts-api-openapi.yml
- filename: sideshift-ai-xai-api-openapi.yml
  format: yaml
  label: SideShift API Xai API
  slug: sideshift-ai-xai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-xai-api-openapi.yml
auth_types: []
description: SideShift API uses Ed25519 signed requests or a legacy account secret.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SideShift API Authentication
name_suffix: Authentication
oauth_flows: []
overview: SideShift API declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SideShift API
provider_slug: sideshift-ai
scheme_count: 2
schemes:
- evidence: SideShift.ai authenticates API requests with an **Ed25519 keypair** that you generate yourself.
  header: x-sideshift-key
  how_to_obtain: Generate an Ed25519 keypair offline, register the public key with the account via POST /v2/create-account, and keep the secret key to sign requests.
  location: header
  name: Ed25519 Signed Request
  type: other
- evidence: Older accounts, and accounts created with `POST /v2/create-account` without a `pubKey`, have a 32 character account **secret**. Send it as the `x-sideshift-secret` header.
  header: x-sideshift-secret
  how_to_obtain: The secret is provided when the account is created without a public key or shown on the account page as a 32‑character value.
  location: header
  name: Legacy Account Secret
  type: other
slug: sideshift-ai-authentication
source_filename: sideshift-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sideshift.ai/api-intro/authentication.md
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sideshift.ai/api-intro/authentication.md\nsources:\n- https://docs.sideshift.ai/api-intro/authentication.md\n- https://docs.sideshift.ai/endpoints/v2/accountauthkeys.md\n- https://docs.sideshift.ai/endpoints/v2/addaccountauthkey.md\n- https://docs.sideshift.ai/endpoints/v2/disableaccountauthkey.md\ndescription: SideShift API uses Ed25519 signed requests or a legacy account secret.\nschemes:\n- type: other\n  name: Ed25519 Signed Request\n  evidence: SideShift.ai authenticates API requests with an **Ed25519 keypair** that you generate yourself.\n  location: header\n  header: x-sideshift-key\n  how_to_obtain: Generate an Ed25519 keypair offline, register the public key with the account via POST /v2/create-account, and keep the secret\n    key to sign requests.\n- type: other\n  name: Legacy Account Secret\n  evidence: Older accounts, and accounts created with `POST /v2/create-account`\
  \ without a `pubKey`, have a 32 character account **secret**. Send\n    it as the `x-sideshift-secret` header.\n  location: header\n  header: x-sideshift-secret\n  how_to_obtain: The secret is provided when the account is created without a public key or shown on the account page as a 32‑character value.\nnote: No OAuth2 flows are defined for this API.\ndocs: https://docs.sideshift.ai/api-intro/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/sideshift-ai/authentication/sideshift-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Payments
- Non-custodial
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orderprotectioncom-fulfillments-api-openapi.yml
  format: yaml
  label: Order Protection Fulfillments API
  slug: orderprotectioncom-fulfillments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderprotectioncom/openapi/orderprotectioncom-fulfillments-api-openapi.yml
- filename: orderprotectioncom-order-lookup-api-openapi.yml
  format: yaml
  label: Order Protection Order Lookup API
  slug: orderprotectioncom-order-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderprotectioncom/openapi/orderprotectioncom-order-lookup-api-openapi.yml
- filename: orderprotectioncom-orders-api-openapi.yml
  format: yaml
  label: Order Protection Orders API
  slug: orderprotectioncom-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderprotectioncom/openapi/orderprotectioncom-orders-api-openapi.yml
auth_types: []
description: Authentication methods for Order Protection API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Order Protection Authentication
name_suffix: Authentication
oauth_flows: []
overview: Order Protection declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Order Protection
provider_slug: orderprotectioncom
scheme_count: 2
schemes:
- evidence: All API access is authenticated using OAuth 2.0. Your app receives access tokens that are scoped to the specific permissions each merchant granted during installation.
  flows:
  - authorization_code
  - client_credentials
  - refresh_token
  how_to_obtain: Create an app in the OrderProtection dashboard to receive a client_id (prefixed with `op_app_`) and client_secret (prefixed with `op_secret_`). Use the Authorization Code flow after a merchant installs the app, or use the Client Credentials flow for server‑to‑server access after installation.
  name: OAuth 2.0
  scopes:
  - order:read
  - claim:read
  - store:read
  - analytics:read
  - order:update
  - claim:create
  - claim:update
  - order-note:read
  - order-note:create
  - order-note:update
  - order-note:delete
  - fulfillment:read
  - fulfillment:create
  - fulfillment:update
  type: oauth2
- evidence: 'Send the token as a Bearer token in the `Authorization` header — exactly like an OAuth access token:'
  header: Authorization
  how_to_obtain: Create a Personal Access Token from the OrderProtection dashboard (avatar → Personal Access Tokens). The token is shown once and prefixed with `op_pat_`.
  location: header
  name: Personal Access Token
  type: http-bearer
slug: orderprotectioncom-authentication
source_filename: orderprotectioncom-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.orderprotection.com/developer/authentication.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.orderprotection.com/developer/authentication.md\nsources:\n- https://docs.orderprotection.com/developer/authentication.md\n- https://docs.orderprotection.com/developer/personal-access-tokens.md\n- https://docs.orderprotection.com/introduction.md\n- https://docs.orderprotection.com/education-basecamp/general/onboarding.md\ndescription: Authentication methods for Order Protection API\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: All API access is authenticated using OAuth 2.0. Your app receives access tokens that are scoped to the specific permissions each\n    merchant granted during installation.\n  flows:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  scopes:\n  - order:read\n  - claim:read\n  - store:read\n  - analytics:read\n  - order:update\n  - claim:create\n  - claim:update\n  - order-note:read\n  - order-note:create\n  - order-note:update\n\
  \  - order-note:delete\n  - fulfillment:read\n  - fulfillment:create\n  - fulfillment:update\n  how_to_obtain: Create an app in the OrderProtection dashboard to receive a client_id (prefixed with `op_app_`) and client_secret (prefixed with\n    `op_secret_`). Use the Authorization Code flow after a merchant installs the app, or use the Client Credentials flow for server‑to‑server\n    access after installation.\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'Send the token as a Bearer token in the `Authorization` header — exactly like an OAuth access token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a Personal Access Token from the OrderProtection dashboard (avatar → Personal Access Tokens). The token is shown once\n    and prefixed with `op_pat_`.\ndocs: https://docs.orderprotection.com/developer/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/orderprotectioncom/authentication/orderprotectioncom-authentication.yml
summary_line: 2 schemes
tags:
- Insurance
- Artificial Intelligence
- Claims
- E-Commerce
- Software-as-a-Service
---

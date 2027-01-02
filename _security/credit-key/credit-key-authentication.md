---
anonymous_access: false
api_key_in: []
api_specs:
- filename: credit-key-authentication-api-openapi.yml
  format: yaml
  label: Credit Key Authentication API
  slug: credit-key-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-authentication-api-openapi.yml
- filename: credit-key-companies-api-openapi.yml
  format: yaml
  label: Credit Key Companies API
  slug: credit-key-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-companies-api-openapi.yml
- filename: credit-key-hosted-api-openapi.yml
  format: yaml
  label: Credit Key Hosted API
  slug: credit-key-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-hosted-api-openapi.yml
- filename: credit-key-orders-api-openapi.yml
  format: yaml
  label: Credit Key Orders API
  slug: credit-key-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-orders-api-openapi.yml
- filename: credit-key-webhooks-api-openapi.yml
  format: yaml
  label: Credit Key Webhooks API
  slug: credit-key-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses Bearer access tokens obtained via a client‑credentials style login endpoint and sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Credit Key Authentication
name_suffix: Authentication
oauth_flows: []
overview: Credit Key declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Credit Key
provider_slug: credit-key
scheme_count: 2
schemes:
- evidence: Credit Key’s V2 API uses **access tokens** for authenticating and authorizing requests.
  header: Authorization
  how_to_obtain: POST JSON body with `client_id` and `client_secret` to the `/auth/login` endpoint to receive an `access_token`.
  location: header
  name: Bearer
  token_url: https://docs.creditkey.com/auth/login
  type: http-bearer
- evidence: Returns an access token for authentication and for subsequent requests.
  header: Authorization
  how_to_obtain: Send a POST request to `/auth/login` with JSON fields `client_id` and `client_secret`.
  location: header
  name: client_credentials
  token_url: https://docs.creditkey.com/auth/login
  type: oauth2
slug: credit-key-authentication
source_filename: credit-key-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.creditkey.com/reference/authentication.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.creditkey.com/reference/authentication.md\nsources:\n- https://docs.creditkey.com/reference/authentication.md\n- https://docs.creditkey.com/reference/authcontroller_merchantlogin.md\n- https://docs.creditkey.com/docs/getting-started.md\ndescription: Authentication uses Bearer access tokens obtained via a client‑credentials style login endpoint and sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Credit Key’s V2 API uses **access tokens** for authenticating and authorizing requests.\n  location: header\n  header: Authorization\n  token_url: https://docs.creditkey.com/auth/login\n  how_to_obtain: POST JSON body with `client_id` and `client_secret` to the `/auth/login` endpoint to receive an `access_token`.\n- type: oauth2\n  name: client_credentials\n  evidence: Returns an access token for authentication and for subsequent\
  \ requests.\n  location: header\n  header: Authorization\n  token_url: https://docs.creditkey.com/auth/login\n  how_to_obtain: Send a POST request to `/auth/login` with JSON fields `client_id` and `client_secret`.\ndocs: https://docs.creditkey.com/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/credit-key/authentication/credit-key-authentication.yml
summary_line: 2 schemes
tags:
- B2B Payments
- Financing
- Buy Now Pay Later
- Credit
- Wholesale
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: boya-openapi-generated.yml
  format: yaml
  label: Boya API
  slug: boya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boya/openapi/_ae-authored/boya-openapi-generated.yml
auth_types: []
description: Authentication methods for Boya API (v1 and v2)
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Boya Authentication
name_suffix: Authentication
oauth_flows: []
overview: Boya declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Boya
provider_slug: boya
scheme_count: 2
schemes:
- evidence: Once you have obtained your API key, include it in the header of each API request you make.
  header: x-api-key
  how_to_obtain: Generate via Boya Admin Dashboard under Settings → API KEYS or request via email to apisupport@boyahq.com.
  location: header
  name: API Key
  type: apiKey
- evidence: The v2 API uses **OAuth2 client credentials**. You exchange a `client_id` and `client_secret` for a short-lived **Bearer access token**, then send that token on every request.
  flows:
  - client_credentials
  how_to_obtain: Create an API client in the Boya dashboard (Settings → API Clients) to receive a client_id and client_secret.
  name: OAuth2 Client Credentials
  scopes:
  - accounts:read
  - payments:read
  - payments:write
  - webhooks:manage
  - expenses:read
  - expenses:write
  - categories:read
  - categories:write
  - teams:read
  - teams:write
  - employees:read
  - employees:write
  - tags:read
  - tags:write
  - payments:auto
  - transactions:read
  - cards:write
  - fx:read
  - fx:write
  token_url: https://sandbox.api.boyahq.com/v2/oauth/token (sandbox) or https://api.boyahq.com/v2/oauth/token (production)
  type: oauth2
slug: boya-authentication
source_filename: boya-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.boyahq.com/authentication.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.boyahq.com/authentication.md\nsources:\n- https://developer.boyahq.com/authentication.md\n- https://developer.boyahq.com/v2/authentication.md\ndescription: Authentication methods for Boya API (v1 and v2)\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Once you have obtained your API key, include it in the header of each API request you make.\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate via Boya Admin Dashboard under Settings → API KEYS or request via email to apisupport@boyahq.com.\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: The v2 API uses **OAuth2 client credentials**. You exchange a `client_id` and `client_secret` for a short-lived **Bearer access token**,\n    then send that token on every request.\n  flows:\n  - client_credentials\n  token_url: https://sandbox.api.boyahq.com/v2/oauth/token (sandbox) or https://api.boyahq.com/v2/oauth/token\
  \ (production)\n  scopes:\n  - accounts:read\n  - payments:read\n  - payments:write\n  - webhooks:manage\n  - expenses:read\n  - expenses:write\n  - categories:read\n  - categories:write\n  - teams:read\n  - teams:write\n  - employees:read\n  - employees:write\n  - tags:read\n  - tags:write\n  - payments:auto\n  - transactions:read\n  - cards:write\n  - fx:read\n  - fx:write\n  how_to_obtain: Create an API client in the Boya dashboard (Settings → API Clients) to receive a client_id and client_secret.\ndocs: https://developer.boyahq.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/boya/authentication/boya-authentication.yml
summary_line: 2 schemes
tags:
- Fintech
- Banking
- Payments
- Payroll
- Expense Management
- Working Capital
---

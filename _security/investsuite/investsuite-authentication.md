---
anonymous_access: false
api_key_in: []
api_specs:
- filename: investsuite-openapi-generated.yml
  format: yaml
  label: Investsuite API
  slug: investsuite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investsuite/openapi/_ae-authored/investsuite-openapi-generated.yml
auth_types: []
description: InvestSuite authentication methods as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Investsuite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Investsuite declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Investsuite
provider_slug: investsuite
scheme_count: 2
schemes:
- evidence: Add the  access_token to the HTTP headers in all subsequent requests. This is required to authenticate against the API service.
  header: Authorization
  how_to_obtain: Call the /auth/login endpoint with the access_key_id and secret_access_key (or username and password) to receive an access_token and a refresh_token.
  location: header
  name: JWT Bearer Token
  type: http-bearer
- evidence: Authenticate in the request header with your tenant-user identifier in the X-TENANT-ID header field and your secret key in the X-Api-Key header field.
  header: X-TENANT-ID, X-Api-Key
  how_to_obtain: Reach out to your InvestSuite representative or send a mail to api@investsuite.com to be set up with a tenant‑user identifier and a secret key.
  location: header
  name: Tenant and API Key
  type: apiKey
slug: investsuite-authentication
source_filename: investsuite-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.investsuite.com/authentication/
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.investsuite.com/authentication/\nsources:\n- https://docs.investsuite.com/authentication/\n- https://docs.investsuite.com/concepts/authentication/\n- https://docs.investsuite.com/insight-apis/authentication_usage/\n- https://help.investsuite.com/en/articles/520373-onboarding.md\ndescription: InvestSuite authentication methods as documented\nschemes:\n- type: http-bearer\n  name: JWT Bearer Token\n  evidence: Add the  access_token to the HTTP headers in all subsequent requests. This is required to authenticate against the API service.\n  location: header\n  header: Authorization\n  how_to_obtain: Call the /auth/login endpoint with the access_key_id and secret_access_key (or username and password) to receive an access_token\n    and a refresh_token.\n- type: apiKey\n  name: Tenant and API Key\n  evidence: Authenticate in the request header with your tenant-user identifier\
  \ in the X-TENANT-ID header field and your secret key in the X-Api-Key\n    header field.\n  location: header\n  header: X-TENANT-ID, X-Api-Key\n  how_to_obtain: Reach out to your InvestSuite representative or send a mail to api@investsuite.com to be set up with a tenant‑user identifier\n    and a secret key.\ndocs: https://docs.investsuite.com/authentication/\n"
source_yaml_url: https://artifacts.apis.io/investsuite/authentication/investsuite-authentication.yml
summary_line: 2 schemes
tags:
- WealthTech
- Digital Investing
- Robo-Advisor
- Portfolio Construction
- Investment Reporting
- Crypto Investing
- White‑Label Platform
---

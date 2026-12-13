---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webook-sap
  format: yaml
  label: Getnet SAP Immediate Delivery APIs
  slug: getnet-sap-immediate-delivery
  spec_type: AsyncAPI
  url: https://docs.globalgetnet.com/en/products/sap-immediate-delivery/webook-sap
- filename: getnet-openapi-generated.yml
  format: yaml
  label: Getnet API
  slug: getnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getnet/openapi/_ae-authored/getnet-openapi-generated.yml
auth_types: []
description: Getnet uses a token‑based authentication. A client obtains an access token by calling the POST /v1/token endpoint, sending its client_id, client_secret, channel and scope in request headers and a JSON body with user data. The returned access_token is then sent in the Authorization header as a Bearer token for all subsequent API calls.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Getnet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Getnet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Getnet
provider_slug: getnet
scheme_count: 1
schemes:
- evidence: Make a POST /token with the credentials in the headers and the data in the body.
  flows:
  - client_credentials
  how_to_obtain: client_id, client_secret, channel and scope are issued by Getnet during onboarding.
  name: Getnet OAuth2 Client Credentials
  token_url: /v1/token
  type: oauth2
slug: getnet-authentication
source_filename: getnet-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.globalgetnet.com/en/products/onboarding/authentication
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.globalgetnet.com/en/products/onboarding/authentication\nsources:\n- https://docs.globalgetnet.com/en/products/onboarding/authentication\n- https://docs.globalgetnet.com/en/articles/api-keys\n- https://docs.globalgetnet.com/en/products/onboarding/authentication\n- https://docs.globalgetnet.com/pt/products/onboarding/authentication\ndescription: Getnet uses a token‑based authentication. A client obtains an access token by calling the POST /v1/token endpoint, sending its client_id,\n  client_secret, channel and scope in request headers and a JSON body with user data. The returned access_token is then sent in the Authorization\n  header as a Bearer token for all subsequent API calls.\nschemes:\n- type: oauth2\n  name: Getnet OAuth2 Client Credentials\n  evidence: Make a POST /token with the credentials in the headers and the data in the body.\n  flows:\n  - client_credentials\n\
  \  token_url: /v1/token\n  how_to_obtain: client_id, client_secret, channel and scope are issued by Getnet during onboarding.\ndocs: https://docs.globalgetnet.com/en/products/onboarding/authentication\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/getnet/authentication/getnet-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Acquirer
- Brazil
- Latin America
- Santander
- E-Commerce
- In-Store Payments
- Point-of-Sale
- Pix
- Boleto
- Cards
- 3D
- Tokenization
- Marketplace
- Split Payments
- Payment Links
- Web Checkout
- Onboarding
- Chargebacks
- Webhook
- OAuth
- Agentic Commerce
- MCP
- Authentication
---

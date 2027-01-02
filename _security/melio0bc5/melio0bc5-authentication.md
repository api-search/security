---
anonymous_access: false
api_key_in: []
api_specs:
- filename: melio0bc5-accounts-api-openapi.yml
  format: yaml
  label: Melio Accounts API
  slug: melio0bc5-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-accounts-api-openapi.yml
- filename: melio0bc5-attachments-api-openapi.yml
  format: yaml
  label: Melio Attachments API
  slug: melio0bc5-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-attachments-api-openapi.yml
- filename: melio0bc5-entities-api-openapi.yml
  format: yaml
  label: Melio Entities API
  slug: melio0bc5-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-entities-api-openapi.yml
- filename: melio0bc5-payments-api-openapi.yml
  format: yaml
  label: Melio Payments API
  slug: melio0bc5-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-payments-api-openapi.yml
- filename: melio0bc5-tools-api-openapi.yml
  format: yaml
  label: Melio Tools API
  slug: melio0bc5-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-tools-api-openapi.yml
auth_types: []
description: Authentication for the Melio Payouts API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Melio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Melio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Melio
provider_slug: melio0bc5
scheme_count: 1
schemes:
- evidence: Pass your key in the api-key header on every request.
  header: api-key
  how_to_obtain: Your API key is issued by Melio when your partner account is provisioned.
  location: header
  name: api-key
  type: apiKey
slug: melio0bc5-authentication
source_filename: melio0bc5-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.melio.com/docs/authentication
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.melio.com/docs/authentication\nsources:\n- https://developers.melio.com/docs/authentication\n- https://developers.melio.com/docs/sonar-session-token\n- https://developers.melio.com/docs/getting-started\ndescription: Authentication for the Melio Payouts API\nschemes:\n- type: apiKey\n  name: api-key\n  evidence: Pass your key in the api-key header on every request.\n  location: header\n  header: api-key\n  how_to_obtain: Your API key is issued by Melio when your partner account is provisioned.\nnote: There are no OAuth flows; authentication is performed solely via the api-key request header.\ndocs: https://developers.melio.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/melio0bc5/authentication/melio0bc5-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Accounts Payable
- Accounts Receivable
- Expense Management
- B2B Payouts
- Business Finance
---

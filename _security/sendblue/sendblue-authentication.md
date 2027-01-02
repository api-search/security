---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendblue-openapi-generated.yml
  format: yaml
  label: Sendblue API
  slug: sendblue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendblue/openapi/_ae-authored/sendblue-openapi-generated.yml
auth_types: []
description: Authentication for Sendblue API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sendblue Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sendblue declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sendblue
provider_slug: sendblue
scheme_count: 2
schemes:
- evidence: 'With each request to the API, make sure to include the API Keys in the headers of the request. The server expects two headers relating to authentication: SB-API-KEY-ID : This is your API Key SB-API-SECRET-KEY : This is your API Secret'
  header: SB-API-KEY-ID
  how_to_obtain: Obtain via CLI `sendblue show-keys` or from the account dashboard.
  location: header
  name: Sendblue API Key
  type: apiKey
- evidence: 'With each request to the API, make sure to include the API Keys in the headers of the request. The server expects two headers relating to authentication: SB-API-KEY-ID : This is your API Key SB-API-SECRET-KEY : This is your API Secret'
  header: SB-API-SECRET-KEY
  how_to_obtain: Obtain via CLI `sendblue show-keys` or from the account dashboard.
  location: header
  name: Sendblue API Secret
  type: apiKey
slug: sendblue-authentication
source_filename: sendblue-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sendblue.com/getting-started/credentials
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sendblue.com/getting-started/credentials\nsources:\n- https://docs.sendblue.com/getting-started/credentials\n- https://docs.sendblue.com/api/resources/auth/subresources/tokens/methods/create\n- https://docs.sendblue.com/api/resources/auth/subresources/tokens/methods/revoke\n- https://docs.sendblue.com/getting-started/quickstart\ndescription: Authentication for Sendblue API\nschemes:\n- type: apiKey\n  name: Sendblue API Key\n  evidence: 'With each request to the API, make sure to include the API Keys in the headers of the request. The server expects two headers relating\n    to authentication: SB-API-KEY-ID : This is your API Key SB-API-SECRET-KEY : This is your API Secret'\n  location: header\n  header: SB-API-KEY-ID\n  how_to_obtain: Obtain via CLI `sendblue show-keys` or from the account dashboard.\n- type: apiKey\n  name: Sendblue API Secret\n  evidence: 'With each\
  \ request to the API, make sure to include the API Keys in the headers of the request. The server expects two headers relating\n    to authentication: SB-API-KEY-ID : This is your API Key SB-API-SECRET-KEY : This is your API Secret'\n  location: header\n  header: SB-API-SECRET-KEY\n  how_to_obtain: Obtain via CLI `sendblue show-keys` or from the account dashboard.\nnote: No OAuth2, HTTP Bearer, or other authentication schemes are documented.\ndocs: https://docs.sendblue.com/getting-started/credentials\n"
source_yaml_url: https://artifacts.apis.io/sendblue/authentication/sendblue-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Messaging
- I Message
- SMS
- RCS
- AI Agents
- Communications
- CRM
---

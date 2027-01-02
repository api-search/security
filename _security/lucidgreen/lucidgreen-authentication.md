---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lucidgreen-openapi-generated.yml
  format: yaml
  label: Lucidgreen API
  slug: lucidgreen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidgreen/openapi/_ae-authored/lucidgreen-openapi-generated.yml
auth_types: []
description: Lucid Green APIs use OAuth2 with the client credentials grant.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lucidgreen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lucidgreen declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lucidgreen
provider_slug: lucidgreen
scheme_count: 2
schemes:
- evidence: Lucid Green APIs use OAuth2 with the client credentials grant. You exchange a client ID and client secret for a short-lived access token, then send that token as a Bearer token on every API call.
  flows:
  - client_credentials
  how_to_obtain: A company administrator creates a client ID and client secret in the LucidSource web console under API Keys.
  name: LucidSource OAuth2
  scopes:
  - read
  - write
  token_url: https://source.lucidgreen.io/o/token/
  type: oauth2
- evidence: LucidRetail uses the same credentials flow with its own host, but its own API version and endpoints; see LucidRetail Getting Started.
  flows:
  - client_credentials
  how_to_obtain: A company administrator creates a client ID and client secret in the LucidRetail web console under API Keys for each dispensary location.
  name: LucidRetail OAuth2
  scopes:
  - read
  - write
  token_url: https://retail.lucidgreen.io/o/token/
  type: oauth2
slug: lucidgreen-authentication
source_filename: lucidgreen-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lucidgreen.io/authentication.html
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lucidgreen.io/authentication.html\nsources:\n- https://docs.lucidgreen.io/authentication.html\n- https://docs.lucidgreen.io/quickstart.html\n- https://docs.lucidgreen.io/lucidretail/getting_started.html\ndescription: Lucid Green APIs use OAuth2 with the client credentials grant.\nschemes:\n- type: oauth2\n  name: LucidSource OAuth2\n  evidence: Lucid Green APIs use OAuth2 with the client credentials grant. You exchange a client ID and client secret for a short-lived access\n    token, then send that token as a Bearer token on every API call.\n  flows:\n  - client_credentials\n  token_url: https://source.lucidgreen.io/o/token/\n  scopes:\n  - read\n  - write\n  how_to_obtain: A company administrator creates a client ID and client secret in the LucidSource web console under API Keys.\n- type: oauth2\n  name: LucidRetail OAuth2\n  evidence: LucidRetail uses the same credentials\
  \ flow with its own host, but its own API version and endpoints; see LucidRetail Getting Started.\n  flows:\n  - client_credentials\n  token_url: https://retail.lucidgreen.io/o/token/\n  scopes:\n  - read\n  - write\n  how_to_obtain: A company administrator creates a client ID and client secret in the LucidRetail web console under API Keys for each dispensary\n    location.\nnote: Access tokens are sent in the Authorization header as \"Bearer <token>\".\ndocs: https://docs.lucidgreen.io/authentication.html\n"
source_yaml_url: https://artifacts.apis.io/lucidgreen/authentication/lucidgreen-authentication.yml
summary_line: 2 schemes
tags:
- Cannabis
- Supply Chain
- UPC
- Brand Marketing
- Transparency
---

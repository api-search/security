---
anonymous_access: false
api_key_in: []
api_specs:
- filename: everysk-openapi-generated.yml
  format: yaml
  label: Everysk API
  slug: everysk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everysk/openapi/_ae-authored/everysk-openapi-generated.yml
auth_types: []
description: Authentication methods for Everysk API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Everysk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Everysk declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Everysk
provider_slug: everysk
scheme_count: 2
schemes:
- evidence: We are able to authenticate with the Everysk API using the OAuth2 Client Credentials grant type.
  flows:
  - client_credentials
  how_to_obtain: Obtain a client ID and client secret from the OAuth2 Credentials page, then POST to the token endpoint with grant_type=client_credentials, client_id, and client_secret.
  name: OAuth2 Client Credentials
  scopes:
  - delete
  - get
  - post
  - put
  token_url: https://api.everysk.com/v2/oauth2/token
  type: oauth2
- evidence: Authentication to the API is performed via HTTP Basic Authentication .
  header: Authorization
  how_to_obtain: Create and manage your API key (ACCOUNT_SID and AUTH_TOKEN) in the API Keys tab of the API Manager, then include them in the Authorization header as "Bearer YOUR_ACCOUNT_SID:YOUR_AUTH_TOKEN".
  name: API Key
  type: http-basic
slug: everysk-authentication
source_filename: everysk-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.everysk.com/api/authentication/
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.everysk.com/api/authentication/\nsources:\n- https://docs.everysk.com/api/authentication/\ndescription: Authentication methods for Everysk API\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: We are able to authenticate with the Everysk API using the OAuth2 Client Credentials grant type.\n  flows:\n  - client_credentials\n  token_url: https://api.everysk.com/v2/oauth2/token\n  scopes:\n  - delete\n  - get\n  - post\n  - put\n  how_to_obtain: Obtain a client ID and client secret from the OAuth2 Credentials page, then POST to the token endpoint with grant_type=client_credentials,\n    client_id, and client_secret.\n- type: http-basic\n  name: API Key\n  evidence: Authentication to the API is performed via HTTP Basic Authentication .\n  header: Authorization\n  how_to_obtain: Create and manage your API key (ACCOUNT_SID and AUTH_TOKEN) in the API\
  \ Keys tab of the API Manager, then include them in the\n    Authorization header as \"Bearer YOUR_ACCOUNT_SID:YOUR_AUTH_TOKEN\".\ndocs: https://docs.everysk.com/api/authentication/\n"
source_yaml_url: https://artifacts.apis.io/everysk/authentication/everysk-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Investment Operations
- Capital Markets
- Automation
---

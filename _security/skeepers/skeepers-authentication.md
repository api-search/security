---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skeepers-brand-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Brand Reviews API
  slug: skeepers-brand-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-brand-reviews-api-openapi.yml
- filename: skeepers-product-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Product Reviews API
  slug: skeepers-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-product-reviews-api-openapi.yml
- filename: skeepers-purchase-events-api-openapi.yml
  format: yaml
  label: Skeepers Purchase Events API
  slug: skeepers-purchase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-purchase-events-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skeepers Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Skeepers secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Skeepers
provider_slug: skeepers
scheme_count: 1
schemes:
- description: OAuth2.0 authentication using client credentials flow. You can find your client_id and client_secret in your backoffice under "Reviews collection > Configuration > API".
  flows:
  - flow: clientCredentials
    scopes: 5
    tokenUrl: https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token
  name: SkeepersAuth
  sources:
  - openapi/skeepers-verified-reviews-api-openapi.yml
  type: oauth2
slug: skeepers-authentication
source_filename: skeepers-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.skeepers.io/verified-reviews\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: SkeepersAuth\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token\n    scopes: 5\n  description: OAuth2.0 authentication using client credentials flow. You can find\n    your client_id and client_secret in your backoffice under \"Reviews collection\n    > Configuration > API\".\n  sources:\n  - openapi/skeepers-verified-reviews-api-openapi.yml\ndocs: https://developers.skeepers.io/verified-reviews\ntoken:\n  endpoint: https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token\n  client_auth: HTTP Basic (client_id:client_secret), grant_type=client_credentials\n  expires_in: 300\n  token_type: Bearer\n  note: 'Docs: \"Tokens expire after 5 minutes (300 seconds). Cache and reuse tokens\n    until\
  \ expiration to avoid rate limits.\"'\ncredentials: Log in to the Ratings & Reviews backoffice (https://app.netreviews.eu/)\n  > Account Management > API Access > Create your API account to generate client_id\n  and client_secret.\n"
source_yaml_url: https://artifacts.apis.io/skeepers/authentication/skeepers-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- User Generated Content
- Ratings and Reviews
- Influencer Marketing
- Creator Marketing
- Brand Communities
- Marketing
- E-Commerce
---

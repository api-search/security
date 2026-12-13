---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thepillar-io-leases-api-openapi.yml
  format: yaml
  label: The Pillar Leases API
  slug: thepillar-io-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-leases-api-openapi.yml
- filename: thepillar-io-prices-api-openapi.yml
  format: yaml
  label: The Pillar Prices API
  slug: thepillar-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-prices-api-openapi.yml
- filename: thepillar-io-windows-api-openapi.yml
  format: yaml
  label: The Pillar Windows API
  slug: thepillar-io-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-windows-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: The Pillar Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: The Pillar secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: The Pillar
provider_slug: thepillar-io
scheme_count: 1
schemes:
- description: Agent sign-in (OAuth 2.1 with PKCE). The person signs in with an email code, saves a card and sets a monthly limit.
  flows:
  - authorizationUrl: https://thepillar.io/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://thepillar.io/oauth/token
  name: oauth2
  sources:
  - openapi/thepillar-io-openapi.json
  type: oauth2
slug: thepillar-io-authentication
source_filename: thepillar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thepillar-io-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://thepillar.io/oauth/authorize\n    tokenUrl: https://thepillar.io/oauth/token\n    scopes: 1\n  description: Agent sign-in (OAuth 2.1 with PKCE). The person signs in with an email code,\n    saves a card and sets a monthly limit.\n  sources:\n  - openapi/thepillar-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thepillar-io/authentication/thepillar-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Gaming
- Advertising
- Marketplace
- 3D
- Browser
---

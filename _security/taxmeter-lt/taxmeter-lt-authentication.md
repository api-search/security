---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taxmeter-lt-agent-api-openapi.yml
  format: yaml
  label: Taxmeter Agent API
  slug: taxmeter-lt-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-agent-api-openapi.yml
- filename: taxmeter-lt-upload-api-openapi.yml
  format: yaml
  label: Taxmeter Upload API
  slug: taxmeter-lt-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-upload-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Taxmeter Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Taxmeter secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Taxmeter
provider_slug: taxmeter-lt
scheme_count: 1
schemes:
- description: Public client authorization code with mandatory S256 PKCE; resource=https://app.taxmeter.lt/mcp. Discover registration and issuer at https://app.taxmeter.lt/.well-known/oauth-authorization-server
  flows:
  - authorizationUrl: https://app.taxmeter.lt/oauth/authorize
    flow: authorizationCode
    scopes: 7
    tokenUrl: https://app.taxmeter.lt/oauth/token
  name: oauth
  sources:
  - openapi/taxmeter-lt-openapi.json
  type: oauth2
slug: taxmeter-lt-authentication
source_filename: taxmeter-lt-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/taxmeter-lt-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.taxmeter.lt/oauth/authorize\n    tokenUrl: https://app.taxmeter.lt/oauth/token\n    scopes: 7\n  description: Public client authorization code with mandatory S256 PKCE; resource=https://app.taxmeter.lt/mcp.\n    Discover registration and issuer at https://app.taxmeter.lt/.well-known/oauth-authorization-server\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/taxmeter-lt/authentication/taxmeter-lt-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Accounting
- Artificial Intelligence
- Bookkeeping
- VAT
- Lithuania
---

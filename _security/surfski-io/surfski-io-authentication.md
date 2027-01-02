---
anonymous_access: false
api_key_in: []
api_specs:
- filename: surfski-io-openapi-generated.yml
  format: yaml
  label: Surfski API
  slug: surfski-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfski-io/openapi/_ae-authored/surfski-io-openapi-generated.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Surfski Authentication
name_suffix: Authentication
oauth_flows: []
overview: Surfski secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Surfski
provider_slug: surfski-io
scheme_count: 1
schemes:
- authorize_url: https://accounts.google.com
  evidence: 'Clients → create a Web application client with these redirect URIs: https://<host>/auth/callback'
  flows:
  - authorization_code
  how_to_obtain: Create a Google Cloud project, enable the Gmail API, and create a Web application OAuth client with the required redirect URIs.
  name: Google OAuth
  scopes:
  - openid
  - '.../auth/userinfo.email'
  - '.../auth/gmail.readonly'
  - '.../auth/gmail.compose'
  - '.../auth/gmail.modify'
  - '.../auth/calendar.readonly'
  - '.../auth/calendar.events'
  type: oauth2
slug: surfski-io-authentication
source_filename: surfski-io-authentication.yml
source_heading: Authentication Profile
source_url: https://surfski.io/start/self-host/
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://surfski.io/start/self-host/\nsources:\n- https://surfski.io/start/self-host/\n- https://surfski.io/services/\n- https://surfski.io/docs/quickstart/\n- https://surfski.io/docs/quickstart/\nschemes:\n- type: oauth2\n  name: Google OAuth\n  evidence: 'Clients → create a Web application client with these redirect URIs: https://<host>/auth/callback'\n  flows:\n  - authorization_code\n  authorize_url: https://accounts.google.com\n  scopes:\n  - openid\n  - '.../auth/userinfo.email'\n  - '.../auth/gmail.readonly'\n  - '.../auth/gmail.compose'\n  - '.../auth/gmail.modify'\n  - '.../auth/calendar.readonly'\n  - '.../auth/calendar.events'\n  how_to_obtain: Create a Google Cloud project, enable the Gmail API, and create a Web application OAuth client with the required redirect URIs.\ndocs: https://surfski.io/start/self-host/\n"
source_yaml_url: https://artifacts.apis.io/surfski-io/authentication/surfski-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- OpenSource
- EmailAutomation
- AIIntegration
- Privacy
---

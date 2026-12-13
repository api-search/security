---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mock-service-worker-openapi-generated.yml
  format: yaml
  label: Mock Service Worker API
  slug: mock-service-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mock-service-worker/openapi/_ae-authored/mock-service-worker-openapi-generated.yml
auth_types: []
description: Authentication methods for Open Collective API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mock Service Worker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mock Service Worker declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mock Service Worker
provider_slug: mock-service-worker
scheme_count: 1
schemes:
- authorize_url: https://opencollective.com/oauth/authorize
  evidence: OpenCollective implements the standard OAuth 2.0 Authorization Code Grant Flow.
  flows:
  - authorization_code
  how_to_obtain: Create an OAuth app in the dashboard (https://opencollective.com/dashboard/{account}/for-developers) to get a client ID and secret.
  name: OAuth
  scopes:
  - email
  - incognito
  - account
  - expenses
  - orders
  - transactions
  - virtualCards
  - updates
  - conversations
  - webhooks
  - host
  - exportRequests
  type: oauth2
slug: mock-service-worker-authentication
source_filename: mock-service-worker-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md\nsources:\n- https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md\n- https://documentation.opencollective.com/development/oauth.md\n- https://documentation.opencollective.com/development/personal-tokens.md\n- https://documentation.opencollective.com/getting-started/llms.txt\ndescription: Authentication methods for Open Collective API\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: OpenCollective implements the standard OAuth 2.0 Authorization Code Grant Flow.\n  flows:\n  - authorization_code\n  authorize_url: https://opencollective.com/oauth/authorize\n  scopes:\n  - email\n  - incognito\n  - account\n  - expenses\n  - orders\n  - transactions\n  - virtualCards\n  - updates\n  - conversations\n  - webhooks\n  - host\n  - exportRequests\n\
  \  how_to_obtain: Create an OAuth app in the dashboard (https://opencollective.com/dashboard/{account}/for-developers) to get a client ID and secret.\ndocs: https://documentation.opencollective.com/advanced/security-for-accounts/two-factor-authentication.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/mock-service-worker/authentication/mock-service-worker-authentication.yml
summary_line: 1 scheme
tags:
- API Mocking
- GraphQL
- HTTP
- Mock Servers
- Mocking
- Service Worker
- Testing
- WebSocket
---

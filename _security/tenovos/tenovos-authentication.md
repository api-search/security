---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tenovos-openapi-generated.yml
  format: yaml
  label: Tenovos API
  slug: tenovos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenovos/openapi/_ae-authored/tenovos-openapi-generated.yml
auth_types: []
description: Authentication schemes for Tenovos API and webhooks
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tenovos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tenovos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tenovos
provider_slug: tenovos
scheme_count: 1
schemes:
- evidence: Tenovos v1.5 and 2.x both implement the OAuth 2.0 authorization code flow.
  flows:
  - authorization_code
  - client_credentials
  how_to_obtain: Create OAuth 2.0 Client IDs in Tenovos Admin or your OAuth provider; for webhooks, generate a client ID and secret from your OAuth provider and provide them to Tenovos.
  name: OAuth 2.0
  type: oauth2
slug: tenovos-authentication
source_filename: tenovos-authentication.yml
source_heading: Authentication Profile
source_url: https://api.tenovos.com/developer-portal/hermes/oauth.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.tenovos.com/developer-portal/hermes/oauth.md\nsources:\n- https://api.tenovos.com/developer-portal/hermes/oauth.md\n- https://api.tenovos.com/developer-portal/webhooks/authentication.md\ndescription: Authentication schemes for Tenovos API and webhooks\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Tenovos v1.5 and 2.x both implement the OAuth 2.0 authorization code flow.\n  flows:\n  - authorization_code\n  - client_credentials\n  how_to_obtain: Create OAuth 2.0 Client IDs in Tenovos Admin or your OAuth provider; for webhooks, generate a client ID and secret from your\n    OAuth provider and provide them to Tenovos.\ndocs: https://api.tenovos.com/developer-portal/hermes/oauth.md\n"
source_yaml_url: https://artifacts.apis.io/tenovos/authentication/tenovos-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Content Intelligence
- Digital Asset Management
- Enterprise
---

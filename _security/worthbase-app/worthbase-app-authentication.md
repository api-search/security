---
anonymous_access: false
api_key_in: []
api_specs:
- filename: worthbase-app-openapi-generated.yml
  format: yaml
  label: Worthbase API
  slug: worthbase-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthbase-app/openapi/_ae-authored/worthbase-app-openapi-generated.yml
auth_types: []
description: Worthbase uses OAuth for authentication. The app discovers everything it needs from the URL; there is no client ID or secret to paste.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Worthbase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Worthbase declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Worthbase
provider_slug: worthbase-app
scheme_count: 1
schemes:
- evidence: 'Authentication: OAuth. The app discovers everything it needs from the URL.'
  how_to_obtain: Sign in via the browser when prompted by the connector; no client ID or secret is required.
  name: OAuth
  type: oauth2
slug: worthbase-app-authentication
source_filename: worthbase-app-authentication.yml
source_heading: Authentication Profile
source_url: https://worthbase.app/setup/
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://worthbase.app/setup/\nsources:\n- https://worthbase.app/setup/\ndescription: Worthbase uses OAuth for authentication. The app discovers everything it needs from the URL; there is no client ID or secret to paste.\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: 'Authentication: OAuth. The app discovers everything it needs from the URL.'\n  how_to_obtain: Sign in via the browser when prompted by the connector; no client ID or secret is required.\ndocs: https://worthbase.app/setup/\n"
source_yaml_url: https://artifacts.apis.io/worthbase-app/authentication/worthbase-app-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Wealth Management
- Portfolio Tracking
- AI Integration
- Household Finance
---

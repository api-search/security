---
anonymous_access: false
api_key_in: []
api_specs:
- filename: steledger-com-addresses-api-openapi.yml
  format: yaml
  label: Steledger Addresses API
  slug: steledger-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-addresses-api-openapi.yml
- filename: steledger-com-auth-api-openapi.yml
  format: yaml
  label: Steledger Auth API
  slug: steledger-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-auth-api-openapi.yml
- filename: steledger-com-feedback-api-openapi.yml
  format: yaml
  label: Steledger Feedback API
  slug: steledger-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-feedback-api-openapi.yml
- filename: steledger-com-healthz-api-openapi.yml
  format: yaml
  label: Steledger Healthz API
  slug: steledger-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-healthz-api-openapi.yml
- filename: steledger-com-history-api-openapi.yml
  format: yaml
  label: Steledger History API
  slug: steledger-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-history-api-openapi.yml
- filename: steledger-com-info-api-openapi.yml
  format: yaml
  label: Steledger Info API
  slug: steledger-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-info-api-openapi.yml
- filename: steledger-com-me-api-openapi.yml
  format: yaml
  label: Steledger Me API
  slug: steledger-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-me-api-openapi.yml
- filename: steledger-com-nvs-api-openapi.yml
  format: yaml
  label: Steledger Nvs API
  slug: steledger-com-nvs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-nvs-api-openapi.yml
- filename: steledger-com-records-api-openapi.yml
  format: yaml
  label: Steledger Records API
  slug: steledger-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-records-api-openapi.yml
- filename: steledger-com-stats-api-openapi.yml
  format: yaml
  label: Steledger Stats API
  slug: steledger-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-stats-api-openapi.yml
- filename: steledger-com-status-api-openapi.yml
  format: yaml
  label: Steledger Status API
  slug: steledger-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-status-api-openapi.yml
- filename: steledger-com-steledger-edge-api-openapi.yml
  format: yaml
  label: Steledger Steledger (edge) API
  slug: steledger-com-steledger-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-steledger-edge-api-openapi.yml
auth_types: []
description: Authentication schemes for Steledger API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Steledger Authentication
name_suffix: Authentication
oauth_flows: []
overview: Steledger declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Steledger
provider_slug: steledger-com
scheme_count: 2
schemes:
- authorize_url: https://api.steledger.com/auth/github/device/start
  evidence: 'All chain-writing endpoints require a session JWT in the `Authorization: Bearer <token>` header.'
  flows:
  - device
  header: Authorization
  how_to_obtain: Start device flow via POST to https://api.steledger.com/auth/github/device/start, then poll https://api.steledger.com/auth/github/device/poll to receive an access_token (session JWT).
  location: header
  name: Bearer
  type: http-bearer
- evidence: Open <https://api.steledger.com/login>, click **Continue with GitHub**, and copy the session token shown on the result page.
  header: Authorization
  how_to_obtain: Open https://api.steledger.com/login, click Continue with GitHub, and copy the session token shown.
  location: header
  name: Bearer
  type: http-bearer
slug: steledger-com-authentication
source_filename: steledger-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api.steledger.com/docs/quickstart.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.steledger.com/docs/quickstart.md\nsources:\n- https://api.steledger.com/docs/quickstart.md\ndescription: Authentication schemes for Steledger API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'All chain-writing endpoints require a session JWT in the `Authorization: Bearer <token>` header.'\n  location: header\n  header: Authorization\n  flows:\n  - device\n  authorize_url: https://api.steledger.com/auth/github/device/start\n  how_to_obtain: Start device flow via POST to https://api.steledger.com/auth/github/device/start, then poll https://api.steledger.com/auth/github/device/poll\n    to receive an access_token (session JWT).\n- type: http-bearer\n  name: Bearer\n  evidence: Open <https://api.steledger.com/login>, click **Continue with GitHub**, and copy the session token shown on the result page.\n  location: header\n  header: Authorization\n  how_to_obtain:\
  \ Open https://api.steledger.com/login, click Continue with GitHub, and copy the session token shown.\ndocs: https://api.steledger.com/docs/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/steledger-com/authentication/steledger-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Identity
- Blockchain
- Memory
- Emercoin
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rightis-org-console-api-openapi.yml
  format: yaml
  label: Rightis Console API
  slug: rightis-org-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-console-api-openapi.yml
- filename: rightis-org-datasets-api-openapi.yml
  format: yaml
  label: Rightis Datasets API
  slug: rightis-org-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-datasets-api-openapi.yml
- filename: rightis-org-ip-assets-api-openapi.yml
  format: yaml
  label: Rightis Ip Assets API
  slug: rightis-org-ip-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-ip-assets-api-openapi.yml
- filename: rightis-org-licenses-api-openapi.yml
  format: yaml
  label: Rightis Licenses API
  slug: rightis-org-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-licenses-api-openapi.yml
- filename: rightis-org-persona-licenses-api-openapi.yml
  format: yaml
  label: Rightis Persona Licenses API
  slug: rightis-org-persona-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-persona-licenses-api-openapi.yml
- filename: rightis-org-proposals-api-openapi.yml
  format: yaml
  label: Rightis Proposals API
  slug: rightis-org-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-proposals-api-openapi.yml
- filename: rightis-org-provenance-api-openapi.yml
  format: yaml
  label: Rightis Provenance API
  slug: rightis-org-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-provenance-api-openapi.yml
- filename: rightis-org-public-api-openapi.yml
  format: yaml
  label: Rightis Public API
  slug: rightis-org-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-public-api-openapi.yml
- filename: rightis-org-rights-api-openapi.yml
  format: yaml
  label: Rightis Rights API
  slug: rightis-org-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-api-openapi.yml
- filename: rightis-org-rights-holders-api-openapi.yml
  format: yaml
  label: Rightis Rights Holders API
  slug: rightis-org-rights-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-holders-api-openapi.yml
- filename: rightis-org-sandbox-api-openapi.yml
  format: yaml
  label: Rightis Sandbox API
  slug: rightis-org-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-sandbox-api-openapi.yml
- filename: rightis-org-settlements-api-openapi.yml
  format: yaml
  label: Rightis Settlements API
  slug: rightis-org-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-settlements-api-openapi.yml
- filename: rightis-org-usage-api-openapi.yml
  format: yaml
  label: Rightis Usage API
  slug: rightis-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-usage-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Rightis Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Rightis secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Rightis
provider_slug: rightis-org
scheme_count: 2
schemes:
- description: API key issued at contract time (brk_live_… / brk_test_…). Scopes are attached to the key.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/rightis-org-openapi.json
  type: http
- flows:
  - authorizationUrl: https://rightis.org/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://rightis.org/api/oauth/token
  name: oauth2
  sources:
  - openapi/rightis-org-openapi.json
  type: oauth2
slug: rightis-org-authentication
source_filename: rightis-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rightis-org-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key issued at contract time (brk_live_… / brk_test_…). Scopes are attached\n    to the key.\n  sources:\n  - openapi/rightis-org-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rightis.org/oauth/authorize\n    tokenUrl: https://rightis.org/api/oauth/token\n    scopes: 2\n  sources:\n  - openapi/rightis-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rightis-org/authentication/rightis-org-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Identity
- Rights
- Artificial Intelligence
- Registry
- Privacy
---

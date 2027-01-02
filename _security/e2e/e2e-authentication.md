---
anonymous_access: false
api_key_in: []
api_specs:
- filename: e2e-api-keys-api-openapi.yml
  format: yaml
  label: e2e Api Keys API
  slug: e2e-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-api-keys-api-openapi.yml
- filename: e2e-invitations-api-openapi.yml
  format: yaml
  label: e2e Invitations API
  slug: e2e-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-invitations-api-openapi.yml
- filename: e2e-me-api-openapi.yml
  format: yaml
  label: e2e Me API
  slug: e2e-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-me-api-openapi.yml
- filename: e2e-members-api-openapi.yml
  format: yaml
  label: e2e Members API
  slug: e2e-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-members-api-openapi.yml
- filename: e2e-organization-api-openapi.yml
  format: yaml
  label: e2e Organization API
  slug: e2e-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organization-api-openapi.yml
- filename: e2e-organization-slugs-api-openapi.yml
  format: yaml
  label: e2e Organization Slugs API
  slug: e2e-organization-slugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organization-slugs-api-openapi.yml
- filename: e2e-organizations-api-openapi.yml
  format: yaml
  label: e2e Organizations API
  slug: e2e-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organizations-api-openapi.yml
- filename: e2e-personal-organization-api-openapi.yml
  format: yaml
  label: e2e Personal Organization API
  slug: e2e-personal-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-personal-organization-api-openapi.yml
- filename: e2e-projects-api-openapi.yml
  format: yaml
  label: e2e Projects API
  slug: e2e-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-projects-api-openapi.yml
- filename: e2e-provider-keys-api-openapi.yml
  format: yaml
  label: e2e Provider Keys API
  slug: e2e-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-provider-keys-api-openapi.yml
- filename: e2e-runs-api-openapi.yml
  format: yaml
  label: e2e Runs API
  slug: e2e-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-runs-api-openapi.yml
- filename: e2e-usage-api-openapi.yml
  format: yaml
  label: e2e Usage API
  slug: e2e-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-usage-api-openapi.yml
- filename: e2e-user-api-openapi.yml
  format: yaml
  label: e2e User API
  slug: e2e-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-user-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: e2e Authentication
name_suffix: Authentication
oauth_flows: []
overview: e2e secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: e2e
provider_slug: e2e
scheme_count: 1
schemes:
- description: A session access token (JWT). An API key (`e2e_...`) only on the run intake routes (startRun, declareRunFiles, ingestRunEvents, heartbeatRun, finishRun).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/e2e-openapi.json
  type: http
slug: e2e-authentication
source_filename: e2e-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/e2e-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A session access token (JWT). An API key (`e2e_...`) only on the run intake routes\n    (startRun, declareRunFiles, ingestRunEvents, heartbeatRun, finishRun).\n  sources:\n  - openapi/e2e-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/e2e/authentication/e2e-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Software
- Verification
- Artificial Intelligence
- Testing
---

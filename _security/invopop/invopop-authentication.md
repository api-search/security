---
anonymous_access: false
api_key_in: []
api_specs:
- filename: invopop-access-api-openapi.yml
  format: yaml
  label: Invopop Access API
  slug: invopop-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invopop/openapi/invopop-access-api-openapi.yml
- filename: invopop-sequence-api-openapi.yml
  format: yaml
  label: Invopop Sequence API
  slug: invopop-sequence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invopop/openapi/invopop-sequence-api-openapi.yml
- filename: invopop-silo-api-openapi.yml
  format: yaml
  label: Invopop Silo API
  slug: invopop-silo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invopop/openapi/invopop-silo-api-openapi.yml
- filename: invopop-transform-api-openapi.yml
  format: yaml
  label: Invopop Transform API
  slug: invopop-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invopop/openapi/invopop-transform-api-openapi.yml
- filename: invopop-utils-api-openapi.yml
  format: yaml
  label: Invopop Utils API
  slug: invopop-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invopop/openapi/invopop-utils-api-openapi.yml
- filename: invopop-apps-api-openapi.yml
  format: yaml
  label: Invopop Apps API
  slug: invopop-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invopop/openapi/invopop-apps-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Invopop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Invopop secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Invopop
provider_slug: invopop
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Every request to the Invopop API carries an API key in the `Authorization` header. Each key belongs to a single workspace and has its own permissions, so sandbox and live workspaces always use different keys.
  env_var_convention: INVOPOP_TOKEN
  header: Authorization
  in: header
  issuance: Keys are created in Admin (https://access.invopop.com). The token is displayed once, immediately after creation.
  name: authToken
  scheme: bearer
  sources:
  - openapi/invopop-access-openapi.yml
  - openapi/invopop-at-pt-openapi.yml
  - openapi/invopop-connect-openapi.yml
  - openapi/invopop-gov-co-openapi.yml
  - openapi/invopop-gov-de-openapi.yml
  - openapi/invopop-gov-es-openapi.yml
  - openapi/invopop-gov-fr-openapi.yml
  - openapi/invopop-gov-pl-openapi.yml
  - openapi/invopop-gov-ro-openapi.yml
  - openapi/invopop-gov-sa-openapi.yml
  - openapi/invopop-pdf-openapi.yml
  - openapi/invopop-peppol-openapi.yml
  - openapi/invopop-sequence-openapi.yml
  - openapi/invopop-silo-openapi.yml
  - openapi/invopop-sw-sapien-openapi.yml
  - openapi/invopop-transform-openapi.yml
  - openapi/invopop-utils-openapi.yml
  - openapi/invopop-verifactu-openapi.yml
  test_endpoint: GET https://api.invopop.com/utils/v1/ping
  token_format: Invopop tokens are JSON Web Tokens (JWT)
  type: http
slug: invopop-authentication
source_filename: invopop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.invopop.com/api-ref/authentication.md\nsummary:\n  types:\n  - http\nschemes:\n- name: authToken\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/invopop-access-openapi.yml\n  - openapi/invopop-at-pt-openapi.yml\n  - openapi/invopop-connect-openapi.yml\n  - openapi/invopop-gov-co-openapi.yml\n  - openapi/invopop-gov-de-openapi.yml\n  - openapi/invopop-gov-es-openapi.yml\n  - openapi/invopop-gov-fr-openapi.yml\n  - openapi/invopop-gov-pl-openapi.yml\n  - openapi/invopop-gov-ro-openapi.yml\n  - openapi/invopop-gov-sa-openapi.yml\n  - openapi/invopop-pdf-openapi.yml\n  - openapi/invopop-peppol-openapi.yml\n  - openapi/invopop-sequence-openapi.yml\n  - openapi/invopop-silo-openapi.yml\n  - openapi/invopop-sw-sapien-openapi.yml\n  - openapi/invopop-transform-openapi.yml\n  - openapi/invopop-utils-openapi.yml\n  - openapi/invopop-verifactu-openapi.yml\n  in: header\n  header: Authorization\n\
  \  description: Every request to the Invopop API carries an API key in the `Authorization` header. Each key belongs\n    to a single workspace and has its own permissions, so sandbox and live workspaces always use different keys.\n  token_format: Invopop tokens are JSON Web Tokens (JWT)\n  issuance: Keys are created in Admin (https://access.invopop.com). The token is displayed once, immediately after\n    creation.\n  test_endpoint: GET https://api.invopop.com/utils/v1/ping\n  env_var_convention: INVOPOP_TOKEN\nderived_from: openapi/invopop-access-openapi.yml, openapi/invopop-at-pt-openapi.yml, openapi/invopop-connect-openapi.yml,\n  openapi/invopop-gov-co-openapi.yml, openapi/invopop-gov-de-openapi.yml, openapi/invopop-gov-es-openapi.yml, openapi/invopop-gov-fr-openapi.yml,\n  openapi/invopop-gov-pl-openapi.yml, openapi/invopop-gov-ro-openapi.yml, openapi/invopop-gov-sa-openapi.yml, openapi/invopop-pdf-openapi.yml,\n  openapi/invopop-peppol-openapi.yml ...\ndocs: https://docs.invopop.com/api-ref/authentication.md\n\
  permissions:\n  model: 'Permissions are granted per service and per resource. Each resource has two checkboxes: Read and Admin.'\n  levels:\n  - name: Read\n    description: allows the key to list and fetch the resource.\n  - name: Admin\n    description: allows the key to create, update and delete the resource as well as read it.\n  resources:\n  - service: All services\n    resources: Everything\n  - service: Access\n    resources: Workspace, Enrollments\n  - service: Transform\n    resources: Workflows, Jobs\n  - service: Silo\n    resources: Entries\n  note: Per-service Read/Admin permissions are configured on the key in Admin; they are not OAuth scopes and the\n    OpenAPI declares no oauth2 scheme.\nnotes:\n- 'The API sits behind Cloudflare, which rejects some default HTTP client signatures with a bare 403 whose body\n  is `error code: 1010`; always send a User-Agent header (https://docs.invopop.com/llms.md).'\n- 'Applications use an enrollment flow: Authorize enrollment \"Authenticate\
  \ using application credentials and a specific\n  owner ID\" (https://docs.invopop.com/api-ref/access/enrollment/authorize.md). Not called in this pass.'\n- The Invopop CLI signs in with a browser device-code style login (`invopop auth login`) and keeps the user signed\n  in for a week; scripts use an API key in INVOPOP_TOKEN (https://docs.invopop.com/cli/index.md).\ndocs_pages:\n- https://docs.invopop.com/api-ref/authentication.md\n- https://docs.invopop.com/console/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/invopop/authentication/invopop-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- E-Invoicing
- Invoicing
- Tax Compliance
- E-Reporting
- Peppol
- Finance
- Fintech
---

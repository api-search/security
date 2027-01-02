---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipekit-accounts-api-openapi.yml
  format: yaml
  label: Pipekit Accounts API
  slug: pipekit-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-accounts-api-openapi.yml
- filename: pipekit-clusters-api-openapi.yml
  format: yaml
  label: Pipekit Clusters API
  slug: pipekit-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-clusters-api-openapi.yml
- filename: pipekit-cron-workflows-api-openapi.yml
  format: yaml
  label: Pipekit Cron Workflows API
  slug: pipekit-cron-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-cron-workflows-api-openapi.yml
- filename: pipekit-internal-api-openapi.yml
  format: yaml
  label: Pipekit Internal API
  slug: pipekit-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-internal-api-openapi.yml
- filename: pipekit-invitations-api-openapi.yml
  format: yaml
  label: Pipekit Invitations API
  slug: pipekit-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-invitations-api-openapi.yml
- filename: pipekit-organizations-api-openapi.yml
  format: yaml
  label: Pipekit Organizations API
  slug: pipekit-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-organizations-api-openapi.yml
- filename: pipekit-permissions-api-openapi.yml
  format: yaml
  label: Pipekit Permissions API
  slug: pipekit-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-permissions-api-openapi.yml
- filename: pipekit-pipes-api-openapi.yml
  format: yaml
  label: Pipekit Pipes API
  slug: pipekit-pipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-pipes-api-openapi.yml
- filename: pipekit-private-api-openapi.yml
  format: yaml
  label: Pipekit Private API
  slug: pipekit-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-private-api-openapi.yml
- filename: pipekit-prometheus-api-openapi.yml
  format: yaml
  label: Pipekit Prometheus API
  slug: pipekit-prometheus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-prometheus-api-openapi.yml
- filename: pipekit-registry-credentials-api-openapi.yml
  format: yaml
  label: Pipekit Registry Credentials API
  slug: pipekit-registry-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-registry-credentials-api-openapi.yml
- filename: pipekit-runs-api-openapi.yml
  format: yaml
  label: Pipekit Runs API
  slug: pipekit-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-runs-api-openapi.yml
- filename: pipekit-templates-api-openapi.yml
  format: yaml
  label: Pipekit Templates API
  slug: pipekit-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-templates-api-openapi.yml
- filename: pipekit-users-api-openapi.yml
  format: yaml
  label: Pipekit Users API
  slug: pipekit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-users-api-openapi.yml
- filename: pipekit-workflows-api-openapi.yml
  format: yaml
  label: Pipekit Workflows API
  slug: pipekit-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pipekit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipekit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pipekit
provider_slug: pipekit
scheme_count: 1
schemes:
- description: All endpoints require a bearer token in the Authorization header. Obtain one with `pipekit login` then `pipekit hera`.
  expiry: Token lifetime depends on your Organization's session policy; expired tokens return 401 Unauthorized.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pipekit-openapi.yml
  token_source: pipekit login (username/password or SSO), then pipekit hera prints a usable bearer token; the same token the Python SDK and Hera use
  type: http
slug: pipekit-authentication
source_filename: pipekit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.pipekit.io/reference/rest-api#authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: All endpoints require a bearer token in the Authorization header. Obtain one with `pipekit login` then `pipekit hera`.\n  sources:\n  - openapi/pipekit-openapi.yml\n  token_source: pipekit login (username/password or SSO), then pipekit hera prints a usable bearer token; the same token the Python SDK and Hera use\n  expiry: Token lifetime depends on your Organization's session policy; expired tokens return 401 Unauthorized.\ndocs: https://docs.pipekit.io/reference/rest-api#authentication\nsso:\n  docs: https://docs.pipekit.io/organizations-and-access/sso\n  providers:\n  - Google Workspace\n  - Microsoft Entra\n  - Okta\n  note: SSO is for user sign-in to Pipekit; API calls use the bearer token.\nscim:\n  note: The REST docs state SCIM endpoints exist and return\
  \ the SCIM error format; they are not in the published contract.\n  docs: https://docs.pipekit.io/reference/rest-api#error-model\n"
source_yaml_url: https://artifacts.apis.io/pipekit/authentication/pipekit-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Argo Workflows
- Kubernetes
- Data Pipeline
- Workflow Orchestration
- CI/CD
- DevOps
- MCP
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unkey-analytics-api-openapi.yml
  format: yaml
  label: Unkey Analytics API
  slug: unkey-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-analytics-api-openapi.yml
- filename: unkey-deploy-api-openapi.yml
  format: yaml
  label: Unkey Deploy API
  slug: unkey-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-deploy-api-openapi.yml
- filename: unkey-identities-api-openapi.yml
  format: yaml
  label: Unkey Identities API
  slug: unkey-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-identities-api-openapi.yml
- filename: unkey-keys-api-openapi.yml
  format: yaml
  label: Unkey Keys API
  slug: unkey-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-keys-api-openapi.yml
- filename: unkey-liveness-api-openapi.yml
  format: yaml
  label: Unkey Liveness API
  slug: unkey-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-liveness-api-openapi.yml
- filename: unkey-permissions-api-openapi.yml
  format: yaml
  label: Unkey Permissions API
  slug: unkey-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-permissions-api-openapi.yml
- filename: unkey-apis-api-openapi.yml
  format: yaml
  label: Unkey APIS API
  slug: unkey-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-apis-api-openapi.yml
- filename: unkey-apps-api-openapi.yml
  format: yaml
  label: Unkey Apps API
  slug: unkey-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-apps-api-openapi.yml
- filename: unkey-cli-api-openapi.yml
  format: yaml
  label: Unkey Cli API
  slug: unkey-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-cli-api-openapi.yml
- filename: unkey-connections-api-openapi.yml
  format: yaml
  label: Unkey Connections API
  slug: unkey-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-connections-api-openapi.yml
- filename: unkey-databases-api-openapi.yml
  format: yaml
  label: Unkey Databases API
  slug: unkey-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-databases-api-openapi.yml
- filename: unkey-deployments-api-openapi.yml
  format: yaml
  label: Unkey Deployments API
  slug: unkey-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-deployments-api-openapi.yml
- filename: unkey-domains-api-openapi.yml
  format: yaml
  label: Unkey Domains API
  slug: unkey-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-domains-api-openapi.yml
- filename: unkey-environments-api-openapi.yml
  format: yaml
  label: Unkey Environments API
  slug: unkey-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-environments-api-openapi.yml
- filename: unkey-gateway-api-openapi.yml
  format: yaml
  label: Unkey Gateway API
  slug: unkey-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-gateway-api-openapi.yml
- filename: unkey-github-api-openapi.yml
  format: yaml
  label: Unkey GitHub API
  slug: unkey-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-github-api-openapi.yml
- filename: unkey-integrations-api-openapi.yml
  format: yaml
  label: Unkey Integrations API
  slug: unkey-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-integrations-api-openapi.yml
- filename: unkey-logs-api-openapi.yml
  format: yaml
  label: Unkey Logs API
  slug: unkey-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-logs-api-openapi.yml
- filename: unkey-portal-api-openapi.yml
  format: yaml
  label: Unkey Portal API
  slug: unkey-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-portal-api-openapi.yml
- filename: unkey-projects-api-openapi.yml
  format: yaml
  label: Unkey Projects API
  slug: unkey-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-projects-api-openapi.yml
- filename: unkey-rootkeys-api-openapi.yml
  format: yaml
  label: Unkey Root Keys API
  slug: unkey-rootkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-rootkeys-api-openapi.yml
- filename: unkey-workspace-api-openapi.yml
  format: yaml
  label: Unkey Workspace API
  slug: unkey-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-workspace-api-openapi.yml
- filename: unkey-rate-limit-api-openapi.yml
  format: yaml
  label: Unkey Rate Limit API
  slug: unkey-rate-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-rate-limit-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Unkey Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unkey secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Unkey
provider_slug: unkey
scheme_count: 1
schemes:
- bearerFormat: root key
  description: 'Unkey uses API keys (root keys) for authentication. These keys authorize access to management operations in the API.

    To authenticate, include your root key in the Authorization header of each request:

    ```

    Authorization: Bearer [example key]

    ```

    Root keys have specific permissions attached to them, controlling what operations they can perform. Key permissions follow a hierarchical structure with patter'
  name: rootKey
  scheme: bearer
  sources:
  - openapi/unkey-openapi.yml
  type: http
slug: unkey-authentication
source_filename: unkey-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/unkey-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: rootKey\n  type: http\n  scheme: bearer\n  bearerFormat: root key\n  description: |-\n    Unkey uses API keys (root keys) for authentication. These keys authorize access to management operations in the API.\n    To authenticate, include your root key in the Authorization header of each request:\n    ```\n    Authorization: Bearer [example key]\n    ```\n    Root keys have specific permissions attached to them, controlling what operations they can perform. Key permissions follow a hierarchical structure with patter\n  sources:\n  - openapi/unkey-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/unkey/authentication/unkey-authentication.yml
summary_line: http · 1 scheme
tags:
- APIKeys
- Rate Limiting
- Authentication
- Developer Platform
- Access Control
- Identity
- Analytics
---

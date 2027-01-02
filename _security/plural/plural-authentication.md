---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plural-agent-api-openapi.yml
  format: yaml
  label: Plural Agent API
  slug: plural-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-agent-api-openapi.yml
- filename: plural-catalog-api-openapi.yml
  format: yaml
  label: Plural Catalog API
  slug: plural-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-catalog-api-openapi.yml
- filename: plural-cluster-api-openapi.yml
  format: yaml
  label: Plural Cluster API
  slug: plural-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-cluster-api-openapi.yml
- filename: plural-cluster-upgrade-api-openapi.yml
  format: yaml
  label: Plural Cluster Upgrade API
  slug: plural-cluster-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-cluster-upgrade-api-openapi.yml
- filename: plural-global-api-openapi.yml
  format: yaml
  label: Plural Global API
  slug: plural-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-global-api-openapi.yml
- filename: plural-pipelines-api-openapi.yml
  format: yaml
  label: Plural Pipelines API
  slug: plural-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-pipelines-api-openapi.yml
- filename: plural-prautomation-api-openapi.yml
  format: yaml
  label: Plural Prautomation API
  slug: plural-prautomation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-prautomation-api-openapi.yml
- filename: plural-projects-api-openapi.yml
  format: yaml
  label: Plural Projects API
  slug: plural-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-projects-api-openapi.yml
- filename: plural-pullrequest-api-openapi.yml
  format: yaml
  label: Plural Pullrequest API
  slug: plural-pullrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-pullrequest-api-openapi.yml
- filename: plural-repos-api-openapi.yml
  format: yaml
  label: Plural Repos API
  slug: plural-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-repos-api-openapi.yml
- filename: plural-scm-api-openapi.yml
  format: yaml
  label: Plural Scm API
  slug: plural-scm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-scm-api-openapi.yml
- filename: plural-sentinel-api-openapi.yml
  format: yaml
  label: Plural Sentinel API
  slug: plural-sentinel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-sentinel-api-openapi.yml
- filename: plural-service-accounts-api-openapi.yml
  format: yaml
  label: Plural Service Accounts API
  slug: plural-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-service-accounts-api-openapi.yml
- filename: plural-service-api-openapi.yml
  format: yaml
  label: Plural Service API
  slug: plural-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-service-api-openapi.yml
- filename: plural-stacks-api-openapi.yml
  format: yaml
  label: Plural Stacks API
  slug: plural-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-stacks-api-openapi.yml
- filename: plural-user-api-openapi.yml
  format: yaml
  label: Plural User API
  slug: plural-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-user-api-openapi.yml
- filename: plural-workbench-api-openapi.yml
  format: yaml
  label: Plural Workbench API
  slug: plural-workbench-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-workbench-api-openapi.yml
auth_types: []
description: The REST API and the GraphQL API are both authenticated with a Console access token sent as an Authorization Token header. Plural also signs JWTs (verified against the Console JWKS) when it calls customer MCP servers from Flows.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plural Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plural declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Plural
provider_slug: plural
scheme_count: 2
schemes:
- applies_to:
  - Plural REST API
  - Plural GraphQL API
  evidence: 'Create an access token (simple way is cmd + k → access tokens) Add an Authorization: Token <your-access-token> header.'
  format: Token <your-access-token>
  header: Authorization
  how_to_obtain: Create an access token in the Plural Console (cmd + k -> access tokens). Service accounts can mint tokens through CreateServiceAccountAccessToken.
  location: header
  name: Console access token
  type: apiKey
- applies_to:
  - customer MCP servers registered with Plural Flows
  evidence: Plural uses JSON Web Tokens (JWTs) for secure communication between the Plural platform and your MCP server.
  header: Authorization
  location: header
  name: Plural-signed JWT for MCP servers
  note: Outbound from Plural to a customer MCP server; the server verifies the token against https://{your-console-url}/.well-known/jwks.json. Not a way to call Plural's own APIs.
  type: http-bearer
slug: plural-authentication
source_filename: plural-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.plural.sh/api-reference/rest
source_yaml: "name: Plural authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.plural.sh/api-reference/rest\nsources:\n- https://docs.plural.sh/api-reference/rest\n- https://docs.plural.sh/api-reference/graphql\n- https://docs.plural.sh/getting-started/first-steps/cli-quickstart\n- https://docs.plural.sh/plural-features/flows/mcp-auth\ndocs: https://docs.plural.sh/api-reference/rest\ndescription: The REST API and the GraphQL API are both authenticated with a Console access token sent as an Authorization Token header. Plural also signs JWTs (verified against the Console JWKS) when it calls customer MCP servers from Flows.\nschemes:\n- type: apiKey\n  name: Console access token\n  location: header\n  header: Authorization\n  format: 'Token <your-access-token>'\n  applies_to: [Plural REST API, Plural GraphQL API]\n  evidence: 'Create an access token (simple way is cmd + k → access tokens) Add an Authorization: Token <your-access-token> header.'\n  how_to_obtain:\
  \ Create an access token in the Plural Console (cmd + k -> access tokens). Service accounts can mint tokens through CreateServiceAccountAccessToken.\n- type: http-bearer\n  name: Plural-signed JWT for MCP servers\n  location: header\n  header: Authorization\n  applies_to: [customer MCP servers registered with Plural Flows]\n  evidence: Plural uses JSON Web Tokens (JWTs) for secure communication between the Plural platform and your MCP server.\n  note: Outbound from Plural to a customer MCP server; the server verifies the token against https://{your-console-url}/.well-known/jwks.json. Not a way to call Plural's own APIs.\ncli:\n  env_vars: [PLURAL_CONSOLE_URL, PLURAL_CONSOLE_TOKEN]\n  config_file: ~/.plural/console.yml\n"
source_yaml_url: https://artifacts.apis.io/plural/authentication/plural-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Kubernetes
- DevOps
- Infrastructure as Code
- Continuous Deployment
- GitOps
- Platform Engineering
- AI Agents
- Fleet Management
---

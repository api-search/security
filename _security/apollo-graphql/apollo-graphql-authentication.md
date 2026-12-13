---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apollo-graphql-openapi-generated.yml
  format: yaml
  label: Apollo GraphQL API
  slug: apollo-graphql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-graphql/openapi/_ae-authored/apollo-graphql-openapi-generated.yml
auth_types: []
description: Authentication for Apollo GraphQL API Keys
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Apollo GraphQL Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apollo GraphQL declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Apollo GraphQL
provider_slug: apollo-graphql
scheme_count: 1
schemes:
- evidence: With a personal API key in the x-api-key header, your agent can
  header: x-api-key
  location: header
  name: API Key
  type: apiKey
slug: apollo-graphql-authentication
source_filename: apollo-graphql-authentication.yml
source_heading: Authentication Profile
source_url: https://www.apollographql.com/docs/graphos/platform/graphos-mcp-server/tools/api-keys
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.apollographql.com/docs/graphos/platform/graphos-mcp-server/tools/api-keys\nsources:\n- https://www.apollographql.com/docs/graphos/platform/graphos-mcp-server/tools/api-keys\n- https://www.apollographql.com/docs/graphos/platform/access-management/api-keys\n- https://www.apollographql.com/docs/graphos/platform/access-management/api-keys/graph-api-keys\n- https://www.apollographql.com/docs/graphos/platform/access-management/api-keys/variant-api-keys\ndescription: Authentication for Apollo GraphQL API Keys\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: With a personal API key in the x-api-key header, your agent can\n  location: header\n  header: x-api-key\nnote: No OAuth or other authentication schemes are documented on the provided pages.\ndocs: https://www.apollographql.com/docs/graphos/platform/graphos-mcp-server/tools/api-keys\n"
source_yaml_url: https://artifacts.apis.io/apollo-graphql/authentication/apollo-graphql-authentication.yml
summary_line: 1 scheme
tags:
- API Orchestration
- Clients
- Connectors
- Federation
- Graph
- GraphQL
- Router
- Schema Registry
- Supergraph
---

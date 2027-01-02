---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nohead-io-assets-api-openapi.yml
  format: yaml
  label: Nohead Assets API
  slug: nohead-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-assets-api-openapi.yml
- filename: nohead-io-audit-api-openapi.yml
  format: yaml
  label: Nohead Audit API
  slug: nohead-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-audit-api-openapi.yml
- filename: nohead-io-collections-api-openapi.yml
  format: yaml
  label: Nohead Collections API
  slug: nohead-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-collections-api-openapi.yml
- filename: nohead-io-deliveries-api-openapi.yml
  format: yaml
  label: Nohead Deliveries API
  slug: nohead-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-deliveries-api-openapi.yml
- filename: nohead-io-drafts-api-openapi.yml
  format: yaml
  label: Nohead Drafts API
  slug: nohead-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-drafts-api-openapi.yml
- filename: nohead-io-fields-api-openapi.yml
  format: yaml
  label: Nohead Fields API
  slug: nohead-io-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-fields-api-openapi.yml
- filename: nohead-io-migrations-api-openapi.yml
  format: yaml
  label: Nohead Migrations API
  slug: nohead-io-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-migrations-api-openapi.yml
- filename: nohead-io-organizations-api-openapi.yml
  format: yaml
  label: Nohead Organizations API
  slug: nohead-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-organizations-api-openapi.yml
- filename: nohead-io-projects-api-openapi.yml
  format: yaml
  label: Nohead Projects API
  slug: nohead-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-projects-api-openapi.yml
- filename: nohead-io-publishing-api-openapi.yml
  format: yaml
  label: Nohead Publishing API
  slug: nohead-io-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-publishing-api-openapi.yml
- filename: nohead-io-records-api-openapi.yml
  format: yaml
  label: Nohead Records API
  slug: nohead-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-records-api-openapi.yml
- filename: nohead-io-revisions-api-openapi.yml
  format: yaml
  label: Nohead Revisions API
  slug: nohead-io-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-revisions-api-openapi.yml
- filename: nohead-io-schema-changes-api-openapi.yml
  format: yaml
  label: Nohead Schema Changes API
  slug: nohead-io-schema-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-schema-changes-api-openapi.yml
- filename: nohead-io-search-api-openapi.yml
  format: yaml
  label: Nohead Search API
  slug: nohead-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-search-api-openapi.yml
- filename: nohead-io-system-api-openapi.yml
  format: yaml
  label: Nohead System API
  slug: nohead-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-system-api-openapi.yml
- filename: nohead-io-webhooks-api-openapi.yml
  format: yaml
  label: Nohead Webhooks API
  slug: nohead-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nohead Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Nohead secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Nohead
provider_slug: nohead-io
scheme_count: 2
schemes:
- description: 'Project-scoped API key, e.g. `nohead_sk_k7fz0a9c3m2q_<secret>`, or

    `nohead_pk_…` for a published-only key. Used by servers and CI.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/nohead-io-openapi.yml
  type: http
- description: 'An app a person connected (a chat app, an agent, the CLI): an OAuth

    access token for the API, acting as the person in the projects they

    chose, within their current role and the scopes they approved.

    Tokens for the MCP server work only there. A request may name one of

    its projects in a `Nohead-Project` header (`prj_…`), which keeps it

    to that project and resolves collections by slug there, as an AP'
  flows:
  - authorizationUrl: https://api.nohead.io/oauth/authorize
    flow: authorizationCode
    scopes: 7
    tokenUrl: https://api.nohead.io/oauth/token
  name: connection
  sources:
  - openapi/nohead-io-openapi.yml
  type: oauth2
slug: nohead-io-authentication
source_filename: nohead-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.nohead.io/guides/api-keys\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Project-scoped API key, e.g. `nohead_sk_k7fz0a9c3m2q_<secret>`, or\n\n    `nohead_pk_…` for a published-only key. Used by servers and CI.'\n  sources:\n  - openapi/nohead-io-openapi.yml\n- name: connection\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.nohead.io/oauth/authorize\n    tokenUrl: https://api.nohead.io/oauth/token\n    scopes: 7\n  description: 'An app a person connected (a chat app, an agent, the CLI): an OAuth\n\n    access token for the API, acting as the person in the projects they\n\n    chose, within their current role and the scopes they approved.\n\n    Tokens for the MCP server work only there. A request may name one of\n\n    its projects in a `Nohead-Project` header\
  \ (`prj_…`), which keeps it\n\n    to that project and resolves collections by slug there, as an AP'\n  sources:\n  - openapi/nohead-io-openapi.yml\ndocs: https://docs.nohead.io/guides/api-keys\nderived_from: openapi/nohead-io-openapi.yml\nnotes:\n- 'Every request carries a project API key as a bearer token (Authorization: Bearer nohead_pk_... / nohead_sk_...). A key belongs to one project and can do only what its scopes allow.'\n- 'Published records only is on by default for new keys: it hides unpublished and deleted records and history, allows only the read scopes, and is rate-limited per client IP address.'\n- Keys work until revoked unless an expiry of 30 days, 90 days or a year is chosen.\n- OAuth connections (chat apps, agents, the CLI) act as the person within their role; the authorization server at https://api.nohead.io publishes /.well-known/oauth-authorization-server and the MCP server\n  publishes RFC 9728 protected-resource metadata naming it. Clients may identify with a client\
  \ ID metadata document.\n- An optional Nohead-Project header (prj_...) scopes a connection's request to one project.\ndocs_also:\n- https://docs.nohead.io/guides/mcp#connect-by-signing-in\n"
source_yaml_url: https://artifacts.apis.io/nohead-io/authentication/nohead-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Headless CMS
- Content Management
- Structured Data
- MCP
- AI Agents
- Search
- Webhook
---

---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ddx-io-buildfarm-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Buildfarm API
  slug: ddx-io-buildfarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-buildfarm-api-openapi.yml
- filename: ddx-io-calendars-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Calendars API
  slug: ddx-io-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-calendars-api-openapi.yml
- filename: ddx-io-code-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Code API
  slug: ddx-io-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-code-api-openapi.yml
- filename: ddx-io-commitfest-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Commitfest API
  slug: ddx-io-commitfest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-commitfest-api-openapi.yml
- filename: ddx-io-community-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Community API
  slug: ddx-io-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-community-api-openapi.yml
- filename: ddx-io-feeds-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Feeds API
  slug: ddx-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-feeds-api-openapi.yml
- filename: ddx-io-git-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Git API
  slug: ddx-io-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-git-api-openapi.yml
- filename: ddx-io-inbox-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Inbox API
  slug: ddx-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-inbox-api-openapi.yml
- filename: ddx-io-mail-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Mail API
  slug: ddx-io-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-mail-api-openapi.yml
- filename: ddx-io-messages-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Messages API
  slug: ddx-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-messages-api-openapi.yml
- filename: ddx-io-ops-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Ops API
  slug: ddx-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-ops-api-openapi.yml
- filename: ddx-io-search-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Search API
  slug: ddx-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-search-api-openapi.yml
- filename: ddx-io-graph-ql-api-openapi.yml
  format: yaml
  label: DDX for PostgreSQL Graph QL API
  slug: ddx-io-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ddx-io/openapi/ddx-io-graph-ql-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: DDX for PostgreSQL Authentication
name_suffix: Authentication
oauth_flows: []
overview: DDX for PostgreSQL declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DDX for PostgreSQL
provider_slug: ddx-io
scheme_count: 1
schemes:
- description: '"Authentication: none. Public and read-only." (https://pg.ddx.io/how-to). "No accounts, passwords, sessions, or authentication tokens exist" (https://pg.ddx.io/security). MCP uses an Mcp-Session-Id header returned by initialize, which is session routing, not a credential.'
  name: anonymous
  type: none
slug: ddx-io-authentication
source_filename: ddx-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://pg.ddx.io/how-to\ndocs: https://pg.ddx.io/security\nsummary: No authentication. Every surface (REST, GraphQL, MCP, NNTP, IMAP, POP3, Git) is public and read-only; the OpenAPI declares no securitySchemes.\nschemes:\n- type: none\n  name: anonymous\n  description: '\"Authentication: none. Public and read-only.\" (https://pg.ddx.io/how-to). \"No accounts, passwords, sessions, or authentication tokens exist\" (https://pg.ddx.io/security). MCP uses an Mcp-Session-Id header returned by initialize, which is session routing, not a credential.'\n"
source_yaml_url: https://artifacts.apis.io/ddx-io/authentication/ddx-io-authentication.yml
summary_line: 1 scheme
tags:
- PostgreSQL
- Mailing Lists
- Archives
- Search
- MCP
- GraphQL
- Open Source
- Developer Tools
- Code Intelligence
- Database
---

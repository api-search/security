---
anonymous_access: false
api_key_in: []
api_specs:
- filename: golfdata-io-account-api-openapi.yml
  format: yaml
  label: golfdata.io Account API
  slug: golfdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-account-api-openapi.yml
- filename: golfdata-io-clubs-api-openapi.yml
  format: yaml
  label: golfdata.io Clubs API
  slug: golfdata-io-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-clubs-api-openapi.yml
- filename: golfdata-io-courses-api-openapi.yml
  format: yaml
  label: golfdata.io Courses API
  slug: golfdata-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-courses-api-openapi.yml
- filename: golfdata-io-download-api-openapi.yml
  format: yaml
  label: golfdata.io Download API
  slug: golfdata-io-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-download-api-openapi.yml
- filename: golfdata-io-feedback-api-openapi.yml
  format: yaml
  label: golfdata.io Feedback API
  slug: golfdata-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-feedback-api-openapi.yml
- filename: golfdata-io-meta-api-openapi.yml
  format: yaml
  label: golfdata.io Meta API
  slug: golfdata-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-meta-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: golfdata.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: golfdata.io secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: golfdata.io
provider_slug: golfdata-io
scheme_count: 2
schemes:
- description: 'Customer key in `Authorization: Bearer <key>`. Hosted service only. A key on a paid plan sees every country in the current release; a trial key sees the same, with a small number of course requests in all.'
  env_var_in_examples: GOLFDATA_KEY
  guidance: 'Docs: "Every request needs your key in the Authorization header as Bearer <key>. Keep the key on your server: do not put it in a web page or an app that people can download."'
  header: Authorization
  key_issuance: API key created on the account page; a free-trial key comes with a new account (email sign-up, no card, no password).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/golfdata-io-openapi.yml
  - https://golfdata.io/docs/
  type: http
- description: 'Sign-in with OAuth on the MCP server (added 2026-12-06): AI assistants connect with the user''s golfdata.io account. "A sign-in token from an assistant only works through the MCP server; the REST API is unchanged." An API key in Authorization: Bearer also works on the MCP server.'
  name: mcp-oauth
  scopes_documented: false
  sources:
  - https://golfdata.io/docs/mcp/
  - https://golfdata.io/docs/changelog/
  surface: MCP server only (https://mcp.golfdata.io/mcp)
  type: oauth2
slug: golfdata-io-authentication
source_filename: golfdata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://golfdata.io/docs/\ndocs: https://golfdata.io/docs/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Customer key in `Authorization: Bearer <key>`. Hosted service only. A key on\n    a paid plan sees every country in the current release; a trial key sees the same, with a\n    small number of course requests in all.'\n  header: Authorization\n  env_var_in_examples: GOLFDATA_KEY\n  key_issuance: API key created on the account page; a free-trial key comes with a new account (email sign-up, no card, no password).\n  guidance: 'Docs: \"Every request needs your key in the Authorization header as Bearer <key>. Keep the key on your server: do not put it in a web page or an app that people can download.\"'\n  sources:\n  - openapi/golfdata-io-openapi.yml\n  - https://golfdata.io/docs/\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP server only (https://mcp.golfdata.io/mcp)\n\
  \  description: 'Sign-in with OAuth on the MCP server (added 2026-12-06): AI assistants connect with the user''s golfdata.io account. \"A sign-in token from an assistant only works through the MCP server; the REST API is unchanged.\" An API key in Authorization: Bearer also works on the MCP server.'\n  scopes_documented: false\n  sources:\n  - https://golfdata.io/docs/mcp/\n  - https://golfdata.io/docs/changelog/\nunauthenticated:\n- https://api.golfdata.io/openapi.json (API description, per llms.txt)\n- https://api.golfdata.io/coverage (courses per country, per llms.txt)\n- Playground at https://golfdata.io/docs/playground/ answers from demo data without a key\n"
source_yaml_url: https://artifacts.apis.io/golfdata-io/authentication/golfdata-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Golf
- Golf Courses
- Sports
- Scorecards
- Course Rating
- GPS
- Geolocation
- CSV
- MCP
---

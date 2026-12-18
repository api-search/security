---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: curvenote-blocks-api-openapi.yml
  format: yaml
  label: Curvenote Blocks API
  slug: curvenote-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-blocks-api-openapi.yml
- filename: curvenote-comments-api-openapi.yml
  format: yaml
  label: Curvenote Comments API
  slug: curvenote-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-comments-api-openapi.yml
- filename: curvenote-drafts-api-openapi.yml
  format: yaml
  label: Curvenote Drafts API
  slug: curvenote-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-drafts-api-openapi.yml
- filename: curvenote-project-access-api-openapi.yml
  format: yaml
  label: Curvenote Project Access API
  slug: curvenote-project-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-project-access-api-openapi.yml
- filename: curvenote-projects-api-openapi.yml
  format: yaml
  label: Curvenote Projects API
  slug: curvenote-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-projects-api-openapi.yml
- filename: curvenote-users-api-openapi.yml
  format: yaml
  label: Curvenote Users API
  slug: curvenote-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-users-api-openapi.yml
- filename: curvenote-versions-api-openapi.yml
  format: yaml
  label: Curvenote Versions API
  slug: curvenote-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-versions-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Curvenote Authentication
name_suffix: Authentication
oauth_flows: []
overview: Curvenote secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Curvenote
provider_slug: curvenote
scheme_count: 1
schemes:
- description: 'Per the collection docs: an API token (JWT) generated in account settings is exchanged at POST /login for a session token, sent in the Authorization header.'
  in: header
  name: sessionToken
  parameter: Authorization
  sources:
  - openapi/curvenote-openapi.yml
  type: apiKey
slug: curvenote-authentication
source_filename: curvenote-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://documenter.getpostman.com/view/4954379/Szzj9dXS\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: sessionToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Per the collection docs: an API token (JWT) generated in account settings is exchanged at POST /login for\n    a session token, sent in the Authorization header.'\n  sources:\n  - openapi/curvenote-openapi.yml\ndocs: https://curvenote.com/docs/scms/account/api-tokens\nflow:\n  api_token: Created in SCMS Settings > API tokens (scms.curvenote.com/app/settings/tokens); shown once; named; expiry chosen,\n    \"Ninety days is the default.\"; revocable.\n  session_exchange: Your API key is a JSON Web Token ... add this {{token}} in an Authorization header; POST https://api.curvenote.com/login\n    returns a session token used in the Authorization header for later calls.\n  browser_cookie: UI \"open in API\" links\
  \ authenticate with a cookie of the same JWT form, valid only 24 hours, not for client\n    libraries.\n  public_content: the API for any public content on Curvenote does not require you to be authenticated.\n  env_var: CURVENOTE_TOKEN (CLI, CI/servers)\noauth: null\ndocs_also:\n- https://curvenote.com/docs/cli/authentication\n"
source_yaml_url: https://artifacts.apis.io/curvenote/authentication/curvenote-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Scientific Publishing
- Research
- Content Management
- Open Science
- Publishing Infrastructure
- Collaboration
---

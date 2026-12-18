---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Julia Computing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Julia Computing declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Julia Computing
provider_slug: juliacomputing-com
scheme_count: 2
schemes:
- description: Every Registrator and Registry Sync endpoint authenticates with a JuliaHub token sent as a bearer token; the token decides which JuliaHub user the call acts as.
  header: 'Authorization: Bearer <token>'
  name: bearerToken
  scheme: bearer
  token_types:
  - description: Created by a JuliaHub administrator under Admin → Token for a named subject and a user email, downloaded as token.toml; the id_token field is the bearer token. Valid for a year by default, not refreshed; one active token per subject; rotate by creating a token under a new subject and revoking the old one.
    lifetime: valid for a year by default
    name: long-term token
  - description: ID token of an interactive login (JULIAHUB_ID_TOKEN printed by jh auth env, or id_token in the auth.toml downloaded from account preferences). These tokens expire within hours.
    name: short-lived ID token
  type: http
- description: The jh CLI uses "OAuth2 device flow authentication with JWT token handling" for interactive login (jh auth login).
  flow: device_code
  name: cliDeviceFlow
  source: https://help.juliahub.com/juliahub/stable/tutorials/juliahub_cli/index.html
  type: oauth2
slug: juliacomputing-com-authentication
source_filename: juliacomputing-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource:\n- https://help.juliahub.com/juliahub/stable/registering/api.html\n- https://help.juliahub.com/juliahub/stable/registering/sync_api.html\n- https://help.juliahub.com/juliahub/stable/tutorials/customer_admin/api_access_control.html\ndocs: https://help.juliahub.com/juliahub/stable/registering/api.html#registrator-auth\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  description: Every Registrator and Registry Sync endpoint authenticates with a JuliaHub token sent as a bearer token; the token decides which JuliaHub user the call acts as.\n  token_types:\n  - name: long-term token\n    description: Created by a JuliaHub administrator under Admin → Token for a named subject and a user email, downloaded as token.toml; the id_token field is the bearer token. Valid for a year by default, not refreshed; one active token per subject; rotate by creating a token under a new subject\
  \ and revoking the old one.\n    lifetime: valid for a year by default\n  - name: short-lived ID token\n    description: ID token of an interactive login (JULIAHUB_ID_TOKEN printed by jh auth env, or id_token in the auth.toml downloaded from account preferences). These tokens expire within hours.\n- name: cliDeviceFlow\n  type: oauth2\n  flow: device_code\n  description: The jh CLI uses \"OAuth2 device flow authentication with JWT token handling\" for interactive login (jh auth login).\n  source: https://help.juliahub.com/juliahub/stable/tutorials/juliahub_cli/index.html\nauthorization:\n  model: API sets\n  description: Endpoints belong to API sets that administrators can restrict from Admin → API Access Control. The registration endpoints belong to the registrator.registration API set; the sync endpoints belong to the package.syncstatus API set, granted to all users by default. Registration additionally requires per-registry can_register permission and, for GitHub/GitLab/Bitbucket registries,\
  \ a connected Git provider authorization.\n  api_sets: [registrator.registration, package.syncstatus]\n"
source_yaml_url: https://artifacts.apis.io/juliacomputing-com/authentication/juliacomputing-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Julia
- Programming Languages
- Scientific Computing
- Modeling and Simulation
- Cloud Computing
- Pharmaceuticals
---

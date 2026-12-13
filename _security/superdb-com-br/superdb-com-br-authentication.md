---
anonymous_access: false
api_key_in: []
api_specs:
- filename: superdb-com-br-openapi-generated.yml
  format: yaml
  label: SuperDB API
  slug: superdb-com-br-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdb-com-br/openapi/_ae-authored/superdb-com-br-openapi-generated.yml
auth_types: []
description: SuperDB authentication supports OAuth2 login via Google, GitHub and Apple using the Authorization Code flow with PKCE.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SuperDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuperDB declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SuperDB
provider_slug: superdb-com-br
scheme_count: 1
schemes:
- evidence: Apple Sign In ... Apple é oferecido somente no modo gerenciado — a plataforma mantém o Services ID, o Team ID e a chave .p8 .
  flows:
  - authorization_code
  how_to_obtain: Enable the Apple provider in the SuperDB dashboard; credentials are managed by SuperDB in managed mode.
  name: Apple
  type: oauth2
slug: superdb-com-br-authentication
source_filename: superdb-com-br-authentication.yml
source_heading: Authentication Profile
source_url: https://superdb.com.br/docs/projeto/04-oauth-providers
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://superdb.com.br/docs/projeto/04-oauth-providers\nsources:\n- https://superdb.com.br/docs/projeto/04-oauth-providers\n- https://superdb.com.br/produto/auth\n- https://superdb.com.br/docs/sdk\n- https://superdb.com.br/docs/cli\ndescription: SuperDB authentication supports OAuth2 login via Google, GitHub and Apple using the Authorization Code flow with PKCE.\nschemes:\n- type: oauth2\n  name: Apple\n  evidence: Apple Sign In ... Apple é oferecido somente no modo gerenciado — a plataforma mantém o Services ID, o Team ID e a chave .p8 .\n  flows:\n  - authorization_code\n  how_to_obtain: Enable the Apple provider in the SuperDB dashboard; credentials are managed by SuperDB in managed mode.\ndocs: https://superdb.com.br/docs/projeto/04-oauth-providers\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/superdb-com-br/authentication/superdb-com-br-authentication.yml
summary_line: 1 scheme
tags:
- Backend-as-a-Service
- Brazil
- PostgreSQL
- Authentication
- Real-Time
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: "Noya's developer documentation at https://www.noya.io/docs is a JavaScript-rendered page that returns an empty shell to unauthenticated readers, so the only publicly readable authentication reference is the @noya-app/cli README on npm. That README establishes:\n  - `https://www.noya.io/api` is the API base URL (override via\n    `NOYA_API_URL`; the README also shows `https://staging.noya.io/api` as\n    an example staging base).\n  - Deploys and app operations are authenticated with a \"personal access\n    token\", passed as `--token <token>` on the CLI or via the environment\n    variable `NOYA_TOKEN`. A `noya login` subcommand stores the token in\n    the global Noya config.\nThe CLI README does not document how the token is sent on the wire (header, cookie, query), the format of the token, token lifetime, revocation, or any OAuth / OIDC flow. Where tokens are issued from inside the Noya workspace is not described in any publicly readable page.\n"
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Noya Software Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noya Software declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Noya Software
provider_slug: noya-software
scheme_count: 1
schemes:
- description: 'Personal access token used by the first-party `noya` CLI. Token is supplied via `--token <token>` or the `NOYA_TOKEN` environment variable; `noya login` stores it in the global Noya config.

    '
  evidence: https://www.npmjs.com/package/@noya-app/cli
  type: personal-access-token
slug: noya-software-authentication
source_filename: noya-software-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Noya Software authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.npmjs.com/package/@noya-app/cli\ndescription: >\n  Noya's developer documentation at https://www.noya.io/docs is a\n  JavaScript-rendered page that returns an empty shell to unauthenticated\n  readers, so the only publicly readable authentication reference is the\n  @noya-app/cli README on npm. That README establishes:\n    - `https://www.noya.io/api` is the API base URL (override via\n      `NOYA_API_URL`; the README also shows `https://staging.noya.io/api` as\n      an example staging base).\n    - Deploys and app operations are authenticated with a \"personal access\n      token\", passed as `--token <token>` on the CLI or via the environment\n      variable `NOYA_TOKEN`. A `noya login` subcommand stores the token in\n      the global Noya config.\n  The CLI README does not document how the token is sent on the wire (header,\n  cookie, query), the format of the token, token\
  \ lifetime, revocation, or any\n  OAuth / OIDC flow. Where tokens are issued from inside the Noya workspace is\n  not described in any publicly readable page.\nschemes:\n- type: personal-access-token\n  description: >\n    Personal access token used by the first-party `noya` CLI. Token is supplied\n    via `--token <token>` or the `NOYA_TOKEN` environment variable; `noya\n    login` stores it in the global Noya config.\n  evidence: https://www.npmjs.com/package/@noya-app/cli\nnote: >\n  No OAuth 2.0, OpenID Connect, API-key header, Basic auth or mTLS scheme is\n  documented on any public Noya page we can read.\n"
source_yaml_url: https://artifacts.apis.io/noya-software/authentication/noya-software-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Design Tools
- Collaboration
- Design Tokens
- Design Systems
- Creative Software
- Composable Apps
- Workspace
- Y Combinator
---

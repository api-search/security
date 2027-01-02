---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Subtrace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Subtrace declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Subtrace
provider_slug: subtrace
scheme_count: 2
schemes:
- description: Secret token used to authenticate with the Subtrace dashboard. Recommended but optional. Without this, each `subtrace run` invocation will generate a new, ephemeral dashboard URL.
  env_var: SUBTRACE_TOKEN
  evidence:
  - https://subtrace.dev/docs/env-vars
  - https://github.com/subtrace/subtrace/blob/master/rpc/rpc.go
  header: Authorization
  in: header
  name: SUBTRACE_TOKEN
  scheme: bearer
  type: http
- description: SAML and OIDC are listed as Scale and Enterprise plan features for dashboard sign-in.
  evidence:
  - https://subtrace.dev/pricing
  name: Dashboard SSO
  type: saml-oidc
slug: subtrace-authentication
source_filename: subtrace-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://subtrace.dev/docs/env-vars\ndocs: https://subtrace.dev/docs/env-vars\nnote: Subtrace documents no public HTTP API. The only credential it documents is the SUBTRACE_TOKEN the CLI uses to attach a traced process to a dashboard account. The open-source CLI (github.com/subtrace/subtrace rpc/rpc.go) sends it as an Authorization Bearer header to https://subtrace.dev/api/*; that transport detail is read from source, not from the docs.\nschemes:\n- name: SUBTRACE_TOKEN\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  env_var: SUBTRACE_TOKEN\n  description: Secret token used to authenticate with the Subtrace dashboard. Recommended but optional. Without this, each `subtrace run` invocation will generate a new, ephemeral dashboard URL.\n  evidence:\n  - https://subtrace.dev/docs/env-vars\n  - https://github.com/subtrace/subtrace/blob/master/rpc/rpc.go\n- name: Dashboard SSO\n  type: saml-oidc\n  description:\
  \ SAML and OIDC are listed as Scale and Enterprise plan features for dashboard sign-in.\n  evidence:\n  - https://subtrace.dev/pricing\ncaptured_credentials:\n  note: Separately from authenticating to Subtrace, the tracer redacts credentials it captures from your traffic by default (authCredentials redact|hash|keep, applied to Cookie, Set-Cookie and Authorization headers).\n  docs: https://subtrace.dev/docs/credentials\n"
source_yaml_url: https://artifacts.apis.io/subtrace/authentication/subtrace-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Observability
- Network Monitoring
- Debugging
- Developer Tools
- Open Source
- CLI
- HTTP
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vertciti-com-v2-committee-api-openapi.yml
  format: yaml
  label: vertciti v2 · committee API
  slug: wimse-http-signature-test-vectors
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-committee-api-openapi.yml
- filename: vertciti-com-v2-deals-api-openapi.yml
  format: yaml
  label: vertciti v2 · deals API
  slug: vertciti-com-v2-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-deals-api-openapi.yml
- filename: vertciti-com-v2-documents-api-openapi.yml
  format: yaml
  label: vertciti v2 · documents API
  slug: vertciti-com-v2-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-documents-api-openapi.yml
- filename: vertciti-com-v2-intake-exports-api-openapi.yml
  format: yaml
  label: vertciti v2 · intake & exports API
  slug: vertciti-com-v2-intake-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-intake-exports-api-openapi.yml
- filename: vertciti-com-v2-portfolio-api-openapi.yml
  format: yaml
  label: vertciti v2 · portfolio API
  slug: vertciti-com-v2-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-portfolio-api-openapi.yml
- filename: vertciti-com-v2-underwriting-api-openapi.yml
  format: yaml
  label: vertciti v2 · underwriting API
  slug: vertciti-com-v2-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-underwriting-api-openapi.yml
- filename: vertciti-com-v2-admin-api-openapi.yml
  format: yaml
  label: vertciti v2 · admin API
  slug: vertciti-com-v2-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertciti-com/openapi/vertciti-com-v2-admin-api-openapi.yml
auth_types:
- http
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: vertciti Authentication
name_suffix: Authentication
oauth_flows: []
overview: vertciti secures its APIs with http and openIdConnect across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: vertciti
provider_slug: vertciti-com
scheme_count: 2
schemes:
- description: 'Access token sent as Authorization: Bearer; the server does not read cookies for this path, stores only the sha256 of tokens, and issues tokens via the CLI `python -m app.core.security add-user` (printed once). Kept for scripts and emergency access.'
  evidence: https://raw.githubusercontent.com/HUIIIM/vertciti-dealdesk/main/docs/adr/0005-auth.md
  header: Authorization
  in: header
  name: bearerToken
  scheme: bearer
  type: http
- description: Web login via Google authorization code flow with PKCE (S256), id_token verified locally against JWKS (RS256); admission only when the email matches an existing active username; no public registration. Issues a server-side session cookie dd_session (HttpOnly, Secure, SameSite=Lax), revocable, 30-day sliding renewal; cookie-authenticated writes also check same-origin Origin.
  evidence: https://raw.githubusercontent.com/HUIIIM/vertciti-dealdesk/main/docs/adr/0005-auth.md
  name: googleLoginSession
  provider: Google
  type: openIdConnect
slug: vertciti-com-authentication
source_filename: vertciti-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/HUIIIM/vertciti-dealdesk/main/docs/adr/0005-auth.md\ndocs: https://raw.githubusercontent.com/HUIIIM/vertciti-dealdesk/main/docs/adr/0005-auth.md\napi: DealDesk API (self-hosted)\nnote: The DealDesk OpenAPI declares no securitySchemes; the auth profile below is read from the repo ADR 0005 and RUNBOOK.\n  Auth is off by default (DEALDESK_AUTH=off, single-user local tool) and is switched on for multi-user deployments. vertciti\n  runs no public API instance. The WIMSE test vectors and the verifier are offline artifacts with no authentication.\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'Access token sent as Authorization: Bearer; the server does not read cookies for this path, stores only the\n    sha256 of tokens, and issues tokens via the CLI `python -m app.core.security add-user` (printed once). Kept for scripts\n   \
  \ and emergency access.'\n  evidence: https://raw.githubusercontent.com/HUIIIM/vertciti-dealdesk/main/docs/adr/0005-auth.md\n- name: googleLoginSession\n  type: openIdConnect\n  provider: Google\n  description: Web login via Google authorization code flow with PKCE (S256), id_token verified locally against JWKS (RS256);\n    admission only when the email matches an existing active username; no public registration. Issues a server-side session\n    cookie dd_session (HttpOnly, Secure, SameSite=Lax), revocable, 30-day sliding renewal; cookie-authenticated writes also\n    check same-origin Origin.\n  evidence: https://raw.githubusercontent.com/HUIIIM/vertciti-dealdesk/main/docs/adr/0005-auth.md\nroles:\n- chairman\n- analyst\n- viewer\nunresolved: ADR 0005 lists SSO/OIDC for API tokens and token expiry/rotation as not done.\n"
source_yaml_url: https://artifacts.apis.io/vertciti-com/authentication/vertciti-com-authentication.yml
summary_line: http/openIdConnect · 2 schemes
tags:
- Company
- Agent Authorization
- WIMSE
- HTTP Message Signatures
- Test Vectors
- Verification
- Open Source
---

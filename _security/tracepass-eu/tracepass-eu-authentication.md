---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: tracepass-eu-openapi.yml
  format: yaml
  label: TracePass API
  slug: tracepass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracepass-eu/openapi/tracepass-eu-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: TracePass Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: TracePass secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: TracePass
provider_slug: tracepass-eu
scheme_count: 3
schemes:
- bearerFormat: opaque
  description: 'API-key Bearer token — the service-account method, best for

    server-to-server and ERP integrations. Mint at Developer →

    API keys in the dashboard. Keys carry the `tp_` prefix

    followed by an opaque random suffix, and are company-scoped

    (all-or-nothing — they bypass OAuth scope checks), except the

    access-grant routes, which need the key''s "May manage access

    grants" switch (off by default).'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/tracepass-eu-openapi.yml
  type: http
- description: 'OAuth 2.0 with PKCE — the user-authorized method, best for

    third-party apps and AI assistants that act on a user''s

    behalf. A user grants specific scopes on a consent screen;

    the resulting access token is limited to the intersection of

    the user''s dashboard role and the granted scopes. Register an

    app at Developer → OAuth Apps, or via Dynamic Client

    Registration (RFC 7591) at `/api/oauth/register`. '
  flows:
  - authorizationUrl: https://app.tracepass.eu/api/oauth/authorize
    flow: authorizationCode
    scopes: 10
    tokenUrl: https://app.tracepass.eu/api/oauth/token
  name: OAuth2
  sources:
  - openapi/tracepass-eu-openapi.yml
  type: oauth2
- description: 'Dashboard session cookie issued by `/api/auth/login`.

    Used only for the bulk JSON-LD tenant export, which is

    deliberately not exposed via API key.'
  in: cookie
  name: SessionCookie
  parameter: tp_session
  sources:
  - openapi/tracepass-eu-openapi.yml
  type: apiKey
slug: tracepass-eu-authentication
source_filename: tracepass-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/tracepass-eu-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: |-\n    API-key Bearer token — the service-account method, best for\n    server-to-server and ERP integrations. Mint at Developer →\n    API keys in the dashboard. Keys carry the `tp_` prefix\n    followed by an opaque random suffix, and are company-scoped\n    (all-or-nothing — they bypass OAuth scope checks), except the\n    access-grant routes, which need the key's \"May manage access\n    grants\" switch (off by default).\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.tracepass.eu/api/oauth/authorize\n    tokenUrl: https://app.tracepass.eu/api/oauth/token\n    scopes:\
  \ 10\n  description: \"OAuth 2.0 with PKCE — the user-authorized method, best for\\nthird-party apps\\\n    \\ and AI assistants that act on a user's\\nbehalf. A user grants specific scopes on a consent\\\n    \\ screen;\\nthe resulting access token is limited to the intersection of\\nthe user's dashboard\\\n    \\ role and the granted scopes. Register an\\napp at Developer → OAuth Apps, or via Dynamic\\\n    \\ Client\\nRegistration (RFC 7591) at `/api/oauth/register`. \"\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- name: SessionCookie\n  type: apiKey\n  in: cookie\n  parameter: tp_session\n  description: |-\n    Dashboard session cookie issued by `/api/auth/login`.\n    Used only for the bulk JSON-LD tenant export, which is\n    deliberately not exposed via API key.\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tracepass-eu/authentication/tracepass-eu-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Digital Product Passport
- EU-Regulation
- Sustainability
---

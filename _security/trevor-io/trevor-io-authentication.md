---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Trevor.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trevor.io declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Trevor.io
provider_slug: trevor-io
scheme_count: 3
schemes:
- applies_to:
  - POST https://app.trevor.io/embedded/auth
  format: 'Authorization: Bearer <API Key>'
  header: Authorization
  in: header
  name: embedApiKey
  obtained_from: Open a dashboard in Trevor, Share -> Embed dashboard -> Configure dashboard embed (requires Trevor admin on the datasource)
  scheme: bearer
  type: http
  usage: server-side only; the docs state the API key must not be used from front-end code
- description: Short-lived, single-use token on the nextUrl that gives the user access to the dashboard for expiresInSeconds seconds.
  in: query
  name: dashboardAccessCode
  parameter: access_code
  type: apiKey
- description: API key used to connect a Trevor account to Zapier, obtained via Saved Query > Share > Zapier tab > Get API Key.
  docs: https://guide.trevor.io/hc/en-us/articles/6200535341725-Connecting-to-Zapier
  name: zapierApiKey
  type: apiKey
slug: trevor-io-authentication
source_filename: trevor-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://guide.trevor.io/hc/en-us/articles/10596347337245-Embedded-dashboards-technical-documentation\ndocs: https://guide.trevor.io/hc/en-us/articles/10596347337245-Embedded-dashboards-technical-documentation\nsummary: >-\n  The Embedded Dashboards authorization call is authenticated with a per-datasource API key sent as an\n  HTTP Bearer token from the integrator's backend. Dashboard viewers are then admitted with a short-lived,\n  single-use access_code carried on the returned nextUrl. The Zapier integration uses a separate API key\n  obtained from a saved query's Share > Zapier tab.\nschemes:\n- name: embedApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <API Key>'\n  obtained_from: Open a dashboard in Trevor, Share -> Embed dashboard -> Configure dashboard embed (requires Trevor admin on the datasource)\n  usage: server-side only; the docs state the API key\
  \ must not be used from front-end code\n  applies_to:\n  - POST https://app.trevor.io/embedded/auth\n- name: dashboardAccessCode\n  type: apiKey\n  in: query\n  parameter: access_code\n  description: Short-lived, single-use token on the nextUrl that gives the user access to the dashboard for expiresInSeconds seconds.\n- name: zapierApiKey\n  type: apiKey\n  description: API key used to connect a Trevor account to Zapier, obtained via Saved Query > Share > Zapier tab > Get API Key.\n  docs: https://guide.trevor.io/hc/en-us/articles/6200535341725-Connecting-to-Zapier\n"
source_yaml_url: https://artifacts.apis.io/trevor-io/authentication/trevor-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Business Intelligence
- Analytics
- Dashboards
- Embedded Analytics
- SQL
- No-Code
- Data
---

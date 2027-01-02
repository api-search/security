---
anonymous_access: true
api_key_in: []
api_specs:
- filename: inferencepath-io-porin-openapi-generated.yml
  format: yaml
  label: Porin Verify API
  slug: porin-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferencepath-io/openapi/_ae-authored/inferencepath-io-porin-openapi-generated.yml
- filename: inferencepath-io-membrane-openapi-generated.yml
  format: yaml
  label: Membrane Developer API
  slug: membrane-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferencepath-io/openapi/_ae-authored/inferencepath-io-membrane-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: InferencePath Authentication
name_suffix: Authentication
oauth_flows: []
overview: InferencePath declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: InferencePath
provider_slug: inferencepath-io
scheme_count: 4
schemes:
- api: Porin Verify API
  credential: site secret key (sk_...), server-side only, environment variable PORIN_SECRET
  header: 'Authorization: Bearer <secret key>'
  obtain: https://porincheck.inferencepath.io/ (email sign-in link, no password) or the porin_create_site MCP tool
  public_key: site key (pk_...) placed in the widget data-sitekey attribute
  scheme: bearer
  source: https://inferencepath.io/docs/porin/llms-full.txt
  type: http
- api: Porin Verify API (siteverify)
  description: 'reCAPTCHA/hCaptcha-compatible siteverify: form-encoded secret and response fields'
  source: https://inferencepath.io/docs/porin/llms-full.txt
  type: form-secret
- api: Porin MCP Server
  description: Nothing to install and no keys needed; no sign-in for the remote server.
  source: https://inferencepath.io/docs/porin/mcp/
  type: none
- api: Membrane Developer API
  credential: Caller Key issued by the Membrane operator; must be authorized for the named Pathway
  header: 'Authorization: Bearer <key_id>.<secret>'
  scheme: bearer
  source: https://inferencepath.io/docs/api-reference/
  type: http
slug: inferencepath-io-authentication
source_filename: inferencepath-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: InferencePath authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://inferencepath.io/docs/porin/llms-full.txt ; https://inferencepath.io/docs/api-reference/\ndocs: https://inferencepath.io/docs/porin/verify/\nschemes:\n- api: Porin Verify API\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <secret key>'\n  credential: site secret key (sk_...), server-side only, environment variable PORIN_SECRET\n  public_key: site key (pk_...) placed in the widget data-sitekey attribute\n  obtain: https://porincheck.inferencepath.io/ (email sign-in link, no password) or the porin_create_site MCP tool\n  source: https://inferencepath.io/docs/porin/llms-full.txt\n- api: Porin Verify API (siteverify)\n  type: form-secret\n  description: 'reCAPTCHA/hCaptcha-compatible siteverify: form-encoded secret and response fields'\n  source: https://inferencepath.io/docs/porin/llms-full.txt\n- api: Porin MCP Server\n  type: none\n  description: Nothing to install\
  \ and no keys needed; no sign-in for the remote server.\n  source: https://inferencepath.io/docs/porin/mcp/\n- api: Membrane Developer API\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <key_id>.<secret>'\n  credential: Caller Key issued by the Membrane operator; must be authorized for the named Pathway\n  source: https://inferencepath.io/docs/api-reference/\n"
source_yaml_url: https://artifacts.apis.io/inferencepath-io/authentication/inferencepath-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Form Protection
- CAPTCHA
- Bot Detection
- AI Agents
- AI Gateway
- LLM
- MCP
- Security
- Self-Hosted
---

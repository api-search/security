---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quanticdata-io-data-api-api-openapi.yml
  format: yaml
  label: QuanticData Data API
  slug: quanticdata-io-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quanticdata-io/openapi/quanticdata-io-data-api-api-openapi.yml
- filename: quanticdata-io-meta-api-openapi.yml
  format: yaml
  label: QuanticData Meta API
  slug: quanticdata-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quanticdata-io/openapi/quanticdata-io-meta-api-openapi.yml
auth_types: []
description: QuanticData supports authentication via OAuth 2.1 and via API keys used as Bearer tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: QuanticData Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuanticData declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QuanticData
provider_slug: quanticdata-io
scheme_count: 2
schemes:
- authorize_url: https://app.quanticdata.io
  evidence: 'Sign‑in: OAuth 2.1 as defined by the MCP authorization spec, PKCE S256 required.'
  flows:
  - authorization_code
  how_to_obtain: Client registers itself dynamically (Dynamic Client Registration) and then follows the standard OAuth 2.1 authorization code flow with PKCE.
  name: OAuth 2.1
  type: oauth2
- evidence: The key travels in the Authorization header — not in the query string, where it would end up in access logs, browser history and referrer headers.
  header: Authorization
  how_to_obtain: Create a key on the QuanticData dashboard (API keys page) and copy the value that starts with "qd_live_".
  location: header
  name: API key
  type: http-bearer
slug: quanticdata-io-authentication
source_filename: quanticdata-io-authentication.yml
source_heading: Authentication Profile
source_url: https://quanticdata.io/blog/mcp-server-oauth/
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://quanticdata.io/blog/mcp-server-oauth/\nsources:\n- https://quanticdata.io/blog/mcp-server-oauth/\n- https://quanticdata.io/blog/how-to-create-a-serp-api-key/\n- https://quanticdata.io/blog/how-to-fix-407-proxy-authentication-required/\n- https://quanticdata.io/blog/how-to-use-an-api-key/\ndescription: QuanticData supports authentication via OAuth 2.1 and via API keys used as Bearer tokens.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Sign‑in: OAuth 2.1 as defined by the MCP authorization spec, PKCE S256 required.'\n  flows:\n  - authorization_code\n  authorize_url: https://app.quanticdata.io\n  how_to_obtain: Client registers itself dynamically (Dynamic Client Registration) and then follows the standard OAuth 2.1 authorization code\n    flow with PKCE.\n- type: http-bearer\n  name: API key\n  evidence: The key travels in the Authorization header — not in the\
  \ query string, where it would end up in access logs, browser history and referrer\n    headers.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on the QuanticData dashboard (API keys page) and copy the value that starts with \"qd_live_\".\ndocs: https://quanticdata.io/blog/mcp-server-oauth/\n"
source_yaml_url: https://artifacts.apis.io/quanticdata-io/authentication/quanticdata-io-authentication.yml
summary_line: 2 schemes
tags:
- Proxies
- Web Scraping
- Data API
- Ai Data
- Market Research
---

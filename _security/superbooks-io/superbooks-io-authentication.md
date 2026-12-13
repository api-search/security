---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for SuperBooks API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SuperBooks Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuperBooks declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SuperBooks
provider_slug: superbooks-io
scheme_count: 2
schemes:
- evidence: 'x-api-key is accepted as an alias, for clients that will not let you set an Authorization header: x-api-key : sb_your_api_key_here'
  header: x-api-key
  how_to_obtain: Mint a key in the SuperBooks app at Settings → Developer (app.superbooks.io/settings/developer).
  location: header
  name: API key (alias)
  type: apiKey
- authorize_url: https://app.superbooks.io/oauth/authorize
  evidence: If other teams sign in to your product, use OAuth. The server implements authorization code with PKCE, refresh tokens, dynamic client registration, and the discovery documents MCP clients look for.
  how_to_obtain: Register a client via dynamic client registration at https://app.superbooks.io/api/oauth/register, then run the authorization‑code flow with PKCE (code_challenge_method S256).
  name: OAuth
  scopes:
  - bank-accounts.read
  - bank-accounts.write
  - customers.read
  - customers.write
  - documents.read
  - documents.write
  - inbox.read
  - inbox.write
  - invoices.read
  - invoices.write
  - notifications.read
  - notifications.write
  - reports.read
  - search.read
  - tags.read
  - tags.write
  - teams.read
  - teams.write
  - tracker-entries.read
  - tracker-entries.write
  - tracker-projects.read
  - tracker-projects.write
  - transactions.read
  - transactions.write
  - users.read
  - users.write
  - apis.read
  - apis.all
  type: oauth2
slug: superbooks-io-authentication
source_filename: superbooks-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.superbooks.io/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.superbooks.io/authentication\nsources:\n- https://docs.superbooks.io/authentication\n- https://docs.superbooks.io/quickstart\n- https://docs.superbooks.io/agent-setup/prompt.md\n- https://docs.superbooks.io/agent-setup\ndescription: Authentication methods for SuperBooks API\nschemes:\n- type: apiKey\n  name: API key (alias)\n  evidence: 'x-api-key is accepted as an alias, for clients that will not let you set an Authorization header: x-api-key : sb_your_api_key_here'\n  location: header\n  header: x-api-key\n  how_to_obtain: Mint a key in the SuperBooks app at Settings → Developer (app.superbooks.io/settings/developer).\n- type: oauth2\n  name: OAuth\n  evidence: If other teams sign in to your product, use OAuth. The server implements authorization code with PKCE, refresh tokens, dynamic client\n    registration, and the discovery documents MCP clients look for.\n \
  \ authorize_url: https://app.superbooks.io/oauth/authorize\n  scopes:\n  - bank-accounts.read\n  - bank-accounts.write\n  - customers.read\n  - customers.write\n  - documents.read\n  - documents.write\n  - inbox.read\n  - inbox.write\n  - invoices.read\n  - invoices.write\n  - notifications.read\n  - notifications.write\n  - reports.read\n  - search.read\n  - tags.read\n  - tags.write\n  - teams.read\n  - teams.write\n  - tracker-entries.read\n  - tracker-entries.write\n  - tracker-projects.read\n  - tracker-projects.write\n  - transactions.read\n  - transactions.write\n  - users.read\n  - users.write\n  - apis.read\n  - apis.all\n  how_to_obtain: Register a client via dynamic client registration at https://app.superbooks.io/api/oauth/register, then run the authorization‑code\n    flow with PKCE (code_challenge_method S256).\ndocs: https://docs.superbooks.io/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/superbooks-io/authentication/superbooks-io-authentication.yml
summary_line: 2 schemes
tags:
- Bookkeeping
- Accounting Software
- Small Business
- Bank Integration
---

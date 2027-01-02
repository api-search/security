---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trata declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trata
provider_slug: trata
scheme_count: 1
schemes:
- applies_to: https://api.trata.com/mcp
  authorization_servers:
  - https://hnzadlwweggjtwvbvqia.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  docs_quote: The first time your client calls Trata, you'll be redirected to a one-time OAuth sign-in with your Trata account.
  evidence: GET https://api.trata.com/.well-known/oauth-protected-resource/mcp -> 200; anonymous POST to the MCP endpoint -> 401 with WWW-Authenticate Bearer resource_metadata.
  name: TrataOAuth
  scopes:
  - email
  type: oauth2
slug: trata-authentication
source_filename: trata-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.trata.com/mcp\n- https://api.trata.com/.well-known/oauth-protected-resource/mcp\ndocs: https://www.trata.com/mcp\nsummary: The only documented programmatic surface (Trata MCP) uses OAuth 2.0 bearer tokens obtained through a one-time sign-in with a Trata account; the protected-resource metadata names a Supabase Auth\n  authorization server and the email scope. No API keys are documented.\nschemes:\n- name: TrataOAuth\n  type: oauth2\n  applies_to: https://api.trata.com/mcp\n  bearer_methods_supported:\n  - header\n  authorization_servers:\n  - https://hnzadlwweggjtwvbvqia.supabase.co/auth/v1\n  scopes:\n  - email\n  evidence: GET https://api.trata.com/.well-known/oauth-protected-resource/mcp -> 200; anonymous POST to the MCP endpoint -> 401 with WWW-Authenticate Bearer resource_metadata.\n  docs_quote: The first time your client calls Trata, you'll be redirected to a one-time OAuth sign-in with your Trata account.\n"
source_yaml_url: https://artifacts.apis.io/trata/authentication/trata-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Investment Research
- Financial Services
- Hedge Funds
- Expert Networks
- Transcripts
- MCP
- Artificial Intelligence
---

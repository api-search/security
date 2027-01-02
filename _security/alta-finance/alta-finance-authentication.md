---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Alta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alta declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Alta
provider_slug: alta-finance
scheme_count: 1
schemes:
- description: Server-side API key held by the @altaxyz/alta-api client; location and header name not publicly documented.
  evidence: https://registry.npmjs.org/@altaxyz/alta-api
  type: apiKey
slug: alta-finance-authentication
source_filename: alta-finance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://registry.npmjs.org/@altaxyz/alta-api\nsummary: 'The only public statement on Alta API authentication is the @altaxyz/alta-api package description: \"Server SDK for the Alta API: the client and the zod schemas of the v0 wire contract. Keep it on your server; it holds your API key.\" Header name, key format and any OAuth support are documented only behind the access code at docs.alta.finance. Testnet RPC access uses a per-user endpoint id in the URL, issued by the testnet console.'\ndocs: https://docs.alta.finance/\nschemes:\n- type: apiKey\n  description: Server-side API key held by the @altaxyz/alta-api client; location and header name not publicly documented.\n  evidence: https://registry.npmjs.org/@altaxyz/alta-api\n"
source_yaml_url: https://artifacts.apis.io/alta-finance/authentication/alta-finance-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Blockchain
- Tokenization
- Payments
- Cross-Border Payments
- Foreign Exchange
- Treasury Management
- Compliance
- Fintech
---

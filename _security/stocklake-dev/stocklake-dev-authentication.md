---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods as published on Stocklake documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stocklake Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stocklake declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stocklake
provider_slug: stocklake-dev
scheme_count: 1
schemes:
- authorize_url: https://api.stocklake.dev/mcp/auth
  evidence: OAuth sign-in works with any supporting client - no key needed, works with Claude today, and with more providers as they add support.
  header: Authorization
  how_to_obtain: Sign in with an emailed link or 6‑digit code; the OAuth flow returns a bearer token to use in the Authorization header.
  location: header
  name: OAuth 2.1
  type: oauth2
slug: stocklake-dev-authentication
source_filename: stocklake-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://www.stocklake.dev/blog/free-stock-market-api-no-key.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.stocklake.dev/blog/free-stock-market-api-no-key.md\nsources:\n- https://www.stocklake.dev/blog/free-stock-market-api-no-key.md\n- https://www.stocklake.dev/docs\ndescription: Authentication methods as published on Stocklake documentation.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth sign-in works with any supporting client - no key needed, works with Claude today, and with more providers as they add support.\n  location: header\n  header: Authorization\n  authorize_url: https://api.stocklake.dev/mcp/auth\n  how_to_obtain: Sign in with an emailed link or 6‑digit code; the OAuth flow returns a bearer token to use in the Authorization header.\ndocs: https://www.stocklake.dev/blog/free-stock-market-api-no-key.md\n"
source_yaml_url: https://artifacts.apis.io/stocklake-dev/authentication/stocklake-dev-authentication.yml
summary_line: 1 scheme
tags:
- Stock Data
- AI Agents
- Financial Data API
- Insider Transactions
- Forensic Accounting
- Market Research
---

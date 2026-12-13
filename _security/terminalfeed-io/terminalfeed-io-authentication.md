---
anonymous_access: false
api_key_in: []
api_specs:
- filename: terminalfeed-io-openapi-generated.yml
  format: yaml
  label: TerminalFeed API
  slug: terminalfeed-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminalfeed-io/openapi/_ae-authored/terminalfeed-io-openapi-generated.yml
auth_types: []
description: Authentication schemes for TerminalFeed as described on the provided pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TerminalFeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: TerminalFeed declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TerminalFeed
provider_slug: terminalfeed-io
scheme_count: 1
schemes:
- evidence: The cleanest pattern in 2026 is bearer-token authentication on the HTTP endpoint, with the token coupled to a credit balance.
  header: Authorization
  how_to_obtain: The token is a long random string the user gets when they buy credits.
  location: header
  name: Bearer token
  type: http-bearer
slug: terminalfeed-io-authentication
source_filename: terminalfeed-io-authentication.yml
source_heading: Authentication Profile
source_url: https://terminalfeed.io/glossary/oauth
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://terminalfeed.io/glossary/oauth\nsources:\n- https://terminalfeed.io/glossary/oauth\n- https://terminalfeed.io/glossary/two-factor-authentication\n- https://terminalfeed.io/glossary/token\n- https://terminalfeed.io/blog/mcp-server-quickstart-2026\ndescription: Authentication schemes for TerminalFeed as described on the provided pages.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: The cleanest pattern in 2026 is bearer-token authentication on the HTTP endpoint, with the token coupled to a credit balance.\n  location: header\n  header: Authorization\n  how_to_obtain: The token is a long random string the user gets when they buy credits.\nnote: No OAuth, API key, or other authentication schemes are mentioned on the referenced pages.\ndocs: https://terminalfeed.io/glossary/oauth\n"
source_yaml_url: https://artifacts.apis.io/terminalfeed-io/authentication/terminalfeed-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Cryptocurrency
- Data
- Dashboards
---

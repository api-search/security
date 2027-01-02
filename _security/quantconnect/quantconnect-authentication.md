---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for QuantConnect API uses a custom HTTP Basic scheme with a hashed token and a required Timestamp header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: QuantConnect Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuantConnect declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QuantConnect
provider_slug: quantconnect
scheme_count: 2
schemes:
- evidence: You can make authenticated REST requests to the QuantConnect API with your User Id and API Token.
  header: Authorization
  how_to_obtain: Request Email With Token and Your User‑Id for API Requests via the Account page; the email contains your User‑Id and API token.
  location: header
  name: Basic
  type: http-basic
- evidence: The `/authenticate` API does not require any information, but just an authenticated hash in the header.
  header: Timestamp
  how_to_obtain: Generated per request as the current Unix time (seconds since epoch).
  location: header
  name: Timestamp
  type: other
slug: quantconnect-authentication
source_filename: quantconnect-authentication.yml
source_heading: Authentication Profile
source_url: https://www.quantconnect.com/docs/v2/cloud-platform/api-reference/authentication.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.quantconnect.com/docs/v2/cloud-platform/api-reference/authentication.md\nsources:\n- https://www.quantconnect.com/docs/v2/cloud-platform/api-reference/authentication.md\n- https://www.quantconnect.com/docs/v2/local-platform/development-environment/authentication.md\n- https://www.quantconnect.com/docs/v2/lean-cli/initialization/authentication.md\n- https://www.quantconnect.com/docs/v2/lean-cli/initialization/authentication\ndescription: Authentication for QuantConnect API uses a custom HTTP Basic scheme with a hashed token and a required Timestamp header.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: You can make authenticated REST requests to the QuantConnect API with your User Id and API Token.\n  location: header\n  header: Authorization\n  how_to_obtain: Request Email With Token and Your User‑Id for API Requests via the Account page; the email contains\
  \ your User‑Id and API token.\n- type: other\n  name: Timestamp\n  evidence: The `/authenticate` API does not require any information, but just an authenticated hash in the header.\n  location: header\n  header: Timestamp\n  how_to_obtain: Generated per request as the current Unix time (seconds since epoch).\nnote: No OAuth2 flows, API‑key query parameters, JWT, HMAC, or mTLS schemes are documented on the provided pages.\ndocs: https://www.quantconnect.com/docs/v2/cloud-platform/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/quantconnect/authentication/quantconnect-authentication.yml
summary_line: 2 schemes
tags:
- Algorithmic Trading
- Data Platform
- Backtesting
- Live Trading
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: theartillerist-com-commission-quotes-api-openapi.yml
  format: yaml
  label: The Artillerist Commission Quotes API
  slug: theartillerist-com-commission-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theartillerist-com/openapi/theartillerist-com-commission-quotes-api-openapi.yml
auth_types: []
description: Authentication uses the x402 v2 exact payment scheme. Clients first request the resource without a payment header, receive a 402 response with a PAYMENT-REQUIRED challenge, sign the challenge with an x402‑compatible Base wallet, and then retry the request including the signature in the PAYMENT‑SIGNATURE header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: The Artillerist Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Artillerist declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: The Artillerist
provider_slug: theartillerist-com
scheme_count: 1
schemes:
- evidence: Sign the selected requirement with an x402 v2‑compatible Base wallet.
  header: PAYMENT-SIGNATURE
  how_to_obtain: Obtain a Base mainnet wallet (eip155:8453) with USDC, then use the wallet to sign the x402 challenge returned in the PAYMENT-REQUIRED header.
  location: header
  name: x402 exact
  type: other
slug: theartillerist-com-authentication
source_filename: theartillerist-com-authentication.yml
source_heading: Authentication Profile
source_url: https://theartillerist.com/x402-quickstart
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://theartillerist.com/x402-quickstart\nsources:\n- https://theartillerist.com/x402-quickstart\n- https://theartillerist.com/x402-quickstart.json\ndescription: Authentication uses the x402 v2 exact payment scheme. Clients first request the resource without a payment header, receive a 402\n  response with a PAYMENT-REQUIRED challenge, sign the challenge with an x402‑compatible Base wallet, and then retry the request including the\n  signature in the PAYMENT‑SIGNATURE header.\nschemes:\n- type: other\n  name: x402 exact\n  evidence: Sign the selected requirement with an x402 v2‑compatible Base wallet.\n  location: header\n  header: PAYMENT-SIGNATURE\n  how_to_obtain: Obtain a Base mainnet wallet (eip155:8453) with USDC, then use the wallet to sign the x402 challenge returned in the PAYMENT-REQUIRED\n    header.\nnote: The protocol also defines challenge, receipt, and recovery\
  \ headers (PAYMENT-REQUIRED, PAYMENT-RESPONSE, X-X402-Recovered) but the only credential\n  the client sends is the PAYMENT‑SIGNATURE header.\ndocs: https://theartillerist.com/x402-quickstart\n"
source_yaml_url: https://artifacts.apis.io/theartillerist-com/authentication/theartillerist-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Art
- Publication
- Guides
- Artists
---

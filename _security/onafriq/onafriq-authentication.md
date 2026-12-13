---
anonymous_access: false
api_key_in: []
api_specs:
- filename: onafriq-openapi-generated.yml
  format: yaml
  label: Onafriq API
  slug: onafriq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onafriq/openapi/_ae-authored/onafriq-openapi-generated.yml
auth_types: []
description: Message signing authentication using custom headers
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Onafriq Authentication
name_suffix: Authentication
oauth_flows: []
overview: Onafriq declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Onafriq
provider_slug: onafriq
scheme_count: 1
schemes:
- evidence: 'All signed requests must include the following headers:'
  header: programId, X-Timestamp, X-Signature, X-Nonce, X-KID
  how_to_obtain: Share public key with Onafriq during onboarding via Onafriq Home.
  location: header
  name: Message Signing
  type: other
slug: onafriq-authentication
source_filename: onafriq-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.onafriq.com/docs/card-issuance/s0wda2suhdded-message-signing-and-verification
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.onafriq.com/docs/card-issuance/s0wda2suhdded-message-signing-and-verification\nsources:\n- https://developers.onafriq.com/docs/card-issuance/s0wda2suhdded-message-signing-and-verification\n- https://developers.onafriq.com/docs/card-issuance/2eo9mjsimxg5f-card-credentials\n- https://developers.onafriq.com/docs/card-issuance/o4s4drespbv5l-overview\ndescription: Message signing authentication using custom headers\nschemes:\n- type: other\n  name: Message Signing\n  evidence: 'All signed requests must include the following headers:'\n  location: header\n  header: programId, X-Timestamp, X-Signature, X-Nonce, X-KID\n  how_to_obtain: Share public key with Onafriq during onboarding via Onafriq Home.\ndocs: https://developers.onafriq.com/docs/card-issuance/s0wda2suhdded-message-signing-and-verification\n"
source_yaml_url: https://artifacts.apis.io/onafriq/authentication/onafriq-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Mobile Money
- Remittances
- Cross-Border Payments
- Disbursements
- Payouts
- Collection
- Bank Transfers
- Card Issuance
- Agent Banking
- Treasury
- Foreign Exchange
- Webhook
- Africa
- Fintech
- Financial Services
- MFS Africa
- Onafriq
- Baxi
---

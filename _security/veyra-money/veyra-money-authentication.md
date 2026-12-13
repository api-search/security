---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication is performed by having the user sign blockchain transactions with their wallet.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Veyra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veyra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Veyra
provider_slug: veyra-money
scheme_count: 1
schemes:
- evidence: Veyra builds the approve or revoke transaction; your wallet signs and submits it.
  name: wallet signature
  type: other
slug: veyra-money-authentication
source_filename: veyra-money-authentication.yml
source_heading: Authentication Profile
source_url: https://veyra.money/guides/is-it-safe-to-approve-a-token-allowance-for-an-agent
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://veyra.money/guides/is-it-safe-to-approve-a-token-allowance-for-an-agent\nsources:\n- https://veyra.money/guides/is-it-safe-to-approve-a-token-allowance-for-an-agent\n- https://veyra.money/glossary/token-allowance\n- https://veyra.money/glossary/shared-payment-token\ndescription: Authentication is performed by having the user sign blockchain transactions with their wallet.\nschemes:\n- type: other\n  name: wallet signature\n  evidence: Veyra builds the approve or revoke transaction; your wallet signs and submits it.\ndocs: https://veyra.money/guides/is-it-safe-to-approve-a-token-allowance-for-an-agent\n"
source_yaml_url: https://artifacts.apis.io/veyra-money/authentication/veyra-money-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- AI Agents
- Spend Limits
---

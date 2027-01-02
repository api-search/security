---
anonymous_access: false
api_key_in: []
api_specs:
- filename: driftprotocol-openapi-generated.yml
  format: yaml
  label: Driftprotocol API
  slug: driftprotocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/driftprotocol/openapi/_ae-authored/driftprotocol-openapi-generated.yml
auth_types: []
description: Clients authenticate by using a Solana keypair that signs transactions. The wallet (private key) is loaded from a file and used to sign all on‑chain requests.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Driftprotocol Authentication
name_suffix: Authentication
oauth_flows: []
overview: Driftprotocol declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Driftprotocol
provider_slug: driftprotocol
scheme_count: 1
schemes:
- evidence: 'To interact with Solana you need a keypair: a public key and a private key. The private key signs transactions and should be kept secure.'
  how_to_obtain: Generate a keypair with the Solana CLI (`solana-keygen new`) and set `ANCHOR_WALLET` to the file path, then load it in code with `loadKeypair` and wrap it in `new Wallet(...)`.
  name: Solana wallet keypair
  type: other
slug: driftprotocol-authentication
source_filename: driftprotocol-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.velocity.exchange/developers/market-makers/quickstart.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.velocity.exchange/developers/market-makers/quickstart.md\nsources:\n- https://docs.velocity.exchange/developers/market-makers/quickstart.md\n- https://docs.velocity.exchange/developers/velocity-rs/setup.md\n- https://docs.velocity.exchange/developers/velocity-sdk/setup.md\n- https://docs.velocity.exchange/protocol/getting-started/delegated-accounts.md\ndescription: Clients authenticate by using a Solana keypair that signs transactions. The wallet (private key) is loaded from a file and used to\n  sign all on‑chain requests.\nschemes:\n- type: other\n  name: Solana wallet keypair\n  evidence: 'To interact with Solana you need a keypair: a public key and a private key. The private key signs transactions and should be kept\n    secure.'\n  how_to_obtain: Generate a keypair with the Solana CLI (`solana-keygen new`) and set `ANCHOR_WALLET` to the file path, then load it\
  \ in code with\n    `loadKeypair` and wrap it in `new Wallet(...)`.\nnote: No OAuth2, API‑key, HTTP‑basic, or bearer token schemes are described in the provided documentation.\ndocs: https://docs.velocity.exchange/developers/market-makers/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/driftprotocol/authentication/driftprotocol-authentication.yml
summary_line: 1 scheme
tags:
- Leverage Trading
- Solana
---

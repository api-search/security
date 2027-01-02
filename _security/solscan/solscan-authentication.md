---
anonymous_access: false
api_key_in: []
api_specs:
- filename: solscan-account-api-openapi.yml
  format: yaml
  label: Solscan Account API
  slug: solscan-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-account-api-openapi.yml
- filename: solscan-block-api-openapi.yml
  format: yaml
  label: Solscan Block API
  slug: solscan-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-block-api-openapi.yml
- filename: solscan-nft-api-openapi.yml
  format: yaml
  label: Solscan NFT API
  slug: solscan-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-nft-api-openapi.yml
- filename: solscan-token-api-openapi.yml
  format: yaml
  label: Solscan Token API
  slug: solscan-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-token-api-openapi.yml
- filename: solscan-transaction-api-openapi.yml
  format: yaml
  label: Solscan Transaction API
  slug: solscan-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-transaction-api-openapi.yml
auth_types: []
description: Solscan Pro API uses a simple API key passed in a custom header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Solscan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Solscan declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Solscan
provider_slug: solscan
scheme_count: 1
schemes:
- evidence: Send it in the `token` header.
  header: token
  how_to_obtain: Generate your own unique Solscan API key through the Solscan Account page (API Management → Generate Key).
  location: header
  name: token
  type: apiKey
slug: solscan-authentication
source_filename: solscan-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.solscan.io/solscan-api/how-to-generate-your-solscan-pro-api-key.md
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.solscan.io/solscan-api/how-to-generate-your-solscan-pro-api-key.md\nsources:\n- https://docs.solscan.io/solscan-api/how-to-generate-your-solscan-pro-api-key.md\n- https://pro-api.solscan.io/pro-api-docs/v2.0/docs/how_to_generate_your_api_key\n- https://docs.solscan.io/browsing-the-site/token-page.md\n- https://docs.solscan.io/transaction-details/account/asset-management-token-holdings.md\ndescription: Solscan Pro API uses a simple API key passed in a custom header.\nschemes:\n- type: apiKey\n  name: token\n  evidence: Send it in the `token` header.\n  location: header\n  header: token\n  how_to_obtain: Generate your own unique Solscan API key through the Solscan Account page (API Management → Generate Key).\nnote: No OAuth2, http‑basic, bearer, JWT, HMAC, or mTLS schemes are documented.\ndocs: https://docs.solscan.io/solscan-api/how-to-generate-your-solscan-pro-api-key.md\n"
source_yaml_url: https://artifacts.apis.io/solscan/authentication/solscan-authentication.yml
summary_line: 1 scheme
tags:
- Web3
- Solana
- Explorer
- Onchain
- Tokens
- NFT
---

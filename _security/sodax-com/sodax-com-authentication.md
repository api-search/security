---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sodax-com-openapi-generated.yml
  format: yaml
  label: sodax-com API
  slug: sodax-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sodax-com/openapi/_ae-authored/sodax-com-openapi-generated.yml
auth_types: []
description: SODAX API authentication uses an API key sent in the request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: sodax-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: sodax-com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: sodax-com
provider_slug: sodax-com
scheme_count: 1
schemes:
- evidence: The key goes in an `x-api-key` request header.
  header: x-api-key
  how_to_obtain: Create the key in the partner portal (API keys panel) and copy the full secret.
  location: header
  name: API key
  type: apiKey
slug: sodax-com-authentication
source_filename: sodax-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sodax.com/developers/how-to/api-keys.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sodax.com/developers/how-to/api-keys.md\nsources:\n- https://docs.sodax.com/developers/how-to/api-keys.md\n- https://docs.sodax.com/developers/how-to/api-key-good-practices.md\n- https://docs.sodax.com/developers/how-to/api-key-good-practices\n- https://docs.sodax.com/developers/how-to/api-keys\ndescription: SODAX API authentication uses an API key sent in the request header.\nschemes:\n- type: apiKey\n  name: API key\n  evidence: The key goes in an `x-api-key` request header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create the key in the partner portal (API keys panel) and copy the full secret.\nnote: No OAuth or other authentication schemes are documented.\ndocs: https://docs.sodax.com/developers/how-to/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/sodax-com/authentication/sodax-com-authentication.yml
summary_line: 1 scheme
tags:
- DeFi
- Cross-Chain
- Liquidity
- Trading
- Lending
- Wallets
---

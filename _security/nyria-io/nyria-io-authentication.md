---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nyria-io-openapi-generated.yml
  format: yaml
  label: Nyria API
  slug: nyria-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/_ae-authored/nyria-io-openapi-generated.yml
auth_types: []
description: Authentication methods as described on Nyria documentation pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Nyria Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nyria declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Nyria
provider_slug: nyria-io
scheme_count: 3
schemes:
- evidence: You sign in to Schwab as usual and grant Nyria access on Schwab's own authorization screen.
  name: Schwab OAuth
  type: oauth2
- evidence: Nyria needs Query Funds, Query Open Orders and Trades, Query Closed Orders and Trades, Modify Orders and Cancel or Close Orders.
  how_to_obtain: Create API key in Kraken settings, enable the listed permissions, and copy the API key and private key.
  name: Kraken API Key
  type: apiKey
- evidence: Create a system-generated key in Binance.US API Management. Keep Read on, turn on Spot Trading and leave Withdrawals off.
  how_to_obtain: Create a system‑generated key in Binance.US API Management, enable Read and Spot Trading, then copy the key and secret.
  name: Binance.US API Key
  type: apiKey
slug: nyria-io-authentication
source_filename: nyria-io-authentication.yml
source_heading: Authentication Profile
source_url: https://nyria.io/guides/schwab-automated-trading-alerts
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://nyria.io/guides/schwab-automated-trading-alerts\nsources:\n- https://nyria.io/guides/schwab-automated-trading-alerts\n- https://nyria.io/guides/nyria-kraken-api-key-permissions\n- https://nyria.io/guides/nyria-my-funded-perps-api-key\n- https://nyria.io/guides/nyria-binance-us-api-key\ndescription: Authentication methods as described on Nyria documentation pages.\nschemes:\n- type: oauth2\n  name: Schwab OAuth\n  evidence: You sign in to Schwab as usual and grant Nyria access on Schwab's own authorization screen.\n- type: apiKey\n  name: Kraken API Key\n  evidence: Nyria needs Query Funds, Query Open Orders and Trades, Query Closed Orders and Trades, Modify Orders and Cancel or Close Orders.\n  how_to_obtain: Create API key in Kraken settings, enable the listed permissions, and copy the API key and private key.\n- type: apiKey\n  name: Binance.US API Key\n  evidence: Create\
  \ a system-generated key in Binance.US API Management. Keep Read on, turn on Spot Trading and leave Withdrawals off.\n  how_to_obtain: Create a system‑generated key in Binance.US API Management, enable Read and Spot Trading, then copy the key and secret.\ndocs: https://nyria.io/guides/schwab-automated-trading-alerts\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/nyria-io/authentication/nyria-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Trading
- Automation
- Alerts
- Brokerage
---

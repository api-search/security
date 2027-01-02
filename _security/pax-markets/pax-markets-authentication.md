---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pax-markets-accountservice-api-openapi.yml
  format: yaml
  label: PAX Markets Account Service API
  slug: pax-markets-accountservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-accountservice-api-openapi.yml
- filename: pax-markets-compatibilityorderservice-api-openapi.yml
  format: yaml
  label: PAX Markets Compatibility Order Service API
  slug: pax-markets-compatibilityorderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-compatibilityorderservice-api-openapi.yml
- filename: pax-markets-lambda-api-openapi.yml
  format: yaml
  label: PAX Markets Lambda API
  slug: pax-markets-lambda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-lambda-api-openapi.yml
- filename: pax-markets-moneyservice-api-openapi.yml
  format: yaml
  label: PAX Markets Money Service API
  slug: pax-markets-moneyservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-moneyservice-api-openapi.yml
- filename: pax-markets-orderservice-api-openapi.yml
  format: yaml
  label: PAX Markets Order Service API
  slug: pax-markets-orderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-orderservice-api-openapi.yml
- filename: pax-markets-metadata-service-api-openapi.yml
  format: yaml
  label: PAX Markets Metadata Service API
  slug: pax-markets-metadata-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-metadata-service-api-openapi.yml
auth_types: []
description: Authentication schemes as published on the page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PAX Markets Authentication
name_suffix: Authentication
oauth_flows: []
overview: PAX Markets declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PAX Markets
provider_slug: pax-markets
scheme_count: 1
schemes:
- evidence: PAX uses public key signatures to authenticate API requests.
  header: api-access-key
  how_to_obtain: Log in to PAX (or sandbox), navigate to Settings, click Create Key, generate an ML-DSA-44 or Ed25519 keypair locally, paste the PEM‑encoded public key, and PAX returns a key ID (e.g. pax_live_a3b4c5d6e7f8).
  location: header
  name: PAX public key signature
  type: other
slug: pax-markets-authentication
source_filename: pax-markets-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pax.markets/authentication/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pax.markets/authentication/\nsources:\n- https://docs.pax.markets/authentication/\ndescription: Authentication schemes as published on the page.\nschemes:\n- type: other\n  name: PAX public key signature\n  evidence: PAX uses public key signatures to authenticate API requests.\n  location: header\n  header: api-access-key\n  how_to_obtain: Log in to PAX (or sandbox), navigate to Settings, click Create Key, generate an ML-DSA-44 or Ed25519 keypair locally, paste the\n    PEM‑encoded public key, and PAX returns a key ID (e.g. pax_live_a3b4c5d6e7f8).\ndocs: https://docs.pax.markets/authentication/\n"
source_yaml_url: https://artifacts.apis.io/pax-markets/authentication/pax-markets-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Trading
- Exchange
- Market Data
- WebSocket
- Fintech
- Low Latency
---

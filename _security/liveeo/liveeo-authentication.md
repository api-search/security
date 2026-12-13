---
anonymous_access: false
api_key_in: []
api_specs:
- filename: liveeo-openapi-generated.yml
  format: yaml
  label: LiveEO API
  slug: liveeo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveeo/openapi/_ae-authored/liveeo-openapi-generated.yml
auth_types: []
description: LiveEO uses OAuth2.0 machine‑to‑machine client authentication (Client Credentials Flow).
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LiveEO Authentication
name_suffix: Authentication
oauth_flows: []
overview: LiveEO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: LiveEO
provider_slug: liveeo
scheme_count: 1
schemes:
- evidence: The TradeAware API uses OAuth2.0 machine-to-machine client authentication (Client Credentials Flow) to authenticate businesses that interact with the TradeAware API programmatically.
  flows:
  - client_credentials
  how_to_obtain: Create an OAuth2.0 machine‑to‑machine client in the TradeAware Web Application Developer Tools page, which provides a Client ID and Client secret.
  name: OAuth2.0 machine-to-machine client
  scopes:
  - read:example
  token_url: https://api.tradeaware.live-eo.com/auth/machine-to-machine-clients/token
  type: oauth2
slug: liveeo-authentication
source_filename: liveeo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/authentication.md
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/authentication.md\nsources:\n- https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/authentication.md\n- https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/authentication/rotate-client-secret.md\n- https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/authentication/endpoints-enabled-for-programmatic-access.md\n- https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/api-reference/auth.md\ndescription: LiveEO uses OAuth2.0 machine‑to‑machine client authentication (Client Credentials Flow).\nschemes:\n- type: oauth2\n  name: OAuth2.0 machine-to-machine client\n  evidence: The TradeAware API uses OAuth2.0 machine-to-machine client authentication (Client Credentials Flow) to authenticate businesses that\n    interact with the TradeAware API programmatically.\n  flows:\n  - client_credentials\n\
  \  token_url: https://api.tradeaware.live-eo.com/auth/machine-to-machine-clients/token\n  scopes:\n  - read:example\n  how_to_obtain: Create an OAuth2.0 machine‑to‑machine client in the TradeAware Web Application Developer Tools page, which provides a Client\n    ID and Client secret.\nnote: Access tokens are sent in the 'Authorization' header as a Bearer token.\ndocs: https://docs.live-eo.com/tradeaware/using-the-tradeaware-api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/liveeo/authentication/liveeo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Satellite
- Artificial Intelligence
- Risk Management
- Environmental
- Infrastructure
---

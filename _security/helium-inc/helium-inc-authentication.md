---
anonymous_access: false
api_key_in: []
api_specs:
- filename: helium-inc-openapi-generated.yml
  format: yaml
  label: Helium Network API
  slug: helium-inc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helium-inc/openapi/_ae-authored/helium-inc-openapi-generated.yml
auth_types: []
description: Authentication schemes as published on Helium documentation pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Helium Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Helium Network declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Helium Network
provider_slug: helium-inc
scheme_count: 1
schemes:
- evidence: "TopLedgerEmbed\n  caption=\"Weekly data credit burn\"\n  client=\"helium\"\n  queryId=\"5023\"\n  visualizationId=\"14472\"\n  apiKey=\"nPc8FdcKG69aM0Ne2C4FYHArO3LzpLPEPbnEYfsK\""
  how_to_obtain: Provide the API key as a query parameter named "apiKey" in requests.
  location: query
  name: apiKey
  type: apiKey
slug: helium-inc-authentication
source_filename: helium-inc-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.helium.com/tokens/data-credit.md
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.helium.com/tokens/data-credit.md\nsources:\n- https://docs.helium.com/tokens/data-credit.md\n- https://docs.helium.com/tokens/hnt-token.md\n- https://docs.helium.com/tokens/sol-token.md\n- https://docs.helium.com/iot/onboard-a-hotspot/on-device.md\ndescription: Authentication schemes as published on Helium documentation pages.\nschemes:\n- type: apiKey\n  name: apiKey\n  evidence: \"TopLedgerEmbed\\n  caption=\\\"Weekly data credit burn\\\"\\n  client=\\\"helium\\\"\\n  queryId=\\\"5023\\\"\\n  visualizationId=\\\"14472\\\"\\n  apiKey=\\\"\\\n    nPc8FdcKG69aM0Ne2C4FYHArO3LzpLPEPbnEYfsK\\\"\"\n  location: query\n  how_to_obtain: Provide the API key as a query parameter named \"apiKey\" in requests.\ndocs: https://docs.helium.com/tokens/data-credit.md\n"
source_yaml_url: https://artifacts.apis.io/helium-inc/authentication/helium-inc-authentication.yml
summary_line: 1 scheme
tags:
- Wi-Fi
- Networks
- Carrier
- Connectivity
- Platform
---

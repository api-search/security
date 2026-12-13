---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for PMData
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PMData Authentication
name_suffix: Authentication
oauth_flows: []
overview: PMData declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PMData
provider_slug: pmdata
scheme_count: 1
schemes:
- evidence: Send the key in the api_key request header.
  header: api_key
  how_to_obtain: Create an API key in the PMData dashboard.
  location: header
  name: api_key
  type: apiKey
slug: pmdata-authentication
source_filename: pmdata-authentication.yml
source_heading: Authentication Profile
source_url: https://pmdata.dev/docs
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pmdata.dev/docs\nsources:\n- https://pmdata.dev/docs\ndescription: Authentication schemes for PMData\nschemes:\n- type: apiKey\n  name: api_key\n  evidence: Send the key in the api_key request header.\n  location: header\n  header: api_key\n  how_to_obtain: Create an API key in the PMData dashboard.\ndocs: https://pmdata.dev/docs\n"
source_yaml_url: https://artifacts.apis.io/pmdata/authentication/pmdata-authentication.yml
summary_line: 1 scheme
tags:
- Prediction-Market
- Historical Data
- Order Book
- Trade
- Chainlink
- Backtesting
---

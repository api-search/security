---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for openFDA API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: openFDA Authentication
name_suffix: Authentication
oauth_flows: []
overview: openFDA declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: openFDA
provider_slug: open-fda
scheme_count: 2
schemes:
- evidence: Your API key should be passed to the API as the value of the api_key parameter.
  how_to_obtain: Get your API key
  location: query
  name: api_key query parameter
  type: apiKey
- evidence: 'Alternatively your API key may be provided as a basic auth username. For example: Authorization: Basic eW91ckFQSUtleUhlcmU6'
  header: Authorization
  how_to_obtain: Get your API key
  location: header
  name: Basic Auth username
  type: http-basic
slug: open-fda-authentication
source_filename: open-fda-authentication.yml
source_heading: Authentication Profile
source_url: https://open.fda.gov/apis/authentication/
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://open.fda.gov/apis/authentication/\nsources:\n- https://open.fda.gov/apis/authentication/\n- https://open.fda.gov/apis/authentication/\ndescription: Authentication methods for openFDA API\nschemes:\n- type: apiKey\n  name: api_key query parameter\n  evidence: Your API key should be passed to the API as the value of the api_key parameter.\n  location: query\n  how_to_obtain: Get your API key\n- type: http-basic\n  name: Basic Auth username\n  evidence: 'Alternatively your API key may be provided as a basic auth username. For example: Authorization: Basic eW91ckFQSUtleUhlcmU6'\n  location: header\n  header: Authorization\n  how_to_obtain: Get your API key\ndocs: https://open.fda.gov/apis/authentication/\n"
source_yaml_url: https://artifacts.apis.io/open-fda/authentication/open-fda-authentication.yml
summary_line: 2 schemes
tags:
- FDA
- Food and Drug Administration
- Drug Safety
- Adverse Events
- Drug Labels
- Recalls
- Medical Devices
- Food Safety
- Tobacco
- Public Health
- Open Data
- Government
- Regulatory
- FAERS
- SPL
---

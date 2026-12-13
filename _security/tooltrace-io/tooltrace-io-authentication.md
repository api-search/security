---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tooltrace-io-analysis-api-openapi.yml
  format: yaml
  label: ToolTrace Analysis API
  slug: tooltrace-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-analysis-api-openapi.yml
- filename: tooltrace-io-extraction-api-openapi.yml
  format: yaml
  label: ToolTrace Extraction API
  slug: tooltrace-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-extraction-api-openapi.yml
- filename: tooltrace-io-verification-api-openapi.yml
  format: yaml
  label: ToolTrace Verification API
  slug: tooltrace-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-verification-api-openapi.yml
auth_types: []
description: ToolTrace authentication uses a RapidAPI subscription key passed in a request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ToolTrace Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToolTrace declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ToolTrace
provider_slug: tooltrace-io
scheme_count: 1
schemes:
- evidence: Copy your RapidAPI key into the first line, then run the complete command exactly as shown.
  header: X-RapidAPI-Key
  how_to_obtain: Obtain the key from your RapidAPI account dashboard after subscribing to the ToolTrace API.
  location: header
  name: RapidAPI Key
  type: apiKey
slug: tooltrace-io-authentication
source_filename: tooltrace-io-authentication.yml
source_heading: Authentication Profile
source_url: https://tooltrace.io/blog/web-scraping-api-quickstart/
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tooltrace.io/blog/web-scraping-api-quickstart/\nsources:\n- https://tooltrace.io/blog/web-scraping-api-quickstart/\ndescription: ToolTrace authentication uses a RapidAPI subscription key passed in a request header.\nschemes:\n- type: apiKey\n  name: RapidAPI Key\n  evidence: Copy your RapidAPI key into the first line, then run the complete command exactly as shown.\n  location: header\n  header: X-RapidAPI-Key\n  how_to_obtain: Obtain the key from your RapidAPI account dashboard after subscribing to the ToolTrace API.\nnote: No other authentication methods (OAuth2, http‑basic, etc.) are documented on the page.\ndocs: https://tooltrace.io/blog/web-scraping-api-quickstart/\n"
source_yaml_url: https://artifacts.apis.io/tooltrace-io/authentication/tooltrace-io-authentication.yml
summary_line: 1 scheme
tags:
- Email Verification
- Web Scraping
- SEO
- Data Enrichment
- API Platform
- Company
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: serpbase-dev-ajio-api-openapi.yml
  format: yaml
  label: SerpBase Ajio API
  slug: serpbase-dev-ajio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-ajio-api-openapi.yml
- filename: serpbase-dev-amazon-api-openapi.yml
  format: yaml
  label: SerpBase Amazon API
  slug: serpbase-dev-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-amazon-api-openapi.yml
- filename: serpbase-dev-apple-api-openapi.yml
  format: yaml
  label: SerpBase Apple API
  slug: serpbase-dev-apple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-apple-api-openapi.yml
- filename: serpbase-dev-bing-api-openapi.yml
  format: yaml
  label: SerpBase Bing API
  slug: serpbase-dev-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-bing-api-openapi.yml
- filename: serpbase-dev-duckduckgo-api-openapi.yml
  format: yaml
  label: SerpBase Duckduckgo API
  slug: serpbase-dev-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-duckduckgo-api-openapi.yml
- filename: serpbase-dev-ebay-api-openapi.yml
  format: yaml
  label: SerpBase eBay API
  slug: serpbase-dev-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-ebay-api-openapi.yml
- filename: serpbase-dev-flipkart-api-openapi.yml
  format: yaml
  label: SerpBase Flipkart API
  slug: serpbase-dev-flipkart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-flipkart-api-openapi.yml
- filename: serpbase-dev-google-api-openapi.yml
  format: yaml
  label: SerpBase Google API
  slug: serpbase-dev-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-google-api-openapi.yml
- filename: serpbase-dev-myntra-api-openapi.yml
  format: yaml
  label: SerpBase Myntra API
  slug: serpbase-dev-myntra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-myntra-api-openapi.yml
- filename: serpbase-dev-reddit-api-openapi.yml
  format: yaml
  label: SerpBase Reddit API
  slug: serpbase-dev-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-reddit-api-openapi.yml
- filename: serpbase-dev-tiktok-api-openapi.yml
  format: yaml
  label: SerpBase Tiktok API
  slug: serpbase-dev-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-tiktok-api-openapi.yml
- filename: serpbase-dev-walmart-api-openapi.yml
  format: yaml
  label: SerpBase Walmart API
  slug: serpbase-dev-walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-walmart-api-openapi.yml
- filename: serpbase-dev-web-api-openapi.yml
  format: yaml
  label: SerpBase Web API
  slug: serpbase-dev-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-web-api-openapi.yml
- filename: serpbase-dev-x-api-openapi.yml
  format: yaml
  label: SerpBase X API
  slug: serpbase-dev-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-x-api-openapi.yml
- filename: serpbase-dev-youtube-api-openapi.yml
  format: yaml
  label: SerpBase YouTube API
  slug: serpbase-dev-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-youtube-api-openapi.yml
- filename: serpbase-dev-zillow-api-openapi.yml
  format: yaml
  label: SerpBase Zillow API
  slug: serpbase-dev-zillow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-zillow-api-openapi.yml
auth_types: []
description: Authentication schemes for SerpBase API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SerpBase Authentication
name_suffix: Authentication
oauth_flows: []
overview: SerpBase declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SerpBase
provider_slug: serpbase-dev
scheme_count: 1
schemes:
- evidence: Every request is authenticated with an API key and counted against your account's requests per second. Sending the key Put the key in the X-API-Key header of every request.
  header: X-API-Key
  how_to_obtain: Create, rename and revoke keys on the API keys page of the dashboard.
  location: header
  name: API Key
  type: apiKey
slug: serpbase-dev-authentication
source_filename: serpbase-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://serpbase.dev/docs/api-keys
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://serpbase.dev/docs/api-keys\nsources:\n- https://serpbase.dev/docs/api-keys\n- https://serpbase.dev/docs\ndescription: Authentication schemes for SerpBase API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request is authenticated with an API key and counted against your account's requests per second. Sending the key Put the key\n    in the X-API-Key header of every request.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create, rename and revoke keys on the API keys page of the dashboard.\ndocs: https://serpbase.dev/docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/serpbase-dev/authentication/serpbase-dev-authentication.yml
summary_line: 1 scheme
tags:
- SERP
- Google
- Data API
---

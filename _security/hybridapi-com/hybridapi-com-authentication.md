---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI Google Maps API
  slug: hybridapi-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI SEO API
  slug: hybridapi-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI SERP API
  slug: hybridapi-com-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI TikTok API
  slug: hybridapi-com-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
auth_types:
- apiKey
description: Authentication using an API key passed in the request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HybridAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: HybridAPI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: HybridAPI
provider_slug: hybridapi-com
scheme_count: 1
schemes:
- evidence: All requests to HybridAPI require an API key passed via the x-api-key header.
  header: x-api-key
  location: header
  name: API Key
  type: apiKey
slug: hybridapi-com-authentication
source_filename: hybridapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.hybridapi.com/getting-started/authentication
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.hybridapi.com/getting-started/authentication\nsources:\n- https://docs.hybridapi.com/getting-started/authentication\n- https://docs.hybridapi.com/getting-started/billing\n- https://docs.hybridapi.com/getting-started/errors\ndescription: Authentication using an API key passed in the request header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: All requests to HybridAPI require an API key passed via the x-api-key header.\n  location: header\n  header: x-api-key\nnote: 'Create a key in the dashboard at www.hybridapi.com. \"Authorization: Bearer <key>\" is also accepted. Keys issued under the former YepAPI name keep working.'\ndocs: https://docs.hybridapi.com/getting-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/hybridapi-com/authentication/hybridapi-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- SEO
- SERP
- Web Scraping
- AI Models
- Marketing
---

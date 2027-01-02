---
anonymous_access: false
api_key_in: []
api_specs:
- filename: videowise-openapi-generated.yml
  format: yaml
  label: VideoWise API
  slug: videowise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videowise/openapi/_ae-authored/videowise-openapi-generated.yml
auth_types: []
description: Authentication schemes for VideoWise API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VideoWise Authentication
name_suffix: Authentication
oauth_flows: []
overview: VideoWise declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VideoWise
provider_slug: videowise
scheme_count: 1
schemes:
- evidence: Include the token in the `X-Videowise-Access-Token` header of your request.
  header: X-Videowise-Access-Token
  how_to_obtain: Obtain your access token from your Videowise account settings. Go to Settings -> Stores -> Click View license key
  location: header
  name: X-Videowise-Access-Token
  type: apiKey
slug: videowise-authentication
source_filename: videowise-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.videowise.com/product-api/authentication.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.videowise.com/product-api/authentication.md\nsources:\n- https://docs.videowise.com/product-api/authentication.md\ndescription: Authentication schemes for VideoWise API\nschemes:\n- type: apiKey\n  name: X-Videowise-Access-Token\n  evidence: Include the token in the `X-Videowise-Access-Token` header of your request.\n  location: header\n  header: X-Videowise-Access-Token\n  how_to_obtain: Obtain your access token from your Videowise account settings. Go to Settings -> Stores -> Click View license key\nnote: No OAuth2 flows or other authentication types are documented.\ndocs: https://docs.videowise.com/product-api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/videowise/authentication/videowise-authentication.yml
summary_line: 1 scheme
tags:
- Video Commerce
- E-Commerce
- Shoppable Video
- Analytics
- Enterprise
---

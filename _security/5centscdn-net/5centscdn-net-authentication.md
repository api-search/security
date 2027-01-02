---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 5centscdn-net-openapi-generated.yml
  format: yaml
  label: 5centsCDN API
  slug: 5centscdn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5centscdn-net/openapi/_ae-authored/5centscdn-net-openapi-generated.yml
auth_types:
- apiKey
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 5centsCDN Authentication
name_suffix: Authentication
oauth_flows: []
overview: 5centsCDN secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 5centsCDN
provider_slug: 5centscdn-net
scheme_count: 1
schemes:
- evidence: Add the X-API-KEY header to every request.
  header: X-API-KEY
  how_to_obtain: Log in to your dashboard, go to Settings → API Keys, then copy an existing key or click Generate New Key.
  location: header
  name: API Key
  type: apiKey
slug: 5centscdn-net-authentication
source_filename: 5centscdn-net-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.5centscdn.net/authentication
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.5centscdn.net/authentication\nsources:\n- https://developer.5centscdn.net/authentication\n- https://developer.5centscdn.net/api-reference/get-drm-auth\n- https://developer.5centscdn.net/api-reference/post-drm-auth\n- https://developer.5centscdn.net/api-reference/post-drm-auth-test-callback\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Add the X-API-KEY header to every request.\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Log in to your dashboard, go to Settings → API Keys, then copy an existing key or click Generate New Key.\nnote: All API endpoints require the X-API-KEY (or X-API-Key) header as shown in the examples.\ndocs: https://developer.5centscdn.net/authentication\n"
source_yaml_url: https://artifacts.apis.io/5centscdn-net/authentication/5centscdn-net-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- CDN
- Content Delivery
- Live Streaming
- Video Streaming
- Video Encoding
- DNS
- DRM
---

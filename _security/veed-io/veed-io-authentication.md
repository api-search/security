---
anonymous_access: false
api_key_in: []
api_specs:
- filename: veed-io-clean-audio-api-openapi.yml
  format: yaml
  label: VEED Clean Audio API
  slug: veed-io-clean-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-clean-audio-api-openapi.yml
- filename: veed-io-dubbing-api-openapi.yml
  format: yaml
  label: VEED Dubbing API
  slug: veed-io-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-dubbing-api-openapi.yml
- filename: veed-io-fabric-1-0-api-openapi.yml
  format: yaml
  label: VEED Fabric 1.0 API
  slug: veed-io-fabric-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-fabric-1-0-api-openapi.yml
- filename: veed-io-lipsync-2-0-api-openapi.yml
  format: yaml
  label: VEED Lipsync 2.0 API
  slug: veed-io-lipsync-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-lipsync-2-0-api-openapi.yml
- filename: veed-io-reframe-api-openapi.yml
  format: yaml
  label: VEED Reframe API
  slug: veed-io-reframe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-reframe-api-openapi.yml
- filename: veed-io-video-background-removal-api-openapi.yml
  format: yaml
  label: VEED Video Background Removal API
  slug: veed-io-video-background-removal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-video-background-removal-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VEED Authentication
name_suffix: Authentication
oauth_flows: []
overview: VEED declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VEED
provider_slug: veed-io
scheme_count: 1
schemes:
- evidence: Every request carries it as a bearer token, and nothing else identifies you.
  header: Authorization
  how_to_obtain: Create one in your workspace dashboard
  location: header
  name: Bearer
  type: http-bearer
slug: veed-io-authentication
source_filename: veed-io-authentication.yml
source_heading: Authentication Profile
source_url: https://api.veed.io/docs/quickstart
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.veed.io/docs/quickstart\nsources:\n- https://api.veed.io/docs/quickstart\n- https://api.veed.io/docs/quickstart.md\n- https://api.veed.io/docs/guides/getting-started-python.md\n- https://api.veed.io/docs/guides/getting-started-node.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request carries it as a bearer token, and nothing else identifies you.\n  location: header\n  header: Authorization\n  how_to_obtain: Create one in your workspace dashboard\ndocs: https://api.veed.io/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/veed-io/authentication/veed-io-authentication.yml
summary_line: 1 scheme
tags:
- Video
- Artificial Intelligence
- Creation
- Platform
- Software-as-a-Service
---

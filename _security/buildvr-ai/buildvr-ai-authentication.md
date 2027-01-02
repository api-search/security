---
anonymous_access: false
api_key_in: []
auth_types: []
description: All Video Processing APIs require authentication using a Client ID and Client Secret.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BuildVR Authentication
name_suffix: Authentication
oauth_flows: []
overview: BuildVR declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BuildVR
provider_slug: buildvr-ai
scheme_count: 2
schemes:
- evidence: All Video Processing APIs require authentication using a Client ID and Client Secret.
  header: X-Client-ID
  how_to_obtain: 'Generated from your dashboard: https://buildvr.ai/profile/api-credentials'
  location: header
  name: Client ID and Client Secret
  type: apiKey
- evidence: All Video Processing APIs require authentication using a Client ID and Client Secret.
  header: X-Client-Secret
  how_to_obtain: 'Generated from your dashboard: https://buildvr.ai/profile/api-credentials'
  location: header
  name: Client Secret
  type: apiKey
slug: buildvr-ai-authentication
source_filename: buildvr-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://buildvr.ai/docs/api/video-processing
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://buildvr.ai/docs/api/video-processing\nsources:\n- https://buildvr.ai/docs/api/video-processing\ndescription: All Video Processing APIs require authentication using a Client ID and Client Secret.\nschemes:\n- type: apiKey\n  name: Client ID and Client Secret\n  evidence: All Video Processing APIs require authentication using a Client ID and Client Secret.\n  location: header\n  header: X-Client-ID\n  how_to_obtain: 'Generated from your dashboard: https://buildvr.ai/profile/api-credentials'\n- type: apiKey\n  name: Client Secret\n  evidence: All Video Processing APIs require authentication using a Client ID and Client Secret.\n  location: header\n  header: X-Client-Secret\n  how_to_obtain: 'Generated from your dashboard: https://buildvr.ai/profile/api-credentials'\nnote: Both X-Client-ID and X-Client-Secret headers are required for authentication.\ndocs: https://buildvr.ai/docs/api/video-processing\n"
source_yaml_url: https://artifacts.apis.io/buildvr-ai/authentication/buildvr-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Virtual Reality
- Conversion
---

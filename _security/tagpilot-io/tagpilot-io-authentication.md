---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tagpilot-io-openapi-generated.yml
  format: yaml
  label: Tag Pilot Lead Tracking API
  slug: tagpilot-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagpilot-io/openapi/_ae-authored/tagpilot-io-openapi-generated.yml
auth_types: []
description: Tag Pilot uses API keys that start with tpk_ and are sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tag Pilot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tag Pilot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tag Pilot
provider_slug: tagpilot-io
scheme_count: 1
schemes:
- evidence: 'Send the key in the Authorization header of every request, and set your own User-Agent :

    curl -H "Authorization: Bearer tpk_your_key_here" \'
  header: Authorization
  how_to_obtain: Create a key in the Tag Pilot app under Settings → API keys (or project Setup → API access). The key is shown once and starts with tpk_.
  location: header
  name: Bearer
  type: http-bearer
slug: tagpilot-io-authentication
source_filename: tagpilot-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tagpilot.io/lead-tracking-api-keys-e652f1/
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.tagpilot.io/lead-tracking-api-keys-e652f1/\nsources:\n- https://docs.tagpilot.io/lead-tracking-api-keys-e652f1/\n- https://docs.tagpilot.io/ga4-mcp-getting-started-ef70de/\n- https://docs.tagpilot.io/getting-started-594f81/\n- https://docs.tagpilot.io/getting-started-ef8a3d/\ndescription: Tag Pilot uses API keys that start with tpk_ and are sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send the key in the Authorization header of every request, and set your own User-Agent :\n\n    curl -H \"Authorization: Bearer tpk_your_key_here\" \\'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the Tag Pilot app under Settings → API keys (or project Setup → API access). The key is shown once and starts\n    with tpk_.\nnote: No OAuth2, apiKey, or other authentication schemes are documented\
  \ on the provided pages.\ndocs: https://docs.tagpilot.io/lead-tracking-api-keys-e652f1/\n"
source_yaml_url: https://artifacts.apis.io/tagpilot-io/authentication/tagpilot-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Analytics
- Google Analytics 4
- Google Tag Manager
- Ecommerce Tracking
- Server-Side Tracking
- MCP
- Marketing
---

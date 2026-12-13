---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vidcrawl-com-account-api-openapi.yml
  format: yaml
  label: VidCrawl Account API
  slug: vidcrawl-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidcrawl-com/openapi/vidcrawl-com-account-api-openapi.yml
- filename: vidcrawl-com-agent-api-openapi.yml
  format: yaml
  label: VidCrawl Agent API
  slug: vidcrawl-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidcrawl-com/openapi/vidcrawl-com-agent-api-openapi.yml
- filename: vidcrawl-com-discovery-api-openapi.yml
  format: yaml
  label: VidCrawl Discovery API
  slug: vidcrawl-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidcrawl-com/openapi/vidcrawl-com-discovery-api-openapi.yml
- filename: vidcrawl-com-system-api-openapi.yml
  format: yaml
  label: VidCrawl System API
  slug: vidcrawl-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidcrawl-com/openapi/vidcrawl-com-system-api-openapi.yml
- filename: vidcrawl-com-video-context-api-openapi.yml
  format: yaml
  label: VidCrawl Video Context API
  slug: vidcrawl-com-video-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidcrawl-com/openapi/vidcrawl-com-video-context-api-openapi.yml
- filename: vidcrawl-com-visual-inspection-api-openapi.yml
  format: yaml
  label: VidCrawl Visual Inspection API
  slug: vidcrawl-com-visual-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidcrawl-com/openapi/vidcrawl-com-visual-inspection-api-openapi.yml
auth_types: []
description: VidCrawl uses a bearer token API key passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VidCrawl Authentication
name_suffix: Authentication
oauth_flows: []
overview: VidCrawl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VidCrawl
provider_slug: vidcrawl-com
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer $VIDCRAWL_API_KEY'
  header: Authorization
  how_to_obtain: Sign up via Google or GitHub OAuth at https://vidcrawl.com/dashboard; the dashboard provides a VIDCRAWL_API_KEY.
  location: header
  name: API Key
  type: http-bearer
slug: vidcrawl-com-authentication
source_filename: vidcrawl-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vidcrawl.com/mcp.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vidcrawl.com/mcp.md\nsources:\n- https://vidcrawl.com/mcp.md\ndescription: VidCrawl uses a bearer token API key passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authorization: Bearer $VIDCRAWL_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up via Google or GitHub OAuth at https://vidcrawl.com/dashboard; the dashboard provides a VIDCRAWL_API_KEY.\nnote: Keyless access is also possible for the vidcrawl_scrape tool (up to 3 free runs per UTC day per IP) without any authentication.\ndocs: https://vidcrawl.com/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/vidcrawl-com/authentication/vidcrawl-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Video
- Artificial Intelligence
- Context
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods as described in the Bifrost documentation
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Bifrost Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bifrost declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Bifrost
provider_slug: bifrost-ai
scheme_count: 1
schemes:
- evidence: 'Authorization : OAuth 2.1. An unauthenticated request is answered with 401 and a WWW-Authenticate challenge pointing at https://api.app.bifrost.ai/.well-known/oauth-protected-resource/mcp , which names the authorization server to use.'
  header: Authorization
  how_to_obtain: Standard OAuth 2.1 flow via WWW-Authenticate challenge at https://api.app.bifrost.ai/.well-known/oauth-protected-resource/mcp
  location: header
  name: OAuth 2.1
  type: http-bearer
slug: bifrost-ai-authentication
source_filename: bifrost-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.app.bifrost.ai/getting-started/welcome.html
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.app.bifrost.ai/getting-started/welcome.html\nsources:\n- https://docs.app.bifrost.ai/getting-started/welcome.html\n- https://docs.app.bifrost.ai/getting-started/run-first-notebook.html\n- https://docs.app.bifrost.ai/how-to-guides/mcp-setup.html\n- https://docs.app.bifrost.ai/how-to-guides/mcp-quickstart.html\ndescription: Authentication methods as described in the Bifrost documentation\nschemes:\n- type: http-bearer\n  name: OAuth 2.1\n  evidence: 'Authorization : OAuth 2.1. An unauthenticated request is answered with 401 and a WWW-Authenticate challenge pointing at https://api.app.bifrost.ai/.well-known/oauth-protected-resource/mcp\n    , which names the authorization server to use.'\n  location: header\n  header: Authorization\n  how_to_obtain: Standard OAuth 2.1 flow via WWW-Authenticate challenge at https://api.app.bifrost.ai/.well-known/oauth-protected-resource/mcp\n\
  docs: https://docs.app.bifrost.ai/getting-started/welcome.html\n"
source_yaml_url: https://artifacts.apis.io/bifrost-ai/authentication/bifrost-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Robotics
- Simulation
- Data
---

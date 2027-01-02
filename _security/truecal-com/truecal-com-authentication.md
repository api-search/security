---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: TrueCal Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrueCal declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TrueCal
provider_slug: truecal-com
scheme_count: 1
schemes:
- applies_to: https://app.truecal.com/mcp
  authorization_url: https://app.truecal.com/mcp/oauth/authorize
  bearer_challenge: Bearer realm="mcp" with resource_metadata (RFC 9728)
  flows:
  - authorization_code
  - refresh_token
  pkce: S256
  registration_url: https://app.truecal.com/mcp/oauth/register
  scopes:
  - truecal:read
  - truecal:write
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  token_url: https://app.truecal.com/mcp/oauth/token
  type: oauth2
slug: truecal-com-authentication
source_filename: truecal-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: TrueCal authentication\ngenerated: '2026-12-18'\nmethod: probed\nsource: https://app.truecal.com/mcp/.well-known/oauth-authorization-server\nschemes:\n- type: oauth2\n  applies_to: https://app.truecal.com/mcp\n  flows: [authorization_code, refresh_token]\n  authorization_url: https://app.truecal.com/mcp/oauth/authorize\n  token_url: https://app.truecal.com/mcp/oauth/token\n  registration_url: https://app.truecal.com/mcp/oauth/register\n  pkce: S256\n  token_endpoint_auth_methods: [client_secret_post, none]\n  scopes: [truecal:read, truecal:write]\n  bearer_challenge: Bearer realm=\"mcp\" with resource_metadata (RFC 9728)\n"
source_yaml_url: https://artifacts.apis.io/truecal-com/authentication/truecal-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Health
- Nutrition
- Artificial Intelligence
- Mobile
- Web
---

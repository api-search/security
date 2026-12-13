---
anonymous_access: false
api_key_in: []
auth_types: []
description: OAuth 2.0 authentication for account‑bound tools.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SPACEXPLORATION Authentication
name_suffix: Authentication
oauth_flows: []
overview: SPACEXPLORATION declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SPACEXPLORATION
provider_slug: spacexploration-com
scheme_count: 1
schemes:
- authorize_url: https://spacexploration.com/oauth/authorize
  evidence: When you do, registration is fully self‑serve over standard OAuth 2.0 and there is no API key to request.
  flows:
  - authorization_code
  - urn:workos:agent-auth:grant-type:claim
  - refresh_token
  how_to_obtain: Obtain a client_id via a client‑id metadata document (URL of a hosted JSON document) or via dynamic client registration at https://spacexploration.com/oauth/register.
  name: OAuth2
  scopes:
  - mcp:use
  type: oauth2
slug: spacexploration-com-authentication
source_filename: spacexploration-com-authentication.yml
source_heading: Authentication Profile
source_url: https://spacexploration.com/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://spacexploration.com/auth.md\nsources:\n- https://spacexploration.com/auth.md\ndescription: OAuth 2.0 authentication for account‑bound tools.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: When you do, registration is fully self‑serve over standard OAuth 2.0 and there is no API key to request.\n  flows:\n  - authorization_code\n  - urn:workos:agent-auth:grant-type:claim\n  - refresh_token\n  authorize_url: https://spacexploration.com/oauth/authorize\n  scopes:\n  - mcp:use\n  how_to_obtain: Obtain a client_id via a client‑id metadata document (URL of a hosted JSON document) or via dynamic client registration at https://spacexploration.com/oauth/register.\nnote: The token endpoint for all flows is https://spacexploration.com/oauth/token.\ndocs: https://spacexploration.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/spacexploration-com/authentication/spacexploration-com-authentication.yml
summary_line: 1 scheme
tags:
- Real Estate
- Listings
- Commercial
- Artificial Intelligence
- Marketplace
---

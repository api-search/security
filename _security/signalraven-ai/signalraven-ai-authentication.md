---
anonymous_access: false
api_key_in: []
auth_types: []
description: SignalRaven API uses OAuth 2.0 client credentials flow to obtain a bearer token which is sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SignalRaven Authentication
name_suffix: Authentication
oauth_flows: []
overview: SignalRaven declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SignalRaven
provider_slug: signalraven-ai
scheme_count: 1
schemes:
- evidence: Every call needs an OAuth bearer token.
  flows:
  - client_credentials
  how_to_obtain: Create an API key in the portal (app.signalraven.ai → Settings → API keys), then use the OAuth client_credentials grant to get a bearer token.
  name: OAuth 2.0 Bearer Token
  scopes:
  - read:signals
  - read:sources
  - read:icp
  - read:watchlist
  - read:intelligence
  - read:usage
  - read:destinations
  - write:intelligence
  - write:destinations
  - write:sources
  token_url: https://auth.signalraven.ai/oauth2/token
  type: http-bearer
slug: signalraven-ai-authentication
source_filename: signalraven-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://signalraven.ai/developers/api
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://signalraven.ai/developers/api\nsources:\n- https://signalraven.ai/developers/api\n- https://signalraven.ai/resources/getting-started\ndescription: SignalRaven API uses OAuth 2.0 client credentials flow to obtain a bearer token which is sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: OAuth 2.0 Bearer Token\n  evidence: Every call needs an OAuth bearer token.\n  flows:\n  - client_credentials\n  token_url: https://auth.signalraven.ai/oauth2/token\n  scopes:\n  - read:signals\n  - read:sources\n  - read:icp\n  - read:watchlist\n  - read:intelligence\n  - read:usage\n  - read:destinations\n  - write:intelligence\n  - write:destinations\n  - write:sources\n  how_to_obtain: Create an API key in the portal (app.signalraven.ai → Settings → API keys), then use the OAuth client_credentials grant to get\n    a bearer token.\ndocs: https://signalraven.ai/developers/api\n"
source_yaml_url: https://artifacts.apis.io/signalraven-ai/authentication/signalraven-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Sales
- Lead Generation
- LinkedIn
- Automation
- Platform
---

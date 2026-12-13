---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Revenue Scout MCP is performed using an API key supplied as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Revenue Scout MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Revenue Scout MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Revenue Scout MCP
provider_slug: revenuescout-ai
scheme_count: 1
schemes:
- evidence: Make your key available to the client as REVENUE_SCOUT_API_KEY in your private environment.
  header: Authorization
  how_to_obtain: Create an API key in the Revenue Scout dashboard under Settings → API & MCP, then copy the one‑time secret and store it as the REVENUE_SCOUT_API_KEY environment variable.
  location: header
  name: REVENUE_SCOUT_API_KEY
  type: http-bearer
slug: revenuescout-ai-authentication
source_filename: revenuescout-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://revenuescout.ai/product/agents
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://revenuescout.ai/product/agents\nsources:\n- https://revenuescout.ai/product/agents\n- https://revenuescout.ai/connectors\ndescription: Authentication for Revenue Scout MCP is performed using an API key supplied as a bearer token.\nschemes:\n- type: http-bearer\n  name: REVENUE_SCOUT_API_KEY\n  evidence: Make your key available to the client as REVENUE_SCOUT_API_KEY in your private environment.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Revenue Scout dashboard under Settings → API & MCP, then copy the one‑time secret and store it as the\n    REVENUE_SCOUT_API_KEY environment variable.\nnote: No OAuth2, apiKey in query, or other authentication methods are documented on the provided pages.\ndocs: https://revenuescout.ai/product/agents\n"
source_yaml_url: https://artifacts.apis.io/revenuescout-ai/authentication/revenuescout-ai-authentication.yml
summary_line: 1 scheme
tags:
- Sales
- Lead Generation
- Social Media
- Artificial Intelligence
- Software-as-a-Service
---

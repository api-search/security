---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usegoro-ai-openapi-generated.yml
  format: yaml
  label: Goro API
  slug: usegoro-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usegoro-ai/openapi/_ae-authored/usegoro-ai-openapi-generated.yml
auth_types: []
description: Authentication methods for Goro APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Goro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Goro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Goro
provider_slug: usegoro-ai
scheme_count: 2
schemes:
- authorize_url: https://mcp.usegoro.ai/oauth/authorize
  evidence: Connect your product to Goro on a user's behalf with OAuth 2.1, PKCE and dynamic client registration.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Register a public client via the dynamic registration endpoint (POST https://mcp.usegoro.ai/oauth/register) to receive a client_id, then follow the PKCE authorization code flow to obtain a bearer access token.
  name: OAuth 2.1 PKCE
  scopes:
  - tools:read
  - tools:run
  type: oauth2
- evidence: 'Base URL: https://api.usegoro.ai Auth: send `Authorization: Bearer $GORO_API_KEY` on every request.'
  header: Authorization
  how_to_obtain: Create a workspace at app.usegoro.ai, generate an API key in the API keys section, and store it as GORO_API_KEY.
  location: header
  name: Goro API key
  type: apiKey
slug: usegoro-ai-authentication
source_filename: usegoro-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usegoro.ai/guide/quickstart-oauth.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usegoro.ai/guide/quickstart-oauth.md\nsources:\n- https://docs.usegoro.ai/guide/quickstart-oauth.md\n- https://docs.usegoro.ai/guide/quickstart-skill.md\n- https://docs.usegoro.ai/guide/quickstart-mcp.md\n- https://docs.usegoro.ai/guide/quickstart-cli.md\ndescription: Authentication methods for Goro APIs\nschemes:\n- type: oauth2\n  name: OAuth 2.1 PKCE\n  evidence: Connect your product to Goro on a user's behalf with OAuth 2.1, PKCE and dynamic client registration.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://mcp.usegoro.ai/oauth/authorize\n  scopes:\n  - tools:read\n  - tools:run\n  how_to_obtain: Register a public client via the dynamic registration endpoint (POST https://mcp.usegoro.ai/oauth/register) to receive a client_id,\n    then follow the PKCE authorization code flow to obtain a bearer access token.\n- type: apiKey\n  name:\
  \ Goro API key\n  evidence: 'Base URL: https://api.usegoro.ai Auth: send `Authorization: Bearer $GORO_API_KEY` on every request.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a workspace at app.usegoro.ai, generate an API key in the API keys section, and store it as GORO_API_KEY.\ndocs: https://docs.usegoro.ai/guide/quickstart-oauth.md\n"
source_yaml_url: https://artifacts.apis.io/usegoro-ai/authentication/usegoro-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- MCP
- Data
- Tools
- Integration
---

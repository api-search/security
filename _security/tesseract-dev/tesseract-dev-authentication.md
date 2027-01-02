---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Tesseract Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tesseract declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tesseract
provider_slug: tesseract-dev
scheme_count: 2
schemes:
- authorization_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.tesseract.dev/api/core/tesseract/mcp
  name: Tesseract OAuth (MCP connectors)
  pkce:
  - S256
  registration_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/register
  revocation_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/revoke
  scopes:
  - media
  - design
  - office
  - offline_access
  token_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- name: tesseract-agent CLI sign-in
  note: The CLI signs in through the browser (tesseract-agent login) or with a token for headless use ("tesseract-agent login --token \"$TESSERACT_TOKEN\""); logout revokes the machine's device token.
  source: https://tesseract.dev/blog/tesseract-cli/
  type: device-token
slug: tesseract-dev-authentication
source_filename: tesseract-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.tesseract.dev/.well-known/oauth-authorization-server\n- https://app.tesseract.dev/.well-known/oauth-protected-resource\n- https://app.tesseract.dev/api/core/tesseract/mcp/design\ndocs: https://tesseract.dev/mcp/design/\nsummary: The MCP connectors use OAuth 2.x authorization code with PKCE (S256) and bearer tokens in the Authorization header; the user signs in with a Tesseract account and approves the connecting app. Anonymous calls return 401 with a WWW-Authenticate Bearer challenge naming the protected-resource metadata and scope.\nschemes:\n- type: oauth2\n  name: Tesseract OAuth (MCP connectors)\n  issuer: https://app.tesseract.dev/api/core/tesseract/mcp\n  authorization_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/authorize\n  token_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/token\n  registration_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/register\n\
  \  revocation_endpoint: https://app.tesseract.dev/api/core/tesseract/mcp/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n  pkce: [S256]\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  client_id_metadata_document_supported: true\n  scopes: [media, design, office, offline_access]\n  bearer_methods: [header]\n- type: device-token\n  name: tesseract-agent CLI sign-in\n  note: The CLI signs in through the browser (tesseract-agent login) or with a token for headless use (\"tesseract-agent login --token \\\"$TESSERACT_TOKEN\\\"\"); logout revokes the machine's device token.\n  source: https://tesseract.dev/blog/tesseract-cli/\nrevocation_ui: Settings → Account → API keys → Connected apps\n"
source_yaml_url: https://artifacts.apis.io/tesseract-dev/authentication/tesseract-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- MCP
- Presentations
- Documents
- PDF
- Productivity
- Desktop Apps
---

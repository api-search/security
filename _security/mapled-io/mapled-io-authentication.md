---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Mapled Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mapled declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Mapled
provider_slug: mapled-io
scheme_count: 5
schemes:
- description: Reads the published content of collections with access Public, and nothing else. The one key that is safe in a browser. Staging and Production channels each have their own key.
  header: x-mapled-key
  in: header
  name: deliveryKey
  prefix: mk_live_
  type: apiKey
- description: Live data and site users (/v1/app/...); server side only. Reads and writes the project's live data, sensitive fields included.
  header: x-mapled-server-key
  in: header
  name: serverKey
  prefix: msk_live_
  type: apiKey
- description: A site user's session token, sent with the server key to act as that person on a collection for signed-in users. An ended session is 401 SESSION_INVALID.
  header: x-mapled-site-session
  in: header
  name: siteSession
  type: apiKey
- description: The MCP server at https://api.mapled.io/mcp and the CLI sign in with OAuth in the browser; the CLI "is an ordinary OAuth client of Mapled", connections are listed and revocable in Integrations, and can be scoped to read only (Inspect project), records and media only (Manage content), or some collections.
  flow: authorizationCode (browser)
  name: mcpOAuth
  type: oauth2
- description: For an AI client or CI job that cannot sign in through the browser; generated under Connect with AI, Other ways to connect. An agent given mk_live_ is refused. Transport header form is not stated on the pages read.
  name: agentToken
  prefix: mcp_live_
  scheme: bearer
  type: http
slug: mapled-io-authentication
source_filename: mapled-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Mapled authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.mapled.io/getting-started/key-concepts\ndocs: https://docs.mapled.io/getting-started/key-concepts\nsee_also:\n- https://docs.mapled.io/reference/http-api\n- https://docs.mapled.io/reference/cli\n- https://api.mapled.io/agents.md\nnote: No OpenAPI is published; schemes are taken from the docs. Keys live in the project's settings, Integrations tab.\nschemes:\n- name: deliveryKey\n  type: apiKey\n  in: header\n  header: x-mapled-key\n  prefix: mk_live_\n  description: Reads the published content of collections with access Public, and nothing else. The one key that is safe in a browser. Staging and Production channels each have their own key.\n- name: serverKey\n  type: apiKey\n  in: header\n  header: x-mapled-server-key\n  prefix: msk_live_\n  description: Live data and site users (/v1/app/...); server side only. Reads and writes the project's live data, sensitive fields included.\n- name:\
  \ siteSession\n  type: apiKey\n  in: header\n  header: x-mapled-site-session\n  description: A site user's session token, sent with the server key to act as that person on a collection for signed-in users. An ended session is 401 SESSION_INVALID.\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode (browser)\n  description: The MCP server at https://api.mapled.io/mcp and the CLI sign in with OAuth in the browser; the CLI \"is an ordinary OAuth client of Mapled\", connections are listed and revocable in Integrations, and can be scoped to read only (Inspect project), records and media only (Manage content), or some collections.\n- name: agentToken\n  type: http\n  scheme: bearer\n  prefix: mcp_live_\n  description: For an AI client or CI job that cannot sign in through the browser; generated under Connect with AI, Other ways to connect. An agent given mk_live_ is refused. Transport header form is not stated on the pages read.\nwebhook_signing:\n  secret_prefix: whsec_\n  header:\
  \ x-mapled-signature\n  algorithm: HMAC-SHA256 of the raw body, sha256=<hex>\n"
source_yaml_url: https://artifacts.apis.io/mapled-io/authentication/mapled-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Headless CMS
- Content Management
- MCP
- AI Agents
- Developer Tools
- Websites
---

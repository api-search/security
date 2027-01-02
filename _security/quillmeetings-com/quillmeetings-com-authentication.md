---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Quill Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quill declares 7 security scheme(s) across its OpenAPI definitions.
provider_name: Quill
provider_slug: quillmeetings-com
scheme_count: 7
schemes:
- description: The HTTP address does not ask for a token or password, so other programs on your computer can reach it while the HTTP Server switch is on.
  name: local-mcp-none
  source: https://www.quillmeetings.com/docs/mcp
  surface: Quill MCP Server (stdio / http://127.0.0.1:19532/mcp)
  type: none
- description: The CLI talks to Quill through a local bridge that ships inside the desktop app; requires Quill desktop installed and signed in.
  name: cli-local-bridge
  source: https://www.quillmeetings.com/blog/your-meetings-now-in-the-terminal-introducing-quill-cli
  surface: Quill CLI
  type: none
- description: Credentials are stored encrypted on the device using the operating system keychain.
  name: webhook-outbound
  options:
  - None
  - 'Bearer Token (Authorization: Bearer <token>)'
  - API Key (named header, X-API-Key by default)
  - Basic Auth
  source: https://www.quillmeetings.com/docs/webhooks
  surface: Custom Webhooks (Quill -> your endpoint)
  type: outbound-credential
- evidence: Continue with Google , Continue with Microsoft , Continue with Apple , or Continue with email . Your browser opens to finish signing in, then sends you back to Quill.
  how_to_obtain: User selects Continue with Google which initiates an OAuth flow via the browser.
  name: Google
  source: https://www.quillmeetings.com/docs/getting-started
  surface: Quill app sign-in (end-user account)
  type: oauth2
- evidence: Continue with Google , Continue with Microsoft , Continue with Apple , or Continue with email . Your browser opens to finish signing in, then sends you back to Quill.
  how_to_obtain: User selects Continue with Microsoft which initiates an OAuth flow via the browser.
  name: Microsoft
  source: https://www.quillmeetings.com/docs/getting-started
  surface: Quill app sign-in (end-user account)
  type: oauth2
- evidence: Continue with Google , Continue with Microsoft , Continue with Apple , or Continue with email . Your browser opens to finish signing in, then sends you back to Quill.
  how_to_obtain: User selects Continue with Apple which initiates an OAuth flow via the browser.
  name: Apple
  source: https://www.quillmeetings.com/docs/getting-started
  surface: Quill app sign-in (end-user account)
  type: oauth2
- evidence: Authentication is by API key. You provide a key from your Azure resource and Quill sends it with each request.
  header: Authorization
  how_to_obtain: Copy the API key from the Azure resource's Keys and Endpoint blade.
  location: header
  name: Azure OpenAI
  source: https://www.quillmeetings.com/docs/azure-openai-setup
  surface: BYO model provider (Quill -> your Azure OpenAI deployment)
  type: apiKey
slug: quillmeetings-com-authentication
source_filename: quillmeetings-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.quillmeetings.com/docs/mcp\n- https://www.quillmeetings.com/docs/webhooks\n- https://github.com/quillmeetings/quill-cli\n- https://www.quillmeetings.com/docs/getting-started\n- https://www.quillmeetings.com/docs/azure-openai-setup\ndocs: https://www.quillmeetings.com/docs/mcp\nsummary: 'Quill publishes no hosted API. Its programmable surfaces run on the user''s own computer: the local MCP server (stdio or loopback HTTP, no credential) and the CLI that bridges to it. Outbound webhooks carry a credential the user configures for their own endpoint. End users sign in to the app with Google, Microsoft, Apple or email (and SSO via OIDC/SAML for organizations).'\nschemes:\n- name: local-mcp-none\n  type: none\n  surface: Quill MCP Server (stdio / http://127.0.0.1:19532/mcp)\n  description: The HTTP address does not ask for a token or password, so other programs on your computer can reach it while the HTTP Server switch\
  \ is on.\n  source: https://www.quillmeetings.com/docs/mcp\n- name: cli-local-bridge\n  type: none\n  surface: Quill CLI\n  description: The CLI talks to Quill through a local bridge that ships inside the desktop app; requires Quill desktop installed and signed in.\n  source: https://www.quillmeetings.com/blog/your-meetings-now-in-the-terminal-introducing-quill-cli\n- name: webhook-outbound\n  type: outbound-credential\n  surface: Custom Webhooks (Quill -> your endpoint)\n  options:\n  - None\n  - 'Bearer Token (Authorization: Bearer <token>)'\n  - API Key (named header, X-API-Key by default)\n  - Basic Auth\n  description: Credentials are stored encrypted on the device using the operating system keychain.\n  source: https://www.quillmeetings.com/docs/webhooks\n- type: oauth2\n  name: Google\n  evidence: Continue with Google , Continue with Microsoft , Continue with Apple , or Continue with email . Your browser opens to finish signing in, then sends you back to Quill.\n  how_to_obtain:\
  \ User selects Continue with Google which initiates an OAuth flow via the browser.\n  surface: Quill app sign-in (end-user account)\n  source: https://www.quillmeetings.com/docs/getting-started\n- type: oauth2\n  name: Microsoft\n  evidence: Continue with Google , Continue with Microsoft , Continue with Apple , or Continue with email . Your browser opens to finish signing in, then sends you back to Quill.\n  how_to_obtain: User selects Continue with Microsoft which initiates an OAuth flow via the browser.\n  surface: Quill app sign-in (end-user account)\n  source: https://www.quillmeetings.com/docs/getting-started\n- type: oauth2\n  name: Apple\n  evidence: Continue with Google , Continue with Microsoft , Continue with Apple , or Continue with email . Your browser opens to finish signing in, then sends you back to Quill.\n  how_to_obtain: User selects Continue with Apple which initiates an OAuth flow via the browser.\n  surface: Quill app sign-in (end-user account)\n  source: https://www.quillmeetings.com/docs/getting-started\n\
  - type: apiKey\n  name: Azure OpenAI\n  evidence: Authentication is by API key. You provide a key from your Azure resource and Quill sends it with each request.\n  location: header\n  header: Authorization\n  how_to_obtain: Copy the API key from the Azure resource's Keys and Endpoint blade.\n  surface: BYO model provider (Quill -> your Azure OpenAI deployment)\n  source: https://www.quillmeetings.com/docs/azure-openai-setup\n"
source_yaml_url: https://artifacts.apis.io/quillmeetings-com/authentication/quillmeetings-com-authentication.yml
summary_line: 7 schemes
tags:
- Company
- Artificial Intelligence
- Meetings
- Transcription
- Note Taking
- Productivity
- MCP
- Webhook
- CLI
- Privacy
---

---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Khoj Authentication
name_suffix: Authentication
oauth_flows: []
overview: Khoj declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Khoj
provider_slug: khoj
scheme_count: 3
schemes:
- description: 'API key generated on the Khoj Web App, set as "Khoj API Key" in client settings (khoj-api-key in Emacs). Sent as Authorization: Bearer <key>.'
  evidence:
  - https://docs.khoj.dev/clients/desktop
  - https://docs.khoj.dev/clients/emacs
  - https://raw.githubusercontent.com/khoj-ai/khoj/master/src/khoj/configure.py
  header: Authorization
  in: header
  name: apiKey
  scheme: bearer
  type: http
- description: Do not set the Khoj API Key field if your Khoj server runs in anonymous mode (khoj --anonymous-mode).
  evidence:
  - https://docs.khoj.dev/clients/obsidian
  name: anonymous
  type: none
- description: Magic links (SMTP or Resend), Google OAuth (GOOGLE_CLIENT_ID/GOOGLE_CLIENT_SECRET), or a generic OIDC provider (GENERIC_OAUTH_ISSUER, discovered from <issuer>/.well-known/openid-configuration; redirect URI https://<your-khoj-domain>/auth/redirect/oidc). Khoj is the relying party.
  evidence:
  - https://docs.khoj.dev/advanced/authentication
  name: web-login
  scope: end-user sign-in to the web app (self-hosted, multi-user)
  type: openIdConnect
slug: khoj-authentication
source_filename: khoj-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.khoj.dev/clients/desktop\ndocs: https://docs.khoj.dev/advanced/authentication\nsummary: Clients (Desktop, Emacs, Obsidian) call the Khoj server with an API key generated in the Khoj web app; the server reads it as a Bearer token from the Authorization header (src/khoj/configure.py). Servers started with --anonymous-mode need no key. Web-app sign-in on a self-hosted multi-user server uses email magic links, Google OAuth or any OpenID Connect provider - these are end-user login methods, not API auth. No OpenAPI is published. Khoj Cloud (app.khoj.dev) was sunset on April 15, 2026, so keys now apply only to self-hosted servers.\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'API key generated on the Khoj Web App, set as \"Khoj API Key\" in client settings (khoj-api-key in Emacs). Sent as Authorization: Bearer <key>.'\n  evidence:\n  - https://docs.khoj.dev/clients/desktop\n\
  \  - https://docs.khoj.dev/clients/emacs\n  - https://raw.githubusercontent.com/khoj-ai/khoj/master/src/khoj/configure.py\n- name: anonymous\n  type: none\n  description: Do not set the Khoj API Key field if your Khoj server runs in anonymous mode (khoj --anonymous-mode).\n  evidence:\n  - https://docs.khoj.dev/clients/obsidian\n- name: web-login\n  type: openIdConnect\n  scope: end-user sign-in to the web app (self-hosted, multi-user)\n  description: Magic links (SMTP or Resend), Google OAuth (GOOGLE_CLIENT_ID/GOOGLE_CLIENT_SECRET), or a generic OIDC provider (GENERIC_OAUTH_ISSUER, discovered from <issuer>/.well-known/openid-configuration; redirect URI https://<your-khoj-domain>/auth/redirect/oidc). Khoj is the relying party.\n  evidence:\n  - https://docs.khoj.dev/advanced/authentication\n"
source_yaml_url: https://artifacts.apis.io/khoj/authentication/khoj-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Assistants
- Agents
- Open Source
- Search
- Automation
- Self-Hosted
---

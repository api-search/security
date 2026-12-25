---
anonymous_access: false
api_key_in: []
auth_types:
- mcp-remote-sign-in
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MailAfiniti Authentication
name_suffix: Authentication
oauth_flows: []
overview: MailAfiniti secures its APIs with mcp-remote-sign-in across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: MailAfiniti
provider_slug: mailafiniti-io
scheme_count: 1
schemes:
- applies_to: https://mcp.mailafiniti.io/mcp
  credential_lifetime: Access expires after 90 days
  description: 'An AI app adds the MCP URL as a remote connector, then the user signs in to one mailbox on a MailAfiniti page: "Use that mailbox''s email address and password, not your MailAfiniti portal login. Tick only the permissions you want." The AI app never sees the password. Grok Bot setup says "Leave Client ID empty"; the docs state "No Google Cloud project, no OAuth app registration and no third-party wrapper."'
  isolation: One connection covers one mailbox
  name: mcp-mailbox-sign-in
  revocation: Disconnect one app or Disconnect all; changing the mailbox password cuts access within 5 minutes
  scope_model: per-connection permissions chosen at sign-in (read/search, organize, draft, request send)
  type: interactive-sign-in
slug: mailafiniti-io-authentication
source_filename: mailafiniti-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mailafiniti.com/ai-apps\ndocs: https://mailafiniti.com/ai-apps\nsummary:\n  types:\n  - mcp-remote-sign-in\n  note: 'No OpenAPI is published, so nothing is derived from securitySchemes. The docs describe sign-in for the remote MCP server only; they do not name the protocol (OAuth is not mentioned by name). OAuth discovery documents on mcp.mailafiniti.io could not be read: GET /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server returned 403 CrowdSec ban pages to our crawler on 2026-12-25, which proves nothing either way.'\nschemes:\n- name: mcp-mailbox-sign-in\n  type: interactive-sign-in\n  applies_to: https://mcp.mailafiniti.io/mcp\n  description: 'An AI app adds the MCP URL as a remote connector, then the user signs in to one mailbox on a MailAfiniti page: \"Use that mailbox''s email address and password, not your MailAfiniti portal login. Tick only the permissions you want.\" The AI\
  \ app never sees the password. Grok Bot setup says \"Leave Client ID empty\"; the docs state \"No Google Cloud project, no OAuth app registration and no third-party wrapper.\"'\n  scope_model: per-connection permissions chosen at sign-in (read/search, organize, draft, request send)\n  credential_lifetime: Access expires after 90 days\n  revocation: Disconnect one app or Disconnect all; changing the mailbox password cuts access within 5 minutes\n  isolation: One connection covers one mailbox\n"
source_yaml_url: https://artifacts.apis.io/mailafiniti-io/authentication/mailafiniti-io-authentication.yml
summary_line: mcp-remote-sign-in · 1 scheme
tags:
- Company
- Email
- Email Hosting
- Business Email
- Custom Domain Email
- Deliverability
- MCP
- AI Agents
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Tweeks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tweeks declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Tweeks
provider_slug: tweeksio
scheme_count: 3
schemes:
- applies_to:
  - TW_inference
  - TW_email
  - TW_avatar
  evidence: The service worker rejects unauthenticated requests with a standardized sign-in error and the Tweeks panel shows a sign-in alert.
  flows:
  - Sign in with Google
  - one-time email code
  name: tweeks-account-session
  type: session
- description: Permission checks happen against @grant directives before privileged calls are allowed.
  grants:
  - TW_inference
  - TW_email
  - TW_avatar
  - TW_contextMenu
  - TW_removeContextMenu
  - TW_notifications
  name: userscript-grant
  type: permission-directive
- activation_url: https://www.tweeks.io/mcp
  description: MCP starts in read-only mode; write tools require Allow full control, granted per profile in the extension.
  name: mcp-profile-activation
  type: local-consent
slug: tweeksio-authentication
source_filename: tweeksio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.tweeks.io/docs/tw-engine-extensions.md\n- https://www.tweeks.io/auth/signin\n- https://www.tweeks.io/privacy\n- https://www.tweeks.io/docs#mcp\ndocs: https://www.tweeks.io/docs\nsummary: Tweeks has no public HTTP API credential. Server-backed TW_* script APIs (TW_inference, TW_email, TW_avatar) run on behalf of the signed-in Tweeks account (Google sign-in or one-time email code) and are additionally gated by @grant permission directives in the userscript metadata block; the local MCP bridge is authorized per browser profile on the Tweeks activation page, read-only by default.\nschemes:\n- name: tweeks-account-session\n  type: session\n  flows:\n  - Sign in with Google\n  - one-time email code\n  applies_to:\n  - TW_inference\n  - TW_email\n  - TW_avatar\n  evidence: The service worker rejects unauthenticated requests with a standardized sign-in error and the Tweeks panel shows a sign-in alert.\n- name: userscript-grant\n\
  \  type: permission-directive\n  description: Permission checks happen against @grant directives before privileged calls are allowed.\n  grants:\n  - TW_inference\n  - TW_email\n  - TW_avatar\n  - TW_contextMenu\n  - TW_removeContextMenu\n  - TW_notifications\n- name: mcp-profile-activation\n  type: local-consent\n  description: MCP starts in read-only mode; write tools require Allow full control, granted per profile in the extension.\n  activation_url: https://www.tweeks.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/tweeksio/authentication/tweeksio-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Browser Extension
- Userscripts
- Artificial Intelligence
- Web Customization
- MCP
- Browser Automation
- No-Code
---

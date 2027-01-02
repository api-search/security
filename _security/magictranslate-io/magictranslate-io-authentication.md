---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Magic Translate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Magic Translate declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Magic Translate
provider_slug: magictranslate-io
scheme_count: 3
schemes:
- docs: https://magictranslate.io/docs/allowed-domains
  name: apiKey
  protection: allowed domains; requests from other websites return ORIGIN_NOT_ALLOWED
  type: apiKey
  usage: browser clients (React, Vue, Angular, JavaScript)
- docs: https://magictranslate.io/docs/secret-key
  env_var: MAGIC_TRANSLATE_SECRET_KEY
  errors:
  - SECRET_KEY_REQUIRED
  - SECRET_KEY_IN_BROWSER
  name: secretKey
  prefix: p-
  rotation: one secret key at a time; Regenerate secret key invalidates the old key immediately
  type: apiKey
  usage: server-side rendering (React SSR, Next.js, Angular prerendering) and MCP clients that cannot sign in in a browser
- applies_to: https://mcp.magictranslate.io/mcp
  authorization_server: https://vxviquisdyaehefxwyvl.supabase.co/auth/v1
  docs: https://magictranslate.io/docs/mcp
  dynamic_client_registration: true
  flow: authorization_code
  name: mcpOAuth
  type: oauth2
slug: magictranslate-io-authentication
source_filename: magictranslate-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://magictranslate.io/docs/allowed-domains\n- https://magictranslate.io/docs/secret-key\n- https://magictranslate.io/docs/mcp\n- https://mcp.magictranslate.io/.well-known/oauth-protected-resource/mcp\ndocs: https://magictranslate.io/docs/secret-key\nsummary: Browser clients use a public API key restricted by allowed domains; server-side rendering uses a secret key (prefix p-) sent instead of the API key; the remote MCP server uses OAuth 2.0 (Supabase authorization server) or a Bearer secret key.\nschemes:\n- name: apiKey\n  type: apiKey\n  usage: browser clients (React, Vue, Angular, JavaScript)\n  protection: allowed domains; requests from other websites return ORIGIN_NOT_ALLOWED\n  docs: https://magictranslate.io/docs/allowed-domains\n- name: secretKey\n  type: apiKey\n  prefix: p-\n  env_var: MAGIC_TRANSLATE_SECRET_KEY\n  usage: server-side rendering (React SSR, Next.js, Angular prerendering) and MCP clients that\
  \ cannot sign in in a browser\n  rotation: one secret key at a time; Regenerate secret key invalidates the old key immediately\n  errors:\n  - SECRET_KEY_REQUIRED\n  - SECRET_KEY_IN_BROWSER\n  docs: https://magictranslate.io/docs/secret-key\n- name: mcpOAuth\n  type: oauth2\n  flow: authorization_code\n  applies_to: https://mcp.magictranslate.io/mcp\n  authorization_server: https://vxviquisdyaehefxwyvl.supabase.co/auth/v1\n  dynamic_client_registration: true\n  docs: https://magictranslate.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/magictranslate-io/authentication/magictranslate-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Translation
- Localization
- Internationalization
- Artificial Intelligence
- MCP
- JavaScript
- React
---

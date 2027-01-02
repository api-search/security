---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Serfy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Serfy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Serfy
provider_slug: serfy
scheme_count: 2
schemes:
- evidence: High-throughput API architecture with transparent rate limiting and developer API keys
  name: developer API key
  note: The REST API is described on a marketing page only. Header name, key format and issuance flow are not published; no spec or API docs exist publicly.
  type: apiKey
- evidence: The assistant opens Serfy, where you sign in, check what it asks for and click Allow .
  name: MCP AI connector sign-in
  note: Serfy's MCP connectors (ChatGPT, Claude, Microsoft Copilot) use a per-company server address and an interactive sign-in-and-consent flow. The blog does not name the protocol; recorded as oauth2 by the consent-screen description only, not confirmed against a live endpoint or metadata document.
  type: oauth2
slug: serfy-authentication
source_filename: serfy-authentication.yml
source_heading: Authentication Profile
source_url: https://serfy.io/features/enterprise-security-api
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://serfy.io/features/enterprise-security-api\nsources:\n- https://serfy.io/features/enterprise-security-api\n- https://serfy.io/blog/ai-dispatcher-field-service\nschemes:\n- type: apiKey\n  name: developer API key\n  evidence: \"High-throughput API architecture with transparent rate limiting and developer API keys\"\n  note: The REST API is described on a marketing page only. Header name, key format and issuance flow are not published; no spec or API docs exist publicly.\n- type: oauth2\n  name: MCP AI connector sign-in\n  evidence: \"The assistant opens Serfy, where you sign in, check what it asks for and click Allow .\"\n  note: Serfy's MCP connectors (ChatGPT, Claude, Microsoft Copilot) use a per-company server address and an interactive sign-in-and-consent flow. The blog does not name the protocol; recorded as oauth2 by the consent-screen description only, not confirmed against a live endpoint or metadata document.\n\
  end_user_sso:\n  protocols: [SAML 2.0, OIDC]\n  evidence: \"SAML 2.0 / OIDC protocol support with automated JIT (Just-In-Time) user provisioning\"\n  note: This is application login SSO for users, not API authentication.\ndocs: null\nnote: No public API authentication documentation. Facts above are verbatim claims from serfy.io marketing and blog pages.\n"
source_yaml_url: https://artifacts.apis.io/serfy/authentication/serfy-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Field Service Management
- Facility Management
- CMMS
- Work Orders
- Dispatch
- Maintenance Management
- Software-as-a-Service
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for SEOPro AI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SEOPro AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SEOPro AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SEOPro AI
provider_slug: seoproai-co
scheme_count: 1
schemes:
- evidence: Auth option 2 — OAuth 2.1 with PKCE, discovered from the RFC 9728 protected-resource metadata the endpoint advertises.
  flows:
  - authorization_code
  how_to_obtain: Discovered from the RFC 9728 protected‑resource metadata at https://api.seoproai.co/.well-known/oauth-protected-resource/api/mcp.
  name: OAuth 2.1 with PKCE
  scopes:
  - blogs:generate
  - blogs:publish
  type: oauth2
slug: seoproai-co-authentication
source_filename: seoproai-co-authentication.yml
source_heading: Authentication Profile
source_url: https://api.seoproai.co/.well-known/oauth-protected-resource/api/mcp
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.seoproai.co/.well-known/oauth-protected-resource/api/mcp\nsources:\n- https://api.seoproai.co/.well-known/oauth-protected-resource/api/mcp\n- https://seoproai.co/settings?tab=api-keys\n- https://seoproai.co/mcp\ndescription: Authentication methods for SEOPro AI\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: Auth option 2 — OAuth 2.1 with PKCE, discovered from the RFC 9728 protected-resource metadata the endpoint advertises.\n  flows:\n  - authorization_code\n  scopes:\n  - blogs:generate\n  - blogs:publish\n  how_to_obtain: Discovered from the RFC 9728 protected‑resource metadata at https://api.seoproai.co/.well-known/oauth-protected-resource/api/mcp.\ndocs: https://api.seoproai.co/.well-known/oauth-protected-resource/api/mcp\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/seoproai-co/authentication/seoproai-co-authentication.yml
summary_line: 1 scheme
tags:
- SEO
- Artificial Intelligence
- Automation
- Content
- Marketing
---

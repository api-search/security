---
anonymous_access: false
api_key_in: []
api_specs:
- filename: websitepublisher-ai-openapi-generated.yml
  format: yaml
  label: Website Publisher AI API
  slug: websitepublisher-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitepublisher-ai/openapi/_ae-authored/websitepublisher-ai-openapi-generated.yml
auth_types: []
description: Website Publisher AI integrations use built‑in authentication mechanisms. API Key Management and Lead Capture require no authentication. Tenant Auth and Admin Auth issue short‑lived access tokens (wst_, rft_ for tenant; wsa_, rfa_ for admin) that are sent in the response and are expected to be used as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Website Publisher AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Website Publisher AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Website Publisher AI
provider_slug: websitepublisher-ai
scheme_count: 1
schemes:
- evidence: Verify a 6-digit login code and receive an access token (wst_) + refresh token (rft_). On success the session carries the resolved tenant_code.
  header: 'Authorization: Bearer <wst_...>'
  how_to_obtain: Obtain by calling POST /request-code to receive a 6‑digit code, then POST /verify-code (or POST /login with email + password) to receive the access and refresh tokens.
  location: header
  name: Tenant Auth
  type: other
slug: websitepublisher-ai-authentication
source_filename: websitepublisher-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.websitepublisher.ai/docs/integrations/auth_keys
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.websitepublisher.ai/docs/integrations/auth_keys\nsources:\n- https://www.websitepublisher.ai/docs/integrations/auth_keys\n- https://www.websitepublisher.ai/docs/integrations/leads\n- https://www.websitepublisher.ai/docs/integrations/tenant_auth\n- https://www.websitepublisher.ai/docs/integrations/admin_auth\ndescription: Website Publisher AI integrations use built‑in authentication mechanisms. API Key Management and Lead Capture require no authentication.\n  Tenant Auth and Admin Auth issue short‑lived access tokens (wst_, rft_ for tenant; wsa_, rfa_ for admin) that are sent in the response and are\n  expected to be used as Bearer tokens in the Authorization header.\nschemes:\n- type: other\n  name: Tenant Auth\n  evidence: Verify a 6-digit login code and receive an access token (wst_) + refresh token (rft_). On success the session carries the resolved\n    tenant_code.\n\
  \  location: header\n  header: 'Authorization: Bearer <wst_...>'\n  how_to_obtain: Obtain by calling POST /request-code to receive a 6‑digit code, then POST /verify-code (or POST /login with email + password)\n    to receive the access and refresh tokens.\nnote: API Key Management and Lead Capture integrations state that no API key or other authentication is required. 1 extracted row(s) were dropped\n  because their quote was not on the page.\ndocs: https://www.websitepublisher.ai/docs/integrations/auth_keys\n"
source_yaml_url: https://artifacts.apis.io/websitepublisher-ai/authentication/websitepublisher-ai-authentication.yml
summary_line: 1 scheme
tags:
- AI Website Builder
- Web Hosting
- Payments Integration
- Integration
- Online Store
---

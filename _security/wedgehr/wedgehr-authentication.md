---
anonymous_access: false
api_key_in: []
auth_types: []
description: WedgeHR documents two credentials. The Developer API / ATS integrations use an account token copied from Settings > Integrations > Connect Integration. The remote MCP connector at https://mcp.wedgehr.com/v1 uses OAuth sign-in with the user's WedgeHR login and explicitly needs no API key. No public API reference states how the token is sent (header name or scheme).
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WedgeHR Authentication
name_suffix: Authentication
oauth_flows: []
overview: WedgeHR declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: WedgeHR
provider_slug: wedgehr
scheme_count: 2
schemes:
- docs: https://help.wedgehr.com/article/52-how-to-get-your-api-key
  evidence: Copy your token and input it into your ATS.
  how_to_obtain: Navigate to Settings → Integrations → Connect Integration and copy the token shown.
  name: Integration token
  surface: WedgeHR Developer API / ATS integrations
  transport: undocumented
  type: apiKey
- discovery: Anonymous MCP calls return 401 with a resource_metadata pointer (OAuth protected resource metadata), per the catalog's earlier probe recorded in apis.yml.
  docs: https://help.wedgehr.com/article/102-connect-wedgehr-to-ai-tools
  evidence: If your tool asks how to sign in, choose OAuth . Leave any API key or header fields blank.
  name: MCP OAuth sign-in
  surface: WedgeHR MCP Server (https://mcp.wedgehr.com/v1, Streamable HTTP)
  type: oauth2
  user_scoped: true
  user_scoped_evidence: It signs in as you, so your assistant sees only what you can already see in WedgeHR.
slug: wedgehr-authentication
source_filename: wedgehr-authentication.yml
source_heading: Authentication Profile
source_url: https://help.wedgehr.com/article/52-how-to-get-your-api-key
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.wedgehr.com/article/52-how-to-get-your-api-key\nsources:\n- https://help.wedgehr.com/article/52-how-to-get-your-api-key\n- https://help.wedgehr.com/article/102-connect-wedgehr-to-ai-tools\ndescription: WedgeHR documents two credentials. The Developer API / ATS integrations use an account token copied from Settings > Integrations > Connect Integration. The remote MCP connector at https://mcp.wedgehr.com/v1 uses OAuth sign-in with the user's WedgeHR login and explicitly needs no API key. No public API reference states how the token is sent (header name or scheme).\nschemes:\n- type: apiKey\n  name: Integration token\n  surface: WedgeHR Developer API / ATS integrations\n  evidence: Copy your token and input it into your ATS.\n  how_to_obtain: Navigate to Settings → Integrations → Connect Integration and copy the token shown.\n  transport: undocumented\n  docs: https://help.wedgehr.com/article/52-how-to-get-your-api-key\n\
  - type: oauth2\n  name: MCP OAuth sign-in\n  surface: WedgeHR MCP Server (https://mcp.wedgehr.com/v1, Streamable HTTP)\n  evidence: \"If your tool asks how to sign in, choose OAuth . Leave any API key or header fields blank.\"\n  user_scoped: true\n  user_scoped_evidence: It signs in as you, so your assistant sees only what you can already see in WedgeHR.\n  discovery: Anonymous MCP calls return 401 with a resource_metadata pointer (OAuth protected resource metadata), per the catalog's earlier probe recorded in apis.yml.\n  docs: https://help.wedgehr.com/article/102-connect-wedgehr-to-ai-tools\nnote: No scopes are documented for either surface. SSO (Google SSO & SAML) is listed on the Enterprise plan at https://wedgehr.com/pricing as a product login feature, not an API scheme.\ndocs: https://help.wedgehr.com/article/52-how-to-get-your-api-key\n"
source_yaml_url: https://artifacts.apis.io/wedgehr/authentication/wedgehr-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Human Resources
- Recruiting
- Video Interviews
- Hiring
- Applicant Tracking
- Software-as-a-Service
---

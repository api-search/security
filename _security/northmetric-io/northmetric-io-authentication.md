---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: North Metric Authentication
name_suffix: Authentication
oauth_flows: []
overview: North Metric declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: North Metric
provider_slug: northmetric-io
scheme_count: 1
schemes:
- applies_to: https://app.northmetric.io/mcp
  authorization_endpoint: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/oauth/authorize
  authorization_server: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  name: MCP OAuth 2.1
  note: Access level (Read only or Read and act) and whether to hide customer names and emails are chosen at sign-in, not via OAuth scopes.
  registration_endpoint: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/oauth/clients/register
  scopes_supported:
  - openid
  - profile
  - email
  - phone
  - offline_access
  token_endpoint: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/oauth/token
  type: oauth2
slug: northmetric-io-authentication
source_filename: northmetric-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.northmetric.io/integrations/mcp\n- https://app.northmetric.io/.well-known/oauth-protected-resource\n- https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/.well-known/oauth-authorization-server\ndocs: https://www.northmetric.io/integrations/mcp\nsummary: The public agent surface is the remote MCP server, which uses the standard MCP sign-in (OAuth 2.1) against a Supabase-hosted authorization server, with dynamic client registration (\"each tool registers itself the first time you connect it\"). The REST API is Enterprise-only and its authentication is not publicly documented.\nschemes:\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: https://app.northmetric.io/mcp\n  bearer_methods_supported:\n  - header\n  authorization_server: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1\n  authorization_endpoint: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/oauth/token\n\
  \  registration_endpoint: https://rudcssrgvmyetbcmjgbf.supabase.co/auth/v1/oauth/clients/register\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - phone\n  - offline_access\n  note: Access level (Read only or Read and act) and whether to hide customer names and emails are chosen at sign-in, not via OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/northmetric-io/authentication/northmetric-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Churn Prevention
- Customer Retention
- SaaS Metrics
- Stripe
- Subscription
- MCP
---

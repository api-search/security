---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Citemark Authentication
name_suffix: Authentication
oauth_flows: []
overview: Citemark declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Citemark
provider_slug: citemark-io
scheme_count: 2
schemes:
- applies_to:
  - check_ai_visibility
  - get_ai_picks
  - check_ai_crawlers
  name: anonymous
  note: Free checks have a daily limit shared by everyone.
  type: none
- applies_to:
  - start_tracking
  - get_my_tracking
  authorizationUrl: https://citemark.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://citemark.io
  name: citemark-oauth
  pkce:
  - S256
  registrationUrl: https://citemark.io/oauth/register
  scopes:
  - citemark:tracking
  - offline_access
  tokenUrl: https://citemark.io/oauth/token
  token_endpoint_auth_methods:
  - none
  token_lifetime: Access tokens last an hour and Claude renews them.
  type: oauth2
slug: citemark-io-authentication
source_filename: citemark-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://citemark.io/.well-known/oauth-authorization-server; https://citemark.io/.well-known/oauth-protected-resource; https://citemark.io/claude-connector; https://citemark.io/privacy\ndocs: https://citemark.io/claude-connector\nsummary: The Citemark MCP server (https://citemark.io/mcp) serves three tools anonymously and gates two account tools behind OAuth 2.0 authorization code with PKCE (S256), public clients (token_endpoint_auth_method none), dynamic client registration and client ID metadata documents. Bearer token in the Authorization header. Access tokens last an hour and are stored hashed.\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - check_ai_visibility\n  - get_ai_picks\n  - check_ai_crawlers\n  note: Free checks have a daily limit shared by everyone.\n- name: citemark-oauth\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://citemark.io\n  authorizationUrl: https://citemark.io/oauth/authorize\n\
  \  tokenUrl: https://citemark.io/oauth/token\n  registrationUrl: https://citemark.io/oauth/register\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  scopes:\n  - citemark:tracking\n  - offline_access\n  applies_to:\n  - start_tracking\n  - get_my_tracking\n  token_lifetime: Access tokens last an hour and Claude renews them.\n"
source_yaml_url: https://artifacts.apis.io/citemark-io/authentication/citemark-io-authentication.yml
summary_line: 2 schemes
tags:
- AI Search Visibility
- Generative Engine Optimization
- SEO
- Brand Monitoring
- MCP
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---

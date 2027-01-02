---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: quran.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: quran.ai declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: quran.ai
provider_slug: quran-ai
scheme_count: 2
schemes:
- description: 'Study, search and retrieval tools callable without credentials (probed: initialize and tools/list returned 200 anonymously).'
  name: anonymous
  type: none
- authorization_endpoint: https://mcp.quran.ai/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: 'Optional: "sign in with Quran Foundation to sync notes, Lastmarks, and settings."'
  flows:
  - authorization_code
  - refresh_token
  issuer: https://mcp.quran.ai/
  name: quran-foundation-oauth
  pkce:
  - S256
  registration_endpoint: https://mcp.quran.ai/register
  revocation_endpoint: https://mcp.quran.ai/revoke
  scopes:
  - openid
  - offline_access
  - post
  token_endpoint: https://mcp.quran.ai/token
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  type: oauth2
slug: quran-ai-authentication
source_filename: quran-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.quran.ai/.well-known/oauth-authorization-server ; https://quran.ai/.well-known/oauth-protected-resource ; https://quran.ai/docs\ndocs: https://quran.ai/docs#setup\nsummary: Anonymous access works for study tools (\"No API key is required\"). Optional OAuth 2.1 sign-in via Quran Foundation, discovered through RFC 9728 protected-resource metadata and RFC 8414 authorization-server\n  metadata, with PKCE S256, dynamic client registration and client ID metadata documents.\nschemes:\n- name: anonymous\n  type: none\n  description: 'Study, search and retrieval tools callable without credentials (probed: initialize and tools/list returned 200 anonymously).'\n- name: quran-foundation-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  issuer: https://mcp.quran.ai/\n  authorization_endpoint: https://mcp.quran.ai/authorize\n  token_endpoint: https://mcp.quran.ai/token\n  registration_endpoint: https://mcp.quran.ai/register\n\
  \  revocation_endpoint: https://mcp.quran.ai/revoke\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - private_key_jwt\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  scopes:\n  - openid\n  - offline_access\n  - post\n  description: 'Optional: \"sign in with Quran Foundation to sync notes, Lastmarks, and settings.\"'\n"
source_yaml_url: https://artifacts.apis.io/quran-ai/authentication/quran-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Quran
- Islam
- Religion
- MCP
- Artificial Intelligence
- Education
- Arabic
- Tafsir
---

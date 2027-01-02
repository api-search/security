---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Peoplebox.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peoplebox.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Peoplebox.ai
provider_slug: peopleboxai
scheme_count: 1
schemes:
- access_token_lifetime: 30 minutes
  applies_to: https://ai.peoplebox.ai/mcp
  authorization_url: https://ai.peoplebox.ai/auth/authorize
  client_id_metadata_document_supported: true
  evidence:
  - https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp
  - https://ai.peoplebox.ai/.well-known/oauth-authorization-server
  flows:
  - authorizationCode
  name: peoplebox-mcp-oauth
  pkce: S256
  refresh_token_lifetime: 30 days (rotated on use)
  revocation_url: https://ai.peoplebox.ai/auth/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - none
  token_url: https://ai.peoplebox.ai/auth/token
  type: oauth2
  userinfo_url: https://ai.peoplebox.ai/auth/userinfo
slug: peopleboxai-authentication
source_filename: peopleboxai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp\ndocs: https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp\nsummary: The only public programmatic surface is the Peoplebox MCP server, which uses per-user OAuth 2.1 authorization\n  code with PKCE; machine-to-machine (client credentials) sign-in is not supported. Web app sign-in supports SSO.\nschemes:\n- name: peoplebox-mcp-oauth\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: S256\n  authorization_url: https://ai.peoplebox.ai/auth/authorize\n  token_url: https://ai.peoplebox.ai/auth/token\n  revocation_url: https://ai.peoplebox.ai/auth/revoke\n  userinfo_url: https://ai.peoplebox.ai/auth/userinfo\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n\
  \  access_token_lifetime: 30 minutes\n  refresh_token_lifetime: 30 days (rotated on use)\n  applies_to: https://ai.peoplebox.ai/mcp\n  evidence:\n  - https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp\n  - https://ai.peoplebox.ai/.well-known/oauth-authorization-server\nsso_docs: https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1721241034-getting-started-with-single-sign_on\n"
source_yaml_url: https://artifacts.apis.io/peopleboxai/authentication/peopleboxai-authentication.yml
summary_line: 1 scheme
tags:
- Talent Management
- Performance Management
- AI Hiring
- Employee Engagement
- OKRs
- Compensation Planning
- Applicant Tracking
- Resume Screening
- MCP
- Human Resources
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Bento Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bento declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Bento
provider_slug: onbento-com
scheme_count: 1
schemes:
- authorization_endpoint: https://clerk.onbento.com/oauth/authorize
  authorization_server: https://clerk.onbento.com
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_endpoint: https://clerk.onbento.com/oauth/device_authorization
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  name: Bento OAuth (Clerk)
  pkce:
  - S256
  revocation_endpoint: https://clerk.onbento.com/oauth/token/revoke
  scopes:
  - read
  - write
  surface: https://app.onbento.com/api/mcp
  token_endpoint: https://clerk.onbento.com/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: onbento-com-authentication
source_filename: onbento-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.onbento.com/connector\n- https://app.onbento.com/.well-known/oauth-protected-resource\n- https://clerk.onbento.com/.well-known/oauth-authorization-server\ndocs: https://www.onbento.com/connector\nschemes:\n- name: Bento OAuth (Clerk)\n  type: oauth2\n  surface: https://app.onbento.com/api/mcp\n  authorization_server: https://clerk.onbento.com\n  authorization_endpoint: https://clerk.onbento.com/oauth/authorize\n  token_endpoint: https://clerk.onbento.com/oauth/token\n  revocation_endpoint: https://clerk.onbento.com/oauth/token/revoke\n  device_authorization_endpoint: https://clerk.onbento.com/oauth/device_authorization\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - none\n  - client_secret_post\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n\
  \  scopes:\n  - read\n  - write\nsummary: The only programmatic surface is the remote MCP connector. It is an RFC 9728 protected resource whose authorization server is Clerk at clerk.onbento.com; users sign in at accounts.onbento.com and click Allow to grant the assistant read and write access to their own Bento account. No API keys are documented.\n"
source_yaml_url: https://artifacts.apis.io/onbento-com/authentication/onbento-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Creator Economy
- Influencer Marketing
- Email Outreach
- Artificial Intelligence
- MCP
- Brand Partnerships
---

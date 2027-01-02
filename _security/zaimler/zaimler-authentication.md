---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: zaimler Authentication
name_suffix: Authentication
oauth_flows: []
overview: zaimler declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: zaimler
provider_slug: zaimler
scheme_count: 2
schemes:
- applies_to: https://docs.zaimler.ai/mcp
  authorization_endpoint: https://docs.zaimler.ai/mcp/oauth/authorize
  evidence: https://docs.zaimler.ai/.well-known/oauth-authorization-server
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  issuer: https://docs.zaimler.ai/mcp/oauth
  name: docs-mcp-oauth
  pkce:
  - S256
  registration_endpoint: https://docs.zaimler.ai/mcp/oauth/register
  scopes:
  - mcp:search
  token_endpoint: https://docs.zaimler.ai/mcp/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to: self-hosted zaimler platform (customer deployment)
  description: SSO through Active Directory, LDAP, OIDC, or SAML, with SCIM provisioning
  evidence: https://www.zaimler.ai/security
  name: tenant-identity-federation
  type: openIdConnect
slug: zaimler-authentication
source_filename: zaimler-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://docs.zaimler.ai/.well-known/oauth-authorization-server\nname: zaimler authentication\nnote: >-\n  Only the documentation MCP's OAuth metadata is public (RFC 9728 protected-resource + RFC 8414 authorization-server\n  documents on docs.zaimler.ai). The product API, SDK and MCP run inside each customer's deployment and authenticate\n  through the customer's identity provider; that auth is described on the security page, not in a public contract.\ndocs: https://www.zaimler.ai/security\nschemes:\n- name: docs-mcp-oauth\n  type: oauth2\n  applies_to: https://docs.zaimler.ai/mcp\n  issuer: https://docs.zaimler.ai/mcp/oauth\n  authorization_endpoint: https://docs.zaimler.ai/mcp/oauth/authorize\n  token_endpoint: https://docs.zaimler.ai/mcp/oauth/token\n  registration_endpoint: https://docs.zaimler.ai/mcp/oauth/register\n  grant_types: [authorization_code, client_credentials, refresh_token]\n  pkce: [S256]\n  token_endpoint_auth_methods:\
  \ [none, client_secret_post, client_secret_basic]\n  scopes: [mcp:search]\n  evidence: https://docs.zaimler.ai/.well-known/oauth-authorization-server\n- name: tenant-identity-federation\n  type: openIdConnect\n  applies_to: self-hosted zaimler platform (customer deployment)\n  description: SSO through Active Directory, LDAP, OIDC, or SAML, with SCIM provisioning\n  evidence: https://www.zaimler.ai/security\n"
source_yaml_url: https://artifacts.apis.io/zaimler/authentication/zaimler-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Knowledge Graph
- Ontology
- Data Governance
- MCP
- Enterprise Data
---

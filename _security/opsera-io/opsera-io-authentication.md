---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Opsera Authentication
name_suffix: Authentication
oauth_flows: []
overview: Opsera declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Opsera
provider_slug: opsera-io
scheme_count: 2
schemes:
- activity_log: Every use is logged in the token's Authentication Log (Token Activity Log tab).
  bearerFormat: JWT
  description: Users generate personal access tokens in the Opsera portal (Profile > Access Tokens), choosing a Scope, a unique Name and an Expires After date. Tokens are used "as a standard JWT based bearer token", carry the RBAC permissions of the owning user, are shown only once ("Tokens are NEVER saved within the Opsera platform") and can be expired early in the portal.
  header: 'Authorization: Bearer YOUR_SECRET_TOKEN'
  name: Personal Access Token
  scheme: bearer
  type: http
  validation: Token authenticity and expiry, owner still valid, token not de-activated, scope compared to the operation, then object-level access checked against the owner's role.
- description: A separate SCIM token is generated under Settings > SCIM Configuration (name and expiration) and used with the SCIM API Endpoint Tenant URL for identity-provider provisioning.
  docs: https://docs.opsera.io/role-based-access-pipelines-and-tool-registry/scim-based-user-provisioning-and-role-management-in-microsoft-azure
  name: SCIM API token
  scheme: bearer
  type: http
slug: opsera-io-authentication
source_filename: opsera-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.opsera.io/api-platform-and-integration/opsera-api-platform/personal-access-tokens\ndocs: https://docs.opsera.io/api-platform-and-integration/opsera-api-platform/personal-access-tokens\nschemes:\n- name: Personal Access Token\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  header: 'Authorization: Bearer YOUR_SECRET_TOKEN'\n  description: Users generate personal access tokens in the Opsera portal (Profile > Access Tokens), choosing a Scope, a unique Name and an Expires After date. Tokens are used \"as a standard JWT based bearer token\", carry the RBAC permissions of the owning user, are shown only once (\"Tokens are NEVER saved within the Opsera platform\") and can be expired early in the portal.\n  validation: Token authenticity and expiry, owner still valid, token not de-activated, scope compared to the operation, then object-level access checked against the owner's role.\n  activity_log: Every use is\
  \ logged in the token's Authentication Log (Token Activity Log tab).\n- name: SCIM API token\n  type: http\n  scheme: bearer\n  description: A separate SCIM token is generated under Settings > SCIM Configuration (name and expiration) and used with the SCIM API Endpoint Tenant URL for identity-provider provisioning.\n  docs: https://docs.opsera.io/role-based-access-pipelines-and-tool-registry/scim-based-user-provisioning-and-role-management-in-microsoft-azure\nroles_required: A user must have the Power User role (or site Administrator) to use the APIs against objects in the organization.\n"
source_yaml_url: https://artifacts.apis.io/opsera-io/authentication/opsera-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- DevOps
- CI/CD
- Software Delivery
- DevSecOps
- Engineering Intelligence
- AI Agents
- MCP
---
